# Getting Started

## Prerequisites

- Go 1.25 or later
- Docker + Docker Compose (for the local DB and full stack)
- A configured AWS S3 bucket (or any S3-compatible service) for image uploads

## Clone and configure

```bash
git clone https://github.com/UTC2/hfs_backend.git
cd hfs_backend
cp dev.env.example .env
```

Open `.env` and fill in real values for every key. The service refuses to start if any required key is empty — see [Configuration](Configuration) for the full list.

## Run with Docker Compose

```bash
docker-compose up --build
```

This brings up two services:

- `mariadb10.3` — MariaDB on host port `3313` (container port `3306`). On first boot it loads `initDB/initdb.d/common-init.sql`.
- `hfs_backend` — the API, exposed on host port `8080`.

Smoke test:

```bash
curl http://localhost:8080/ping
# {"message":"pong"}
```

## Run the binary directly

If you already have a database running:

```bash
go build -o hfs_backend
DBConnectionStr='user:pass@tcp(host:3306)/db?charset=utf8mb4&parseTime=True&loc=Local' \
S3BucketName=... S3Region=... S3APIKEY=... S3Secretkey=... S3Domain=... \
SYSTEM_SECRET=... \
./hfs_backend
```

The process binds to `:8080` by default (Gin's default). Set `PORT` if you need to override.

## Common workflows

| Task | Command |
|---|---|
| Compile everything | `go build ./...` |
| Static analysis | `go vet ./...` |
| Run tests | `go test ./...` |
| Tidy modules | `go mod tidy` |
| Reset DB seed | restart the `mariadb10.3` container with the volume cleared |

`go vet` is enforced in CI — treat warnings as build failures.

## Reseeding the database

The schema and any committed seed data live in `initDB/initdb.d/common-init.sql`. To regenerate it from a running compose stack:

```bash
docker exec hfs_database \
  mysqldump -u hfs_user --password=hfs_password hfs_database \
  > initDB/initdb.d/common-init.sql
```

> Adjust the credentials to match your `.env`. Never commit a dump that contains real PII.
