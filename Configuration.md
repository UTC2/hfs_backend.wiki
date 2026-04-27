# Configuration

`hfs_backend` reads its entire configuration from environment variables. `main.go` calls `loadConfig()` at startup; if any required variable is empty (or whitespace-only), the process logs and exits before opening any sockets.

## Required

| Variable | Purpose |
|---|---|
| `DBConnectionStr` | GORM DSN, e.g. `user:pass@tcp(host:3306)/db?charset=utf8mb4&parseTime=True&loc=Local` |
| `S3BucketName` | S3 bucket for uploaded images |
| `S3Region` | AWS region of the bucket |
| `S3APIKEY` | AWS access key id |
| `S3Secretkey` | AWS secret access key |
| `S3Domain` | Public domain prefix used to form image URLs (`<S3Domain><object-key>`) |
| `SYSTEM_SECRET` | HMAC key used to sign and validate JWT access and refresh tokens |

## Optional

| Variable | Default | Purpose |
|---|---|---|
| `CORS_ALLOWED_ORIGINS` | `*` | Comma-separated allowlist passed to `gin-contrib/cors`. Setting `*` disables credentialed CORS. |
| `REFRESH_SECRET` | unused | Reserved for a future split between access and refresh signing keys. The current build signs both with `SYSTEM_SECRET`. |

## Compose-specific

`docker-compose.yml` reads the same `.env`, plus a few keys that only the MariaDB container needs:

| Variable | Purpose |
|---|---|
| `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` | MariaDB bootstrap |
| `MOUNTED_SHARED_DIRECTORY` | Mount point for `./initDB` inside the DB container (default `/app`) |
| `TZ` | Timezone for both containers |

## Files

| File | Tracked? | Purpose |
|---|---|---|
| `.env.example` | yes | Minimal example — DSN + MariaDB bootstrap |
| `dev.env.example` | yes | Comprehensive example with all S3, JWT, and CORS keys (values redacted) |
| `.env`, `dev.env` | **no** | `.gitignore` blocks every `*.env` file except `*.env.example` |

> **Never commit a real `.env`.** If you accidentally do, rotate every secret it contained — git history retains the file even after a follow-up `git rm`.

## Security defaults you should change in production

- **`CORS_ALLOWED_ORIGINS`** — default `*` is convenient for development but disables credentialed CORS. In production, set it to a specific origin so the browser will send cookies and `Authorization` headers cross-origin.
- **`SYSTEM_SECRET`** — use ≥32 bytes of entropy. Rotate by rolling out a new value and accepting brief sign-out for active sessions.
- **`docker-compose.yml`** — exposes MariaDB on `3313`. Don't expose this port in production deployments; bind to `127.0.0.1` or remove the port mapping.
