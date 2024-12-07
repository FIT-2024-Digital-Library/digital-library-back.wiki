## Install Docker Engine

> https://docs.docker.com/engine/install/

## Docker compose Quickstart

> [!note]
> Sources:
> - https://docs.docker.com/compose/gettingstarted/
> - https://www.docker.com/blog/how-to-use-the-postgres-docker-official-image/

**Docker** — это платформа для разработки, доставки и эксплуатации приложений в контейнерах. Контейнеры позволяют упаковывать приложения со всеми необходимыми зависимостями в единую стандартизированную единицу, что обеспечивает изоляцию и повторяемость окружения в любой среде.

**Docker Compose** — инструмент для определения и запуска многоконтейнерных Docker приложений. С его помощью вы можете описать все компоненты вашего приложения в файле compose.yaml и запустить их одной командой. Docker Compose упрощает управление множеством контейнеров, позволяя определить зависимости и настройки сети, а также легко настраивать параметры окружения.

### Обзор структуры Docker Compose файла

**Пример:**
```yaml
services:
  postgres:
    image: postgres:latest
    container_name: postgres_container
    environment:
      POSTGRES_USER: postgres_user
      POSTGRES_PASSWORD: postgres_password
      POSTGRES_DB: postgres_db
    ports:
      - "5430:5432"
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready -U postgres_user -d postgres_db" ]
      interval: 30s
      timeout: 10s
      retries: 5
    restart: unless-stopped

volumes:
  db_data:
    driver: local
```

**Объяснение:**
- image: используемая Docker-образ PostgreSQL, в данном случае postgres:latest.
- container_name: имя контейнера, в котором будет запущен PostgreSQL.
- environment: переменные окружения для настройки PostgreSQL (пользователь, пароль, имя базы данных - не забудьте указать свои).
- ports: проброс портов, где "5430:5432" означает, что порт PostgreSQL внутри контейнера (5432) проброшен на порт хоста (5430). Это значит что для подключения к постгрес нужно будет прописывать порт 5430.
- volumes: монтируем docker том db_data внутрь контейнера для сохранения данных PostgreSQL.
- healthcheck: проверка состояния PostgreSQL с использованием pg_isready.
- volumes/db_data: определяет том db_data, который используется для постоянного хранения данных PostgreSQL.

## MinIO Deploy

> [!note]
> Sources:
> - https://citizix.com/how-to-run-minio-in-docker-and-docker-compose/
> - https://min.io/docs/minio/linux/reference/minio-server/settings/core.html
> - https://min.io/docs/minio/linux/reference/minio-mc.html
> - https://registry.hub.docker.com/r/minio/mc
<br>

## Docker Compose VS Docker-compose

> [!note]
> Sources: 
> - https://forums.docker.com/t/docker-compose-vs-docker-compose/137884
> - https://docs.docker.com/compose/intro/history/
<br>

**Docker-compose (с дефисом)** (как инструмент `docker-compose`) изначально был создан сторонней компанией, а не авторами Docker. Он был разработан на языке Python компанией Orchard для упрощения управления многоконтейнерными приложениями. Docker приобрел Orchard и интегрировал `docker-compose` в свою экосистему как официальный проект. При этом [docker-compose](https://github.com/docker/compose/tree/v1) — является самостоятельным инструментом, предоставляемым как отдельный бинарный файл `docker-compose`. Его нужно устанавливать отдельно от Docker.

**Docker compose (без дефиса)** — это новая версия команды, которая теперь интегрирована непосредственно в Docker CLI. Начиная с Docker 1.27 (в версии Docker Engine 20.10), команда **docker compose** уже не требует отдельной установки. Теперь она считается частью Docker и доступна через `docker` CLI. При этом Docker compose разработан на языке Go.

### Почему лучше использовать `docker compose`

> **[docker compose](https://github.com/docker/compose/tree/main) будет предпочтительнее**, так как это официально поддерживаемый вариант, встроенный в Docker CLI. Это упрощает установку, обновления и обеспечивает наилучшую совместимость с последними фичами Docker.

### `docker-compose` вообще кто-то пользуется?

Несмотря на то, что интегрированная команда `docker compose` делает всё то же самое, что и `docker-compose`, остаются несколько причин, по которым люди могут предпочитать `docker-compose`:

1. **Совместимость со старыми системами**: В старых версиях Docker (до 20.10) встроенной команды `docker compose` не было, поэтому использование `docker-compose` всё ещё необходимо, если вы работаете на более старых серверах или с legacy-инфраструктурой, которую нельзя легко обновить.
2. **Среда разработки и окружение CI/CD**: На некоторых CI/CD-системах или серверах также может быть установлен только `docker-compose`, так как они используют более старые версии Docker. В таких случаях проще остаться на `docker-compose`, чем обновлять инфраструктуру.
3. **Отдельное управление версиями**: `docker-compose` имеет отдельную систему версий, что позволяет использовать конкретную версию, если для проекта это важно. Это может быть удобно в случаях, когда нужно зафиксировать версию инструмента на определённой для совместимости или стабильности.

### Итого - основные отличия

- **Установка**: `docker compose` встроен в Docker, поэтому дополнительных установок не требуется, тогда как для `docker-compose` нужно было устанавливать отдельный бинарный файл.
- **Поддержка и обновления**: Docker активно развивает `docker compose` (без дефиса), поэтому новые функции появляются в этой версии, тогда как `docker-compose` со временем может утратить поддержку.
- **Синтаксис команд**: В большинстве случаев команды совпадают (например, `docker-compose up` и `docker compose up` делают одно и то же), но для долгосрочной совместимости и для использования новых возможностей лучше использовать **docker compose**.