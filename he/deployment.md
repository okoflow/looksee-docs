[תיעוד](index.md) / פריסה

# פריסה

[תחילת העבודה](getting-started.md) מריץ את Looksee על מכונה אחת. עמוד זה מכסה שרת שאנשים אחרים משתמשים בו: כתובות, TLS דרך פרוקסי הפוך (reverse proxy), הסקה על GPU, גיבויים ושדרוגים.

## שרת ברשת שלכם

הגדירו את `WEBRTC_HOST_IP` ב-`.env` לכתובת שבה המשתמשים מגיעים לשרת, למשל `192.168.1.20`. דפדפנים מתחברים לכתובת זו לווידאו חי, וכתובות `RUNTIME_*` שבברירת המחדל מכוונות את Studio אליה. הגדירו את הסיסמאות לפי [הוראות ההתקנה](getting-started.md#התקנה) והפעילו את השירותים.

```bash
docker compose up -d --build
```

Studio נמצא בכתובת `http://192.168.1.20:3000`. מצלמות רשת של הדפדפן אינן עובדות בהגדרה זו: דפדפנים מאפשרים גישה למצלמה רק ב-`localhost` או דרך HTTPS, ולכן תהליך עבודה עם מצלמת רשת זקוק להגדרת ה-TLS שלהלן.

## TLS עם פרוקסי הפוך

סיימו את ה-TLS בפרוקסי הפוך שלפני Studio, ה-API ופורט ה-WebRTC של MediaMTX. הדוגמה משתמשת ב-[Caddy](https://caddyserver.com/), שמשיג תעודות ומעביר WebSockets בלי תצורה נוספת; כל פרוקסי שמעביר שדרוגי WebSocket עובד.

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

כוונו את Studio ואת ה-API לשמות הציבוריים ב-`.env`:

```bash
WEBRTC_HOST_IP=203.0.113.10          # the server's public address, for WebRTC media
RUNTIME_API_URL=https://studio.example.com/looksee-api
RUNTIME_WS_URL=wss://studio.example.com/looksee-api
RUNTIME_MEDIAMTX_WEBRTC_URL=https://media.example.com
CORS_ORIGIN_REGEX=^https://studio\.example\.com$
AUTH_COOKIE_SECURE=true
```

הפרוקסי בדוגמה משתמש בפורטים של המארח לפי ברירות המחדל. אם שיניתם את `WEB_PORT`,‏ `API_PORT` או `MTX_WEBRTC_PORT`, עדכנו את הפורט המתאים ב-Caddyfile.

Caddy מסיר את הקידומת `/looksee-api` לפני העברת בקשות HTTP ו-WebSocket ל-API. ל-Studio ול-API יש אותו שם מארח ציבורי, ולכן הדפדפן שולח את העוגייה `looksee_session` גם בפתיחת דפי Studio. שרת Studio בודק את הסשן דרך הכתובת הפנימית `SERVER_API_URL`. איתות WebRTC עובר דרך הפרוקסי. לתעבורת המדיה פתחו בחומת האש את פורט ה-UDP שבמשתנה `MTX_WEBRTC_ICE_PORT` (ברירת המחדל היא `8189`), כדי שהדפדפנים יוכלו להתחבר ישירות ל-`WEBRTC_HOST_IP`.

אתחלו את השירותים המושפעים אחרי עריכת `.env`:

```bash
docker compose up -d
```

## הסקה על GPU

אימג' ההסקה שנבנה באמצעות Compose מריץ מודלים על ה-CPU. ONNX Runtime מעדיף CUDA כשהוא זמין, ולחבילה `looksee-inference` יש תוסף `gpu` שמתקין `onnxruntime-gpu` במקום `onnxruntime`. ה-Dockerfile חושף לכך שני ארגומנטי בנייה:

| ארגומנט | ברירת מחדל | מטרה |
| --- | --- | --- |
| `TARGET` | `cpu` | איזה תוסף להתקין: `cpu` או `gpu` |
| `BASE_IMAGE` | `python:3.12-slim-trixie` | אימג' הבסיס; בניית GPU זקוקה לאימג' עם CUDA runtime ו-cuDNN שמתאימים לגרסת ONNX Runtime, ועם Python 3.12 |

בנו והריצו עם קובץ override של Compose שמעביר את ה-GPU:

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

המארח זקוק לדרייבר של NVIDIA ול-NVIDIA Container Toolkit. בהפעלה, לוג ההסקה מפרט את ספקי הביצוע ש-ONNX Runtime מצא; `CUDAExecutionProvider` מאשר שה-GPU בשימוש.

## תכנון קיבולת

עלות הזיהוי היא מספר הרצות המודל בשנייה על פני כל המצלמות: סכום **Checks per second** של כל צמתי Detect. עלות הפענוח תלויה ברזולוציית הזרם ובקצב הפריימים, ללא קשר לזיהוי. שני מנופים שומרים על פריסת CPU נוחה:

- השתמשו בזרמי המשנה של המצלמות ב-720p או פחות.
- השאירו את **Checks per second** על 1 עד 2, אלא אם התרחיש דורש יותר.

העלו את `INFERENCE_CPUS` ואת `INFERENCE_MEMORY` ככל שמתווספות מצלמות. ה-API, PostgreSQL ו-Valkey קלים בהשוואה. הריצו עותק API אחד: מצב המסננים וזמני הצינון חיים בזיכרון של ה-API.

## גיבויים

מתוך עותק הקוד של ההתקנה הפעילה, עצרו את הכתיבה וצרו גיבוי מחוץ למאגר. הפקודה `pg_dump` משתמשת בשם מסד הנתונים ובתפקיד שמוגדרים בקונטיינר PostgreSQL הפעיל. הפקודה `docker compose cp` מעתיקה את מפתח החתימה ואת הסרטונים שהועלו מתוך קונטיינרי השירותים העצורים של הפרויקט הנוכחי. הריצו את הפקודות באותו מסוף ושמרו את נתיב הספרייה שמודפס בסוף.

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

כדי לגבות גם תמונות מצב של אירועים, העתיקו אותן לפני הפעלת ה-API.

```bash
docker compose cp -a api:/data/snapshots/. - > "$backup_dir/api_snapshots.tar"
```

שמרו עם הגיבוי עותק פרטי של `.env` ושל חבילות מותאמות מתוך `models/`. אם הסרטונים מאוחסנים ב-S3 חיצוני, גבו את ה-bucket בנפרד. לאחר גיבוי שגרתי אפשר לחזור לאותה גרסה באמצעות `docker compose up -d`. לקראת שדרוג השאירו את היישום עצור והמשיכו לפי ההוראות בהמשך.

לשחזור בהתקנה חדשה השתמשו בתצורה שנשמרה ובאותו תפקיד של PostgreSQL. הגדירו ב-`backup_dir` את הנתיב לספריית הגיבוי. צרו את קונטיינרי היעד וטענו את הארכיונים לפני הפעלת היישום.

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

הפעילו את הגרסה ששוחזרה באמצעות `docker compose up -d`. אם השחזור הוא חלק משדרוג מ-0.3.0, השלימו תחילה את שלב הגדרת זמני השמירה שבהמשך.

## שדרוגים

קראו את [יומן השינויים](changelog.md) ו[צרו גיבוי](#גיבויים) מתוך הגרסה הישנה. השאירו את ה-API עצור ואת PostgreSQL פועל. עדכנו את ה-API, שירות ההסקה ו-Studio מאותו קומיט של Looksee. קובץ Compose קובע בנפרד גרסה תואמת של MediaMTX.

שמרו את מזהה הקומיט הנוכחי, רשמו את מספר המשתמשים ותהליכי העבודה, ואז עצרו את PostgreSQL. המשיכו לאחר שהגיבוי והפקודות הבאות הושלמו בהצלחה.

```bash
git rev-parse HEAD > "$backup_dir/looksee-commit"
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM users) AS users, (SELECT count(*) FROM workflows) AS workflows"'
docker compose stop postgres
```

עברו לתג של גרסה 0.4.0.

```bash
git fetch --tags origin
git switch --detach v0.4.0
```

### מעבר מ-PostgreSQL 18 ל-19

אם ההתקנה כבר משתמשת ב-PostgreSQL 19, השאירו את ה-volume הקיים, הריצו `docker compose up -d --wait postgres` והמשיכו להגדרת זמני השמירה.

במעבר מ-PostgreSQL 18, הגדירו ב-`.env` את `POSTGRES_VOLUME_NAME` לשם חדש ופנוי של volume ייעודי להתקנה, למשל `looksee_pg19_data`. שמרו על שם פרויקט Compose, שם מסד הנתונים, התפקיד ושאר ה-volumes. הפעילו רק את PostgreSQL 19, שחזרו את הגיבוי והשוו את מספר הרשומות לערכים שנרשמו בגרסה 18.

```bash
docker compose up -d --wait postgres
docker compose exec -T postgres sh -ec 'exec pg_restore --exit-on-error --single-transaction -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < "$backup_dir/looksee.dump"
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM users) AS users, (SELECT count(*) FROM workflows) AS workflows"'
```

שמרו את ה-volume המקורי של PostgreSQL 18 ואת הגיבוי. כדי לחזור לגרסה הישנה לפני חידוש הכתיבה, עצרו את השירותים, חזרו לקומיט השמור ב-`looksee-commit`, החזירו את הגדרת ה-volume הקודמת ב-`.env` והפעילו את הגרסה הישנה.

### זמני שמירה בעת שדרוג

כברירת מחדל, הניקוי הראשון אחרי שדרוג מגרסה 0.3.0 מוחק תמונות מצב, התראות ומשלוחים שהסתיימו לפני יותר מ-30 יום. שלושת משתני `*_RETENTION_DAYS` הישנים כבר אינם קובעים את זמני השמירה. כדי לשמור נתונים ישנים, השאירו את ה-API עצור, החילו את מיגרציה `0003` וקבעו מדיניות לפני הניקוי הראשון. הדוגמה שומרת את שלוש הקטגוריות ללא הגבלת זמן. למדיניות מותאמת, הציבו לכל קטגוריה את מספר הימים שהוגדר בה בעבר.

```bash
docker compose run --rm --build --no-deps api-migrate
docker compose exec -T postgres sh -ec 'exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' <<'SQL'
INSERT INTO retention_settings (id, snapshots_days, alerts_days, deliveries_days)
VALUES (1, 0, 0, 0)
ON CONFLICT (id) DO NOTHING;
SQL
```

אחרי בדיקת השחזור ומדיניות השמירה, הפעילו את כל השירותים ובדקו את מצבם. הבעלים יכול לשנות בהמשך כל תקופה במסך **Settings → Retention**.

```bash
docker compose up -d --build
docker compose ps -a
```

## שירותים מקומיים

לפיתוח, התשתית יכולה לרוץ בקונטיינרים בזמן שהשירותים רצים מעץ המקור. [CONTRIBUTING.md](https://github.com/okoflow/looksee/blob/main/CONTRIBUTING.md#development-setup) במאגר מתאר הגדרה זו.
