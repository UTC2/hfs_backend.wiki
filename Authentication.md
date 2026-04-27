# Authentication

`hfs_backend` uses JWT bearer tokens (HS256, `golang-jwt/jwt/v5`) signed with `SYSTEM_SECRET`, plus bcrypt at cost 12 for at-rest password hashing. There is also a transparent migration path for accounts created when the project still used MD5+salt.

## Token model

`POST /v1/login` and `POST /v1/refresh` both return:

```json
{
  "access_token":  { "token": "<jwt>", "created": "...", "expiry": 900 },
  "refresh_token": { "token": "<jwt>", "created": "...", "expiry": 2592000 }
}
```

- **Access token** lifetime: 15 minutes (`60 * 15`).
- **Refresh token** lifetime: 30 days (`60 * 60 * 24 * 30`).
- Both are signed with `SYSTEM_SECRET` (HS256) and carry `myClaims = { Payload: { user_id, role }, RegisteredClaims: { iat, exp } }`.
- The refresh endpoint **rotates**: a successful call invalidates the old refresh token's intent (it isn't tracked server-side, but the client should drop it).

## Registration

Endpoint: `POST /v1/register`.

```go
1. ShouldBind payload — binding tags enforce email format, password ≥ 8 chars, names required.
2. Look up by email → 409 ErrEmailExisted if found.
3. bcryptHash(password)            // cost 12, includes salt
4. UserCreate { Salt: "", Password: <bcrypt> }
5. INSERT INTO users
6. data.Mask(false) → assign base58 fake-id
7. Return 200 { "data": "<fake-id>" }
```

Source: `modules/user/userbiz/register.go`, transport at `modules/user/usertransport/ginuser/register.go`.

## Login flow

Endpoint: `POST /v1/login`.

```go
1. Find user by email → 401 ErrUsernameOrPasswordInvalid if not found
2. Detect hash format from stored Password prefix:
   - "$2a$" / "$2b$" / "$2y$" → bcrypt user
   - else                     → legacy md5(salt + password)
3. Verify with the matching hasher → 401 if mismatch
4. If legacy md5 verified: re-hash with bcrypt, UPDATE users set password=<new>, salt=''
5. Generate access + refresh JWTs
6. Return 200 with both tokens
```

Source: `modules/user/userbiz/login.go`. Migration failures are logged but never block the login.

### Legacy MD5 migration

Old accounts were stored as `md5(salt + password)` with `salt` as a 50-char alphanumeric string from the `salt` column. The migration is in-place and silent:

- The user logs in with their old password.
- We verify against the legacy hash.
- We bcrypt the same password and overwrite the row.
- Subsequent logins go through the bcrypt branch directly.

There is no "force migration" job — accounts that never log in remain on MD5. If you need to retire MD5 entirely, query for users whose `password` does not start with `$2` and force-reset them.

## Refresh flow

Endpoint: `POST /v1/refresh`.

```go
1. Validate the refresh JWT (signature + exp) → 401 ErrInvalidToken on failure
2. Mint a new access JWT (15min) and a new refresh JWT (30d) for the same payload
3. Return both
```

Source: `modules/user/userbiz/refresh.go`.

> The current implementation does **not** track refresh-token nonces server-side. A leaked refresh token is valid until expiry. If you need stricter semantics, add a `revoked_tokens` table and check a `jti` claim on each refresh.

## Authorization middleware

`middleware.RequiredAuth(appCtx)` is mounted on every write endpoint and on `/v1/profile`, `/v1/upload`. It:

1. Parses `Authorization: Bearer <token>`. Missing or malformed → 401 `ErrWrongAuthHeader`.
2. Validates the JWT against `SYSTEM_SECRET`. Expired or wrong signature → 401 `ErrInvalidToken`.
3. Loads the user from the database by `payload.user_id`. Not found → 404 `ErrUserNotFound`.
4. If the row's `status = 0` (banned/deleted) → 403 `ErrNoPermission`.
5. Stores the user in the gin context under `common.CurrentUser`. Handlers read it via `c.MustGet(common.CurrentUser).(common.Requester)`.

## Ownership checks

Authentication only proves *who* the requester is — it doesn't prove they own the resource. The `Update` and `Delete` business rules add the row check:

```go
if oldData.OwnerId != requesterId {
    return common.ErrNoPermission(errors.New("not the owner"))
}
```

This applies to `PATCH /v1/products/:id`, `DELETE /v1/products/:id`, `PATCH /v1/houses/:id`, and `DELETE /v1/houses/:id`.

## Rate limits

`POST /v1/login` and `POST /v1/register` are gated by an in-memory IP token bucket (`golang.org/x/time/rate`) at **5 requests/second, burst 10**. Excess requests get `429 ErrTooManyRequests`.

The limiter is per-process — restart resets the buckets, and there is no coordination between replicas. For multi-replica deployments, swap in a Redis-backed rate limiter.

## Threat model & known caveats

- **JWT secret in environment** — plaintext env var, no rotation tooling. Use a vault-backed secret if your platform supports it.
- **No session revocation** — logout is client-side only; until the access token expires, it remains valid. Add a token-revocation table if needed.
- **Refresh tokens not bound to the device** — anyone with the refresh token can mint access tokens. Consider client fingerprinting or short refresh lifetimes if exposure is a concern.
- **No password reset endpoint yet** — only registration, login, and refresh ship today.
