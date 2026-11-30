[Documentation](index.md) / Deployment

# Deployment

[Getting started](getting-started.md) runs Looksee on one machine. This page covers a server that other people use: addressing, TLS through a reverse proxy, GPU inference, backups, and upgrades.

## A server on your network

Set `WEBRTC_HOST_IP` in `.env` to the address users reach the server by, such as `192.168.1.20`. Browsers connect to that address for live video, and the default `RUNTIME_*` URLs point Studio at it. Set the passwords that [Getting started](getting-started.md#install) lists, then start the stack:

```bash
docker compose up -d --build
```

Studio is at `http://192.168.1.20:3000`. Browser webcams do not work in this setup: browsers allow camera access only on `localhost` or over HTTPS, so a webcam workflow needs the TLS setup below.

## TLS with a reverse proxy

Terminate TLS in a reverse proxy in front of Studio, the API, and MediaMTX's WebRTC port. The example uses [Caddy](https://caddyserver.com/), which obtains certificates and proxies WebSockets without extra configuration; any proxy that forwards WebSocket upgrades works.

```caddyfile
studio.example.com {
    reverse_proxy 127.0.0.1:3000
}

api.example.com {
    reverse_proxy 127.0.0.1:8000
}

media.example.com {
    reverse_proxy 127.0.0.1:8889
}
```

Point Studio and the API at the public names in `.env`:

```bash
WEBRTC_HOST_IP=203.0.113.10          # the server's public address, for WebRTC media
RUNTIME_API_URL=https://api.example.com
RUNTIME_WS_URL=wss://api.example.com
RUNTIME_MEDIAMTX_WEBRTC_URL=https://media.example.com
CORS_ORIGIN_REGEX=^https://studio\.example\.com$
AUTH_COOKIE_SECURE=true
```

The three names share the registrable domain `example.com`, so the session cookie set by the API is sent with Studio's requests. WebRTC signalling goes through the proxy; the media itself flows over UDP port `8189` straight to `WEBRTC_HOST_IP`, so open that port on the firewall and do not proxy it.

Restart the affected services after editing `.env`:

```bash
docker compose up -d
```

## GPU inference

The published inference image runs models on the CPU. ONNX Runtime prefers CUDA when it is available, and the `looksee-inference` package has a `gpu` extra that installs `onnxruntime-gpu` instead of `onnxruntime`. The Dockerfile exposes two build arguments for this:

| Argument | Default | Purpose |
| --- | --- | --- |
| `TARGET` | `cpu` | Which extra to install: `cpu` or `gpu` |
| `BASE_IMAGE` | `python:3.12-slim-trixie` | Base image; a GPU build needs one with the CUDA runtime and cuDNN that match the ONNX Runtime release, plus Python 3.12 |

Build and run with a compose override that passes the GPU through:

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

The host needs the NVIDIA driver and the NVIDIA Container Toolkit. On startup the inference log lists the execution providers ONNX Runtime found; `CUDAExecutionProvider` confirms the GPU is in use.

## Sizing

Detection cost is the number of model runs per second across all cameras: the sum of every Detect node's **Checks per second**. Decoding cost depends on the stream resolution and frame rate, independent of detection. Two levers keep a CPU deployment comfortable:

- Use camera substreams at 720p or lower.
- Keep **Checks per second** at 1 to 2 unless the scenario needs more.

Raise `INFERENCE_CPUS` and `INFERENCE_MEMORY` as cameras are added. The API, PostgreSQL, and Valkey are light by comparison. Run one API replica: filter state and cooldowns live in the API's memory.

## Backups

State lives in three volumes worth backing up: `postgres_data`, `api_keys`, and `storage_data` with the uploaded videos, plus `api_snapshots` if you keep evidence images. Compose prefixes volume names with the project name, `looksee` by default.

```bash
# Database
docker compose exec -T postgres pg_dump -U looksee looksee > looksee.sql

# Signing and encryption secret, and snapshots
docker run --rm -v looksee_api_keys:/data -v "$PWD":/backup alpine \
  tar czf /backup/api_keys.tgz -C /data .
docker run --rm -v looksee_api_snapshots:/data -v "$PWD":/backup alpine \
  tar czf /backup/api_snapshots.tgz -C /data .

# Uploaded videos
docker run --rm -v looksee_storage_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/storage_data.tgz -C /data .
```

Restore into a fresh stack by starting `postgres` alone, loading the dump with `psql`, extracting the archives into the volumes the same way, and then starting the rest. Setting `SECRET_KEY` in `.env` instead of relying on the generated file makes the key part of your configuration backup.

## Upgrades

> [!IMPORTANT]
> For an installation on PostgreSQL 18, or an upgrade from Looksee 0.3.0 with evidence to keep, follow the steps below before starting the new API.

```bash
git pull --ff-only
docker compose up -d --build
```

The `api-migrate` service applies database migrations before the API starts, and the API, the inference service, Studio, and MediaMTX must run the same version because their contracts change together. Read the [changelog](changelog.md) first: a release can add a required variable to `.env`, without which compose refuses to start. Check `docker compose ps` afterwards.

### PostgreSQL 18 to 19

Record the current Looksee commit and stop writers. With the old checkout, start only PostgreSQL 18, save a private dump outside the checkout, and record the counts. The commands use the database and role from the running container.

```bash
git rev-parse HEAD
docker compose stop
docker compose up -d --wait postgres
umask 077
docker compose exec -T postgres sh -ec 'exec pg_dump -Fc -U "$POSTGRES_USER" -d "$POSTGRES_DB"' > ../looksee-pg18.dump
docker compose exec -T postgres pg_restore --list < ../looksee-pg18.dump > /dev/null
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM users) AS users, (SELECT count(*) FROM workflows) AS workflows"'
docker compose stop postgres
```

After the dump succeeds, update the checkout. Set `POSTGRES_VOLUME_NAME` in `.env` to a new, unused volume name unique to this installation, for example `looksee_pg19_data`. Keep the same project name, database name, user, and other volumes. Restore the dump and compare the counts before allowing writes.

```bash
git pull --ff-only
docker compose up -d --wait postgres
docker compose exec -T postgres sh -ec 'exec pg_restore --exit-on-error --single-transaction -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < ../looksee-pg18.dump
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM users) AS users, (SELECT count(*) FROM workflows) AS workflows"'
```

Keep the PostgreSQL 18 volume and dump until verification is complete. To roll back before accepting new writes, stop the stack, switch back to the recorded checkout and the original volume, and start it. Apply the retention step below if needed, then start all services.

### Retention on upgrade

Starting with this update, the first API cleanup removes snapshots, alerts, and finished deliveries older than 30 days by default. The three former `*_RETENTION_DAYS` variables are ignored. To preserve older data, start PostgreSQL, keep the API stopped, and apply migration `0003`. The example preserves all three categories. Substitute the previous lifetimes to keep a custom policy.

```bash
docker compose stop api
docker compose up -d --wait postgres
docker compose run --rm --build --no-deps api-migrate
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' <<'SQL'
INSERT INTO retention_settings (id, snapshots_days, alerts_days, deliveries_days)
VALUES (1, 0, 0, 0)
ON CONFLICT (id) DO NOTHING;
SQL
```

After this, start the stack with `docker compose up -d --build`. The owner can change each period in **Settings → Retention**.

## Native services

For development, the infrastructure can run in containers while the services run from the source tree. The repository's [CONTRIBUTING.md](https://github.com/okoflow/looksee/blob/main/CONTRIBUTING.md#development-setup) describes that setup.
