# hfs_backend

`hfs_backend` is a Go REST API for a house and product marketplace. It exposes public listings, authenticated CRUD with per-row ownership, and S3-backed image uploads.

This wiki is the long-form documentation. The repo's [`readme.md`](https://github.com/UTC2/hfs_backend/blob/dev/readme.md) is the quick-start.

## Navigation

- **[Getting Started](Getting-Started)** — clone, build, run locally with `docker-compose`.
- **[Configuration](Configuration)** — every environment variable the service reads.
- **[API Reference](API-Reference)** — every endpoint: method, path, auth, request, response, errors.
- **[Authentication](Authentication)** — register / login / refresh, JWT, bcrypt, and the legacy MD5 → bcrypt migration.
- **[Architecture](Architecture)** — module layout, clean-architecture conventions, dependency-injection wiring.
- **[Database Schema](Database-Schema)** — tables, columns, ownership model.
- **[Deployment](Deployment)** — Docker, CI workflows, `deploy.sh`, release process.

## Stack at a glance

| Layer | Choice |
|---|---|
| Language | Go 1.25 |
| HTTP | gin-gonic/gin v1.12 |
| ORM | gorm.io/gorm v1.20 (MySQL driver) |
| DB | MariaDB 10.3 |
| Auth | golang-jwt/jwt v5 + bcrypt cost 12 |
| Storage | AWS S3 |
| Security middleware | gin-contrib/cors, golang.org/x/time/rate (per-IP rate limiter) |

## Status

The codebase is on the `dev` branch (default). Auth was hardened in [PR #1](https://github.com/UTC2/hfs_backend/pull/1) (bcrypt, JWT v5, refresh-token rotation, transparent MD5 migration). Subsequent work added explicit error responses across transport layer, ownership checks on edits, CORS, IP rate limiting on `/login` and `/register`, startup env validation, and CI rewiring to Go 1.25 on `dev`.
