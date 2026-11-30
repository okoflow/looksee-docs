[문서](index.md) / 배포

# 배포

[시작하기](getting-started.md)는 한 머신에서 Looksee를 실행합니다. 이 페이지는 다른 사람들이 사용하는 서버를 다룹니다. 주소 지정, 리버스 프록시를 통한 TLS, GPU 추론, 백업, 업그레이드입니다.

## 네트워크 내 서버

`.env`의 `WEBRTC_HOST_IP`를 사용자가 서버에 접근하는 주소, 예를 들어 `192.168.1.20`으로 설정합니다. 브라우저는 실시간 영상을 위해 이 주소에 연결하고, 기본 `RUNTIME_*` URL은 Studio를 이 주소로 향하게 합니다. [설치 안내](getting-started.md#설치)에 따라 비밀번호를 설정한 뒤 스택을 시작합니다.

```bash
docker compose up -d --build
```

Studio는 `http://192.168.1.20:3000`에 있습니다. 이 구성에서는 브라우저 웹캠이 동작하지 않습니다. 브라우저는 `localhost` 또는 HTTPS에서만 카메라 접근을 허용하므로, 웹캠 워크플로에는 아래의 TLS 설정이 필요합니다.

## 리버스 프록시를 통한 TLS

Studio, API, MediaMTX의 WebRTC 포트 앞에 둔 리버스 프록시에서 TLS를 종단합니다. 예제는 [Caddy](https://caddyserver.com/)를 사용합니다. Caddy는 추가 구성 없이 인증서를 발급받고 WebSocket을 프록시합니다. WebSocket 업그레이드를 전달하는 프록시라면 무엇이든 동작합니다.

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

`.env`에서 Studio와 API를 공개 이름으로 향하게 합니다.

```bash
WEBRTC_HOST_IP=203.0.113.10          # the server's public address, for WebRTC media
RUNTIME_API_URL=https://studio.example.com/looksee-api
RUNTIME_WS_URL=wss://studio.example.com/looksee-api
RUNTIME_MEDIAMTX_WEBRTC_URL=https://media.example.com
CORS_ORIGIN_REGEX=^https://studio\.example\.com$
AUTH_COOKIE_SECURE=true
```

예제의 프록시는 기본 호스트 포트를 사용합니다. `WEB_PORT`, `API_PORT`, `MTX_WEBRTC_PORT` 중 하나를 변경했다면 Caddyfile에서도 해당 포트를 바꾸십시오.

Caddy는 HTTP 및 WebSocket 요청을 API에 전달하기 전에 `/looksee-api` 접두사를 제거합니다. Studio와 API의 공개 호스트가 같으므로 브라우저는 Studio 페이지를 열 때도 `looksee_session` 쿠키를 전송합니다. Studio 서버는 내부 주소인 `SERVER_API_URL`을 통해 세션을 확인합니다. WebRTC 시그널링은 프록시를 거칩니다. 브라우저가 `WEBRTC_HOST_IP`로 미디어를 직접 전송할 수 있도록 방화벽에서 `MTX_WEBRTC_ICE_PORT`의 UDP 포트(기본값 `8189`)를 여십시오.

`.env`를 편집한 뒤 영향을 받는 서비스를 재시작합니다.

```bash
docker compose up -d
```

## GPU 추론

Compose가 빌드하는 추론 이미지는 CPU에서 모델을 실행합니다. ONNX Runtime은 CUDA가 있으면 이를 우선 사용하며, `looksee-inference` 패키지에는 `onnxruntime` 대신 `onnxruntime-gpu`를 설치하는 `gpu` extra가 있습니다. Dockerfile은 이를 위해 두 빌드 인수를 제공합니다.

| 인수 | 기본값 | 용도 |
| --- | --- | --- |
| `TARGET` | `cpu` | 설치할 extra: `cpu` 또는 `gpu` |
| `BASE_IMAGE` | `python:3.12-slim-trixie` | 베이스 이미지. GPU 빌드에는 ONNX Runtime 릴리스와 맞는 CUDA 런타임과 cuDNN, 그리고 Python 3.12가 포함된 이미지가 필요합니다 |

GPU를 통과시키는 Compose override로 빌드하고 실행합니다.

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

호스트에는 NVIDIA 드라이버와 NVIDIA Container Toolkit이 필요합니다. 시작 시 추론 로그가 ONNX Runtime이 찾은 실행 공급자를 나열하며, `CUDAExecutionProvider`가 있으면 GPU가 사용 중임을 확인할 수 있습니다.

## 용량 산정

탐지 비용은 모든 카메라에 걸친 초당 모델 실행 횟수, 즉 모든 Detect 노드의 **Checks per second**(초당 검사 횟수) 합입니다. 디코딩 비용은 탐지와 무관하게 스트림 해상도와 프레임 속도에 따라 달라집니다. CPU 배포를 여유 있게 유지하는 두 가지 방법:

- 720p 이하의 카메라 서브스트림을 사용합니다.
- 시나리오가 더 필요로 하지 않는 한 **Checks per second**를 1~2로 유지합니다.

카메라를 추가할 때마다 `INFERENCE_CPUS`와 `INFERENCE_MEMORY`를 높입니다. API, PostgreSQL, Valkey는 그에 비해 가볍습니다. API 복제본은 하나만 실행합니다. 필터 상태와 재알림 대기 시간이 API의 메모리에 있기 때문입니다.

## 백업

현재 배포한 소스 디렉터리에서 쓰기를 중단하고 저장소 외부에 백업을 만듭니다. `pg_dump`는 실행 중인 PostgreSQL 컨테이너에 설정된 데이터베이스 이름과 역할을 사용합니다. `docker compose cp`는 현재 프로젝트에서 정지한 서비스 컨테이너를 통해 서명 키와 업로드한 동영상을 복사합니다. 같은 셸에서 명령을 실행하고 마지막에 출력되는 백업 경로를 기록하세요.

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

이벤트 스냅샷도 보존하려면 API를 다시 시작하기 전에 스냅샷 볼륨을 백업합니다.

```bash
docker compose cp -a api:/data/snapshots/. - > "$backup_dir/api_snapshots.tar"
```

`.env`와 `models/`의 사용자 지정 번들은 백업과 함께 비공개로 보관하세요. 외부 S3를 사용한다면 해당 버킷은 별도로 백업합니다. 일반 백업을 마친 뒤에는 `docker compose up -d`로 같은 릴리스를 다시 시작합니다. 업그레이드할 때는 애플리케이션을 중지한 채 아래 절차로 넘어갑니다.

새 설치에 복원할 때는 저장해 둔 구성과 기존 PostgreSQL 역할을 사용합니다. `backup_dir`에 백업 디렉터리 경로를 지정합니다. 대상 서비스 컨테이너를 만든 다음 애플리케이션을 시작하기 전에 아카이브를 복원합니다.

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

`docker compose up -d`로 복원된 릴리스를 시작합니다. 0.3.0에서 업그레이드하는 과정이라면 먼저 아래의 보관 기간 설정을 마칩니다.

## 업그레이드

기존 소스 디렉터리에서 [변경 이력](changelog.md)을 읽고 [백업](#백업)을 만듭니다. API는 중지한 상태로 두고 PostgreSQL은 실행 상태로 둡니다. API, 추론 서비스, Studio는 같은 Looksee 커밋에서 업데이트합니다. 호환되는 MediaMTX 버전은 Compose 파일에 별도로 지정되어 있습니다.

현재 커밋을 저장하고 사용자 수와 워크플로 수를 기록한 다음 PostgreSQL을 중지합니다. 백업과 다음 명령이 모두 성공하면 계속합니다.

```bash
git rev-parse HEAD > "$backup_dir/looksee-commit"
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM users) AS users, (SELECT count(*) FROM workflows) AS workflows"'
docker compose stop postgres
```

0.4.0 릴리스 태그로 전환합니다.

```bash
git fetch --tags origin
git switch --detach v0.4.0
```

### PostgreSQL 18에서 19로 업그레이드

이미 PostgreSQL 19를 사용한다면 현재 볼륨을 유지하고 `docker compose up -d --wait postgres`를 실행한 뒤 보관 기간 설정으로 넘어갑니다.

PostgreSQL 18에서 이전할 때는 `.env`의 `POSTGRES_VOLUME_NAME`에 이 설치에서 사용할 새 볼륨 이름(예: `looksee_pg19_data`)을 지정합니다. 기존 Compose 프로젝트 이름, 데이터베이스 이름과 역할, 나머지 볼륨은 유지합니다. PostgreSQL 19만 시작해서 덤프를 복원하고, 결과를 버전 18에서 기록한 행 수와 비교합니다.

```bash
docker compose up -d --wait postgres
docker compose exec -T postgres sh -ec 'exec pg_restore --exit-on-error --single-transaction -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < "$backup_dir/looksee.dump"
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM users) AS users, (SELECT count(*) FROM workflows) AS workflows"'
```

원래 PostgreSQL 18 볼륨과 덤프를 보관합니다. 쓰기를 재개하기 전에 롤백하려면 스택을 중지하고 `looksee-commit`에 저장한 커밋으로 돌아간 다음 `.env`의 볼륨 설정을 원래 값으로 복원하고 기존 스택을 시작합니다.

### 업그레이드 시 보관 기간

0.3.0에서 업그레이드한 뒤 첫 정리 작업은 기본값으로 30일이 지난 스냅샷, 알림, 완료된 전달 기록을 삭제합니다. 이전의 `*_RETENTION_DAYS` 변수 세 개는 더 이상 보관 기간을 설정하지 않습니다. 오래된 자료를 보존하려면 API를 중지한 상태에서 마이그레이션 `0003`을 적용하고 첫 정리 전에 정책을 설정하세요. 예시 정책은 세 범주를 모두 무기한 보관합니다. 사용자 지정 정책을 유지하려면 각 범주에 기존 일수를 입력합니다.

```bash
docker compose run --rm --build --no-deps api-migrate
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' <<'SQL'
INSERT INTO retention_settings (id, snapshots_days, alerts_days, deliveries_days)
VALUES (1, 0, 0, 0)
ON CONFLICT (id) DO NOTHING;
SQL
```

복원 결과와 보관 정책을 확인한 뒤 전체 스택을 시작하고 서비스 상태를 점검합니다. 이후 소유자는 **Settings → Retention**에서 각 기간을 조정할 수 있습니다.

```bash
docker compose up -d --build
docker compose ps -a
```

## 네이티브 서비스

개발할 때는 인프라를 컨테이너에서 실행하고 서비스는 소스 트리에서 실행할 수 있습니다. 저장소의 [CONTRIBUTING.md](https://github.com/okoflow/looksee/blob/main/CONTRIBUTING.md#development-setup)가 그 설정을 설명합니다.
