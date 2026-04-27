# Deployment

There are three supported delivery modes, in order of how production-y they are:

1. **Local docker-compose** — single host, dev/staging.
2. **deploy.sh** — `scp`/`ssh` an image to a remote host. Useful for single-VM staging.
3. **Tag-driven release** — push a `v*` tag and let GitHub Actions build, archive, and publish a `ghcr.io` image.

## docker-compose

```bash
docker-compose up --build -d
```

`docker-compose.yml` defines two services:

| Service | Image | Host port |
|---|---|---|
| `mariadb10.3` | `mariadb:10.3` | `3313` (DB), seeded from `initDB/initdb.d/` on first boot |
| `hfs_backend` | local build via `Dockerfile` | `8080` |

Both services read `.env`. The DB persists data inside the named container until you remove it.

> The Mariadb port is exposed for convenience. Bind it to `127.0.0.1` or remove the mapping for any internet-facing host.

## `deploy.sh`

`deploy.sh` cross-compiles a static Linux binary, builds the Docker image, and optionally ships it over SSH:

```bash
APP_NAME=hfs_backend DEPLOY_TARGET=user@host ./deploy.sh
```

| Variable | Default | Purpose |
|---|---|---|
| `APP_NAME` | `hfs_backend` | Image and tar name |
| `DEPLOY_TARGET` | (empty) | If empty, `deploy.sh` builds the local image and exits |
| `DEPLOY_REMOTE_SCRIPT` | `./deploy/remote.sh` | Script piped via `ssh user@host 'bash -s'` after the image arrives |

The script is `set -euo pipefail` and skips the remote step entirely when `DEPLOY_TARGET` is unset, so you can use it as a build-only command in development.

The remote script is **not** in the repo — provide your own `deploy/remote.sh` (loads the tar, restarts the container, etc.) before pointing `deploy.sh` at a real host.

## Dockerfile

```Dockerfile
FROM alpine
RUN apk update && apk add ca-certificates && rm -rf /var/cache/apk/*
RUN update-ca-certificates
WORKDIR /app/
ADD ./app /app/
ENTRYPOINT ["./app"]
```

The image expects a pre-built `./app` binary at the build context root — that's why `deploy.sh` runs `go build` before `docker build`. If you'd rather build inside Docker, replace the `Dockerfile` with a multi-stage build using `golang:1.25-alpine`.

## CI workflows

### `.github/workflows/test.yml` — tests on every push/PR to `dev`

Three jobs:

- **lint** — `golangci-lint` (latest)
- **test** — `go vet ./...` then `go test -v -covermode=count ./...` on Go 1.25
- **coverage** — runs the same tests, exports `coverage.lcov`, uploads to Coveralls

### `.github/workflows/upload_assets.yml` — releases on `v*` tags

Two jobs:

- **build (GoReleaser)** — releases binaries based on a `.goreleaser.yaml` (not yet committed; add one before tagging)
- **docker-image** — builds the image, tags it with `${TAG}`, `${SHA}`, and `latest`, and pushes to `ghcr.io/UTC2/hfs_backend`

### Cutting a release

```bash
git tag -a v0.1.0 -m "first cut"
git push origin v0.1.0
```

The release workflow does the rest. Keep tags semver-shaped (`v0.1.0`, `v1.0.0-rc.1`).

## Production checklist

- `CORS_ALLOWED_ORIGINS` set to a real allowlist (not `*`).
- `SYSTEM_SECRET` ≥ 32 bytes, generated from a CSPRNG.
- MariaDB port `3313` is **not** exposed publicly.
- TLS termination handled by an upstream proxy (the API itself only speaks plaintext HTTP).
- Persistent volume mounted for `mariadb10.3` data — the default compose stack stores data inside the container.
- Application logs collected (the binary writes to stdout/stderr; gin's default logger is enabled).
- Rate-limiter is per-process, in-memory. Behind multiple replicas, push it down to a shared store (Redis) or terminate it at the edge.
