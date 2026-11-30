# FlowBoard — Kubernetes & GitOps Manifests (`tmp-k8s`)

Инфраструктурный GitOps-репозиторий с манифестами Kubernetes для деплоя веб-приложения **[FlowBoard](https://github.com/selfzet812/testdjng)** (Django 5 + Gunicorn + PostgreSQL 18).

Репозиторий спроектирован по **Pull-модели GitOps**: исходный код приложения и CI-пайплайн изолированы в отдельном репозитории, в Git не хранится ни одного открытого секрета, а доставка новых версий в кластер выполняется автоматически связкой **Argo CD + Argo CD Image Updater + Kustomize**.

---

## Стек и архитектура

- **GitOps & CD:** Argo CD + Argo CD Image Updater (`write-back-method: git` через Kustomize)
- **Управление секретами:** External Secrets Operator (ESO) + **AWS SSM Parameter Store** (`SecureString` / KMS, регион `eu-central-1`)
- **Ingress-контроллер:** **Traefik** (`networking.k8s.io/v1`)
- **База данных:** PostgreSQL 18 (`StatefulSet` + Headless `Service` + жёсткая привязка к выделенной ноде через `nodeAffinity`)
- **Приложение:** Django + Gunicorn (`Deployment`, 2 реплики, Zero-Downtime `RollingUpdate`, автоматические миграции через `Job` на Sync Wave)

```text
[GitHub: selfzet812/testdjng]
       │  git push
       ▼
[GitHub Actions CI] ──(ruff, unit, integration, pip-audit, buildx)──► [GHCR: ghcr.io/selfzet812/testdjng:sha-*]
                                                                                      ▲
[Кластер Kubernetes (AWS EC2)]                                                        │
  ├── argocd-image-updater  ──────────(опрашивает новые sha-* теги в GHCR)────────────┘
  │         │
  │         ▼ (авто-коммит нового newTag в manifests/kustomization.yaml)
  ├── [GitHub: selfzet812/tmp-k8s]
  │         ▲
  ├── argocd-application-controller ──(тянет манифесты и раскатывает по Sync Waves)
  ├── external-secrets ───────────────(тянет секреты из AWS SSM Parameter Store)
  └── traefik ────────────────────────(принимает внешний HTTP/HTTPS трафик)
```

---

## Структура папки `manifests/` и порядок раскатки (Sync Waves)

Все ресурсы деплоятся в изолированный неймспейс **`devops-project`**. Чтобы исключить состояние гонки (когда поды приложения или миграции стартуют раньше секретов и базы данных), порядок выкатки выстроен волнами Argo CD (`argocd.argoproj.io/sync-wave`):

| Волна | Файл | Ресурс | Назначение |
| :--- | :--- | :--- | :--- |
| **`-1`** | `external-secret.yaml` | `ExternalSecret` (`devops-external-secret`) | Первым делом забирает `/flowboard/db_password` и `/flowboard/django_secret_key` из AWS SSM и создаёт в кластере `Secret` `devops-secret-01`. |
| **`0`** | `namespace.yaml` | `Namespace` (`devops-project`) | Рабочий неймспейс приложения. |
| **`0`** | `configmap.yaml` | `ConfigMap` (`devops-cm-01`) | Несекретные настройки окружения (`POSTGRES_HOST`, `POSTGRES_DB`, `DB_USER` и т.д.). |
| **`0`** | `postgres-pv.yaml` | `PersistentVolume` (`postgres-pv-01`) | Постоянный том `2Gi` (`hostPath: /mnt/data`, политика `Retain`, класс `manual`). |
| **`0`** | `postgres-pvc.yaml` | `PersistentVolumeClaim` (`postgres-pvc-01`) | Запрос тома `1Gi` с жёсткой привязкой по селектору метки `app.kubernetes.io/name: postgres-pv-01`. |
| **`0`** | `postgres-service.yaml` | `Service` (`headless-service-postgres`) | Headless-сервис (`clusterIP: None`) на порт `5432` для стабильного DNS-имени пода БД. |
| **`0`** | `postgres-statefulset.yaml` | `StatefulSet` (`postgres`) | СУБД `postgres:18` под непривилегированным UID/GID `999:999` с жёстким `nodeAffinity`. |
| **`0`** | `service.yaml` | `Service` (`service-app`) | Внутренний `ClusterIP` (`80 -> 8000`) перед подами `my-app` (без аннотации, создаётся на базовой волне `0`). |
| **`0`** | `ingress.yaml` | `Ingress` (`app-ingress`) | Входной маршрут для контроллера **Traefik** (`ingressClassName: traefik`, базовая волна `0`). |
| **`1`** | `migration-job.yaml` | `Job` (`migration-jb`) | Одноразовый хук миграций (`python manage.py migrate --noinput`). Стартует только после готовности БД, старый Job пересоздаётся политикой `BeforeHookCreation`. |
| **`2`** | `deployment.yaml` | `Deployment` (`my-app`) | 2 реплики Gunicorn (`maxUnavailable: 0`, `maxSurge: 1`), `livenessProbe` / `readinessProbe` на порт `8000`. Обновляется строго последним — после успешного завершения миграций. |
| — | `kustomization.yaml` | `Kustomization` | Оглавление всех 11 ресурсов и точка автоматической подмены тега образа (`images.newTag`) для `Argo CD Image Updater`. |

---

## Обязательная подготовка кластера перед деплоем (Prerequisites)

### 1. Маркировка ноды и подготовка диска под PostgreSQL (`nodeAffinity` + `hostPath`)

Так как том `postgres-pv-01` использует локальную директорию `hostPath: /mnt/data` (`ReadWriteOnce`), под базы данных **не должен** случайно переезжать на другие воркер-ноды при перезапусках (иначе он окажется на ноде с пустой папкой `/mnt/data`).

В `postgres-statefulset.yaml` прописано жёсткое правило `requiredDuringSchedulingIgnoredDuringExecution`: под `postgres-0` может быть запланирован **только** на ноду с кастомным лейблом **`topology.kubernetes.io/forAffinity=postgres`**.

Перед первым запуском:

1. Выбери целевую воркер-ноду для БД и навесь на неё метку:
   ```bash
   kubectl get nodes
   kubectl label nodes <ИМЯ_ВОРКЕР_НОДЫ> topology.kubernetes.io/forAffinity=postgres
   ```
   *(Проверить метку: `kubectl get nodes --show-labels | grep forAffinity`).*

2. Зайди по SSH на **эту же самую воркер-ноду** и подготовь директорию `/mnt/data` с правами пользователя `postgres` внутри контейнера (`UID 999` / `GID 999`, как задано в `securityContext`):
   ```bash
   sudo mkdir -p /mnt/data
   sudo chown -R 999:999 /mnt/data
   sudo chmod 700 /mnt/data
   ```

---

### 2. Секреты в AWS SSM Parameter Store и External Secrets Operator

В репозитории нет файла `secret.yaml`. Перед деплоем:

1. В консоли **AWS Systems Manager -> Parameter Store** (регион `eu-central-1`) создай `SecureString` параметры:
   - `/flowboard/db_password` — пароль пользователя БД (`ilya`)
   - `/flowboard/django_secret_key` — секретный ключ Django
   - `/flowboard/github_token` — Classic PAT GitHub (`repo` + `read:packages`) для Argo CD и Image Updater
2. Выдай воркер-нодам EC2 IAM-роль с политикой `AmazonSSMReadOnlyAccess` и установи `IMDSv2 Metadata response hop limit = 2` (чтобы поды ESO имели доступ к метаданным ноды через CNI).
3. Установи **External Secrets Operator** через Helm и примени `ClusterSecretStore` с именем `aws-ssm-store`.
4. Создай в неймспейсе `devops-project` pull-секрет `ghcr-login-secret` для скачивания приватных образов кубером из `ghcr.io`:
   ```bash
   kubectl create namespace devops-project
   kubectl create secret docker-registry ghcr-login-secret \
     --namespace=devops-project \
     --docker-server=ghcr.io \
     --docker-username=selfzet812 \
     --docker-password=<GITHUB_PAT_READ_PACKAGES>
   ```

---

### 3. Установка Ingress-контроллера Traefik

В качестве входного контроллера используется **Traefik**:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update

helm install traefik traefik/traefik \
  --namespace traefik --create-namespace \
  --set service.spec.type=NodePort \
  --set ports.web.nodePort=30080 \
  --set ports.websecure.nodePort=30443 \
  --set providers.kubernetesIngress.publishedService.enabled=false \
  --set providers.kubernetesIngress.ingressEndpoint.ip=<ПУБЛИЧНЫЙ_IP_НОДЫ>
```

---

### 4. Деплой через Argo CD и автообновление образов

1. Установи **Argo CD** и **Argo CD Image Updater** в неймспейс `argocd`.
2. Подключи секреты `tmp-k8s-repo-creds` и `ghcr-updater-secret` (через `ExternalSecret` из AWS SSM) и настрой `argocd-image-updater-config` для реестра `ghcr.io`.
3. Примени манифест `Application` (указывающий на `path: manifests`, ветка `main`, `automated: { prune: true, selfHeal: true }`) и ресурс `ImageUpdater` со стратегией `newest-build` (`allowTags: "regexp:^sha-[0-9a-f]+$"`).

---

## Быстрая проверка состояния в кластере

```bash
# Проверить склейку Kustomize локально перед коммитом:
kubectl kustomize ./manifests

# Проверить синхронизацию секрета из AWS SSM:
kubectl get externalsecret,secret -n devops-project

# Проверить статус БД, миграции, подов приложения и ингресса:
kubectl get pods,pvc,svc,ingress -n devops-project -o wide
