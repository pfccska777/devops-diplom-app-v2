# DevOps Diploma — Test Application

Тестовое приложение для дипломного проекта Нетологии.

Приложение представляет собой Nginx, который отображает статическую
HTML-страницу. Docker-образ собирается автоматически и публикуется
в Yandex Container Registry.

## Репозитории проекта

- Infrastructure: https://github.com/pfccska777/devops-diplom-infrastructure-v2
- Application: https://github.com/pfccska777/devops-diplom-app-v2
- Kubernetes: https://github.com/pfccska777/devops-diplom-k8s-v2

## Docker

Основные файлы:

- `Dockerfile` — сборка образа.
- `index.html` — содержимое тестовой страницы.

Реестр:

`cr.yandex/crp8ni2f7tjdfkfar9co/diplom-nginx`

Проверенный релиз:

`cr.yandex/crp8ni2f7tjdfkfar9co/diplom-nginx:v1.0.1`

## CI/CD

Автоматизация реализована через GitHub Actions.

### Сборка при коммите

Workflow: `.github/workflows/docker-build.yml`

При каждом push в ветку `main`:

1. Получает исходный код приложения.
2. Авторизуется в Yandex Container Registry.
3. Собирает Docker-образ.
4. Публикует образ с тегами `latest` и SHA коммита.

### Выпуск релиза

Workflow: `.github/workflows/release.yml`

При публикации Git-тега формата `vX.Y.Z`:

1. Собирается Docker-образ с соответствующей версией.
2. Образ отправляется в Yandex Container Registry.
3. GitHub Actions обновляет `deployment.yaml` в Kubernetes-репозитории.
4. Flux обнаруживает изменение в Git и применяет новую конфигурацию.
5. Kubernetes выполняет обновление приложения.

Проверенный релиз: `v1.0.1`.

## Публичный адрес

http://84.252.129.44/

Приложение опубликовано через Traefik и Yandex Network Load Balancer
на HTTP-порту 80.

Доступность адреса может зависеть от сети, из которой выполняется проверка.

## Дополнительные workflow

В репозитории также находятся workflow для переноса образов
Flux, Traefik, Prometheus/Grafana и cert-manager
в Yandex Container Registry.
