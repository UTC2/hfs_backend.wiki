# API Reference

Base URL: `http://<host>:8080`. All non-trivial endpoints live under `/v1`.

Authenticated endpoints require an `Authorization: Bearer <access_token>` header. Missing/expired tokens return `401 ErrInvalidToken`. Banned or deleted users (`status = 0`) return `403 ErrNoPermission`.

## Errors

Every non-2xx response uses the `AppError` shape:

```json
{
  "status_code": 400,
  "message": "human-readable message",
  "log": "underlying error string",
  "error_key": "ErrInvalidRequest"
}
```

`error_key` is stable; clients should branch on it. `message` is for display. `log` echoes the wrapped error for debugging.

## Health

### `GET /ping`

Liveness check. No auth.

```http
HTTP/1.1 200 OK
{"message":"pong"}
```

## Auth

### `POST /v1/register`

Create a new user. Rate-limited to 5 req/s per IP, burst 10.

```json
{
  "email": "alice@example.com",
  "password": "min8chars",
  "first_name": "Alice",
  "last_name": "Example"
}
```

Validation: `email` must be a valid email, `password` ≥ 8 chars, names required.

| Status | Body | Reason |
|---|---|---|
| 200 | `{ "data": "<base58 fake-id>" }` | Account created |
| 400 | `ErrInvalidRequest` | Failed binding/validation |
| 409 | `ErrEmailExisted` | Email already exists |
| 429 | `ErrTooManyRequests` | Rate limit |

### `POST /v1/login`

Authenticate. Rate-limited to 5 req/s per IP, burst 10.

```json
{ "email": "alice@example.com", "password": "min8chars" }
```

| Status | Body | Reason |
|---|---|---|
| 200 | `{ "data": { "access_token": {...}, "refresh_token": {...} } }` | OK |
| 401 | `ErrUsernameOrPasswordInvalid` | Wrong credentials |
| 429 | `ErrTooManyRequests` | Rate limit |

Each token object: `{ "token": "<jwt>", "created": "<rfc3339>", "expiry": <seconds> }`. Access tokens last 15 minutes (`60*15`), refresh tokens last 30 days (`60*60*24*30`).

Legacy MD5 accounts: see [Authentication](Authentication#legacy-md5-migration).

### `POST /v1/refresh`

Mint a new pair of tokens, rotating the refresh token.

```json
{ "refresh_token": "<jwt>" }
```

| Status | Body | Reason |
|---|---|---|
| 200 | Same shape as `/login` | OK |
| 401 | `ErrInvalidToken` | Expired, malformed, or wrong-signature refresh token |

## Profile & uploads (auth required)

### `GET /v1/profile`

Returns the current user.

### `POST /v1/upload`

Upload an image to S3. `multipart/form-data` request.

| Field | Required | Purpose |
|---|---|---|
| `file` | yes | The image bytes (jpeg, png, etc.) |
| `folder` | no, default `img` | S3 key prefix (`<folder>/<nanosecond>.<ext>`) |

Response includes the public S3 URL, image dimensions, and extension.

## Products

`OwnerId` is stamped from the access token on create — clients cannot specify it.

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/v1/products` | – | Filter `?id=`, paging via `?page=&limit=&cursor=` |
| GET | `/v1/products/:id` | – | `id` is the base58 fake-id |
| POST | `/v1/products` | yes | `name` required, `quantity ≥ 1` |
| PATCH | `/v1/products/:id` | yes (owner) | 403 if not the owner; 404 if soft-deleted |
| DELETE | `/v1/products/:id` | yes (owner) | Soft delete (`status = 0`) |

## Houses

Same shape as products, plus the richer house schema (lat/lng, amenity flags, prices, address).

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/v1/houses` | – | Paginated |
| GET | `/v1/houses/:id` | – | |
| POST | `/v1/houses` | yes | `name` required |
| PATCH | `/v1/houses/:id` | yes (owner) | |
| DELETE | `/v1/houses/:id` | yes (owner) | Soft delete |

## Pagination

List endpoints accept:

| Query | Default | Purpose |
|---|---|---|
| `page` | 1 | 1-indexed page |
| `limit` | 50 | Page size |
| `cursor` | (empty) | Base58 fake-id of the last seen row (cursor pagination) |

The response includes a `paging.next_cursor` populated from the last item, suitable for the next request.
