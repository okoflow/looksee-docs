[Документация](index.md) / Развёртывание

# Развёртывание

[Начало работы](getting-started.md) запускает Looksee на одной машине. Эта страница описывает сервер, которым пользуются другие люди: адресация, TLS через обратный прокси, инференс на GPU, резервные копии и обновления.

## Сервер в вашей сети

Задайте `WEBRTC_HOST_IP` в `.env` равным адресу, по которому пользователи обращаются к серверу, например `192.168.1.20`. Браузеры подключаются к этому адресу за живым видео, а URL `RUNTIME_*` по умолчанию направляют Studio на него. Задайте пароли из [инструкции по установке](getting-started.md#установка) и запустите стек.

```bash
docker compose up -d --build
```

Studio доступна по адресу `http://192.168.1.20:3000`. Веб-камеры браузера в такой схеме не работают: браузеры разрешают доступ к камере только на `localhost` или по HTTPS, поэтому рабочему процессу с веб-камерой нужна настройка TLS, описанная ниже.

## TLS через обратный прокси

Терминируйте TLS в обратном прокси перед Studio, API и портом WebRTC MediaMTX. В примере используется [Caddy](https://caddyserver.com/), который получает сертификаты и проксирует WebSocket без дополнительной настройки; подойдёт любой прокси, пробрасывающий апгрейд WebSocket.

```caddyfile
studio.example.com {
    handle_path /looksee-api/* {
        reverse_proxy 127.0.0.1:8000
    }

    handle {
        reverse_proxy 127.0.0.1:3000
    }
}

media.example.com {
    reverse_proxy 127.0.0.1:8889
}
```

Укажите Studio и API публичные имена в `.env`:

```bash
WEBRTC_HOST_IP=203.0.113.10          # the server's public address, for WebRTC media
RUNTIME_API_URL=https://studio.example.com/looksee-api
RUNTIME_WS_URL=wss://studio.example.com/looksee-api
RUNTIME_MEDIAMTX_WEBRTC_URL=https://media.example.com
CORS_ORIGIN_REGEX=^https://studio\.example\.com$
AUTH_COOKIE_SECURE=true
```

В примере указаны порты хоста по умолчанию. Если вы изменили `WEB_PORT`, `API_PORT` или `MTX_WEBRTC_PORT`, подставьте соответствующий порт в Caddyfile.

Caddy убирает префикс `/looksee-api` перед передачей HTTP- и WebSocket-запросов в API. У Studio и API один публичный хост, поэтому при открытии страниц Studio браузер отправляет cookie `looksee_session`. Сервер Studio проверяет сессию по внутреннему адресу `SERVER_API_URL`. Сигнализация WebRTC идёт через прокси. Для медиатрафика откройте в брандмауэре UDP-порт `MTX_WEBRTC_ICE_PORT` (по умолчанию `8189`), по которому браузеры связываются напрямую с `WEBRTC_HOST_IP`.

После правки `.env` перезапустите затронутые сервисы:

```bash
docker compose up -d
```

## Инференс на GPU

Образ инференса, который собирает Compose, запускает модели на CPU. ONNX Runtime предпочитает CUDA, когда она доступна, а у пакета `looksee-inference` есть дополнение `gpu`, которое устанавливает `onnxruntime-gpu` вместо `onnxruntime`. Для этого Dockerfile предоставляет два аргумента сборки:

| Аргумент | По умолчанию | Назначение |
| --- | --- | --- |
| `TARGET` | `cpu` | Какое дополнение устанавливать: `cpu` или `gpu` |
| `BASE_IMAGE` | `python:3.12-slim-trixie` | Базовый образ; сборке для GPU нужен образ со средой выполнения CUDA и cuDNN, соответствующими выпуску ONNX Runtime, плюс Python 3.12 |

Соберите и запустите с файлом переопределения Compose, который пробрасывает GPU:

```yaml
# compose.gpu.yaml
services:
  inference:
    build:
      args:
        TARGET: gpu
        BASE_IMAGE: <cuda base image with python 3.12>
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
```

```bash
docker compose -f compose.yaml -f compose.gpu.yaml up -d --build inference
```

Хосту нужны драйвер NVIDIA и NVIDIA Container Toolkit. При запуске журнал инференса перечисляет провайдеры выполнения, которые нашёл ONNX Runtime; `CUDAExecutionProvider` подтверждает, что GPU используется.

## Оценка ресурсов

Стоимость детекции — это число прогонов модели в секунду по всем камерам: сумма **Checks per second** каждого узла Detect. Стоимость декодирования зависит от разрешения и частоты кадров потока и не зависит от детекции. Два рычага делают развёртывание на CPU комфортным:

- Используйте дополнительные потоки камер с разрешением 720p или ниже.
- Держите **Checks per second** на уровне от 1 до 2, если сценарий не требует большего.

Увеличивайте `INFERENCE_CPUS` и `INFERENCE_MEMORY` по мере добавления камер. API, PostgreSQL и Valkey по сравнению с этим легки. Запускайте одну реплику API: состояние фильтров и паузы живут в памяти API.

## Резервные копии

В каталоге действующей установки остановите запись и сохраните резервную копию вне репозитория. `pg_dump` использует имя базы и роль из окружения работающего контейнера PostgreSQL. `docker compose cp` забирает ключ подписи и загруженные видео из остановленных контейнеров текущего проекта. Выполняйте команды в одном терминале и запишите путь, который напечатает последняя команда.

```bash
umask 077
backup_dir=$(mktemp -d ../looksee-backup.XXXXXXXX)
docker compose stop
docker compose up -d --wait postgres
docker compose exec -T postgres sh -ec 'exec pg_dump -Fc -U "$POSTGRES_USER" -d "$POSTGRES_DB"' > "$backup_dir/looksee.dump"
docker compose exec -T postgres pg_restore --list < "$backup_dir/looksee.dump" > /dev/null
docker compose cp -a api:/data/keys/. - > "$backup_dir/api_keys.tar"
docker compose cp -a storage:/data/. - > "$backup_dir/storage_data.tar"
printf '%s\n' "$backup_dir"
```

Если нужно сохранить снимки событий, скопируйте и их до запуска API.

```bash
docker compose cp -a api:/data/snapshots/. - > "$backup_dir/api_snapshots.tar"
```

Храните вместе с копией приватный файл `.env` и свои пакеты из `models/`. Внешний S3-бакет сохраните отдельно. После обычного резервного копирования запустите ту же версию командой `docker compose up -d`. Для обновления оставьте приложение остановленным и перейдите к шагам ниже.

Чтобы восстановить данные на новой установке, используйте сохранённую конфигурацию и прежнюю роль PostgreSQL. Запишите путь к резервной копии в `backup_dir`. Создайте целевые контейнеры и загрузите архивы до запуска приложения.

```bash
docker compose create --build api storage
docker compose up -d --wait postgres
docker compose exec -T postgres sh -ec 'exec pg_restore --exit-on-error --single-transaction -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < "$backup_dir/looksee.dump"
docker compose cp -a - api:/data/keys < "$backup_dir/api_keys.tar"
docker compose cp -a - storage:/data < "$backup_dir/storage_data.tar"
if [ -f "$backup_dir/api_snapshots.tar" ]; then
  docker compose cp -a - api:/data/snapshots < "$backup_dir/api_snapshots.tar"
fi
```

Запустите восстановленную версию командой `docker compose up -d`. При переходе с 0.3.0 сначала настройте сроки хранения по инструкции ниже.

## Обновления

Прочитайте [историю изменений](changelog.md) и [создайте резервную копию](#резервные-копии) на прежней версии. Оставьте API остановленным, а PostgreSQL запущенным. Обновляйте API, инференс и Studio из одного коммита Looksee. В Compose отдельно закреплена совместимая версия MediaMTX.

Сохраните текущий коммит, запишите число пользователей и рабочих процессов, затем остановите PostgreSQL. Продолжайте после успешного создания копии и выполнения этих команд.

```bash
git rev-parse HEAD > "$backup_dir/looksee-commit"
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM users) AS users, (SELECT count(*) FROM workflows) AS workflows"'
docker compose stop postgres
```

Переключитесь на тег выпуска 0.4.0.

```bash
git fetch --tags origin
git switch --detach v0.4.0
```

### Переход с PostgreSQL 18 на 19

Если установка уже использует PostgreSQL 19, сохраните текущий том, выполните `docker compose up -d --wait postgres` и перейдите к срокам хранения.

При переходе с PostgreSQL 18 задайте в `.env` переменную `POSTGRES_VOLUME_NAME` с новым свободным именем тома для этой установки, например `looksee_pg19_data`. Сохраните имя Compose-проекта, роль и имя базы данных, а также остальные тома. Запустите только PostgreSQL 19, восстановите дамп и сравните число записей с результатом на версии 18.

```bash
docker compose up -d --wait postgres
docker compose exec -T postgres sh -ec 'exec pg_restore --exit-on-error --single-transaction -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < "$backup_dir/looksee.dump"
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM users) AS users, (SELECT count(*) FROM workflows) AS workflows"'
```

Сохраните исходный том PostgreSQL 18 и дамп. Для отката до возобновления записи остановите стек, вернитесь к коммиту из `looksee-commit`, восстановите прежнюю настройку тома в `.env` и запустите старую версию.

### Сроки хранения при обновлении

После обновления с 0.3.0 первая очистка по умолчанию удаляет снимки, оповещения и завершённые доставки старше 30 дней. Три прежние переменные `*_RETENTION_DAYS` больше не задают сроки хранения. Чтобы сохранить старые данные, оставьте API остановленным, примените миграцию `0003` и задайте сроки до первой очистки. В примере все три категории хранятся бессрочно. Для своей политики подставьте прежнее число дней в каждой категории.

```bash
docker compose run --rm --build --no-deps api-migrate
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' <<'SQL'
INSERT INTO retention_settings (id, snapshots_days, alerts_days, deliveries_days)
VALUES (1, 0, 0, 0)
ON CONFLICT (id) DO NOTHING;
SQL
```

Проверьте восстановление данных и сроки хранения, затем запустите весь стек и проверьте состояние сервисов. Владелец может изменить каждый срок в **Settings → Retention**.

```bash
docker compose up -d --build
docker compose ps -a
```

## Нативные сервисы

Для разработки инфраструктура может работать в контейнерах, а сервисы — из дерева исходников. Эту схему описывает [CONTRIBUTING.md](https://github.com/okoflow/looksee/blob/main/CONTRIBUTING.md#development-setup) в репозитории.
