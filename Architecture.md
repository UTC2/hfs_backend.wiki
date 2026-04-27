# Architecture

The codebase follows a per-module clean-architecture split, with cross-cutting components held in `component/` and `common/`.

## Top-level layout

```
component/                 dependency-injection singletons
common/                    shared primitives (AppError, paging, salt, SQLModel, UID, response builders)
middleware/                Recover, RequiredAuth, RateLimit
modules/<feature>/
  ├ <feature>model/        GORM/JSON struct definitions
  ├ <feature>biz/          business rules (validation, ownership, side-effect orchestration)
  ├ <feature>storage/      SQL queries via GORM
  └ <feature>transport/    HTTP handlers (currently only gin*)
initDB/initdb.d/           SQL seed (auto-loaded by docker-compose)
.github/workflows/         CI definitions
```

The current modules are `user`, `product`, `house`, `upload`, plus the small read-only `productLike` and `houseLike` helpers.

## Layer responsibilities

| Layer | Allowed to depend on | Owns |
|---|---|---|
| `transport/gin*` | `biz`, `model`, `common`, `component`, `middleware` | HTTP binding, error → JSON, calls into biz |
| `biz` | `model`, `storage` interfaces it declares | Business rules, validation, authorization |
| `storage` | `model`, GORM | SQL queries, table mapping |
| `model` | `common` | Structs, table names, error constants |

The biz layer **declares** the storage interface it needs (`type UpdateProductStore interface { ... }`). The concrete `storage.NewSQLStore(db)` returned by the storage package implements that interface implicitly. This keeps biz testable with fakes.

## Dependency injection

`component.AppContext` is the single DI container, built once in `main.go` and passed through every gin handler closure:

```go
type AppContext interface {
    GetMainDBConnection() *gorm.DB
    UploadProvider() uploadprovider.UploadProvider
    SecretKey() string
}
```

Handlers receive `appCtx`, build a fresh storage + biz per request, then invoke biz. Storage and biz are cheap value types — there is no pooling needed.

## Error model

`common.AppError` is the only structured error returned by the API:

```go
type AppError struct {
    StatusCode int    `json:"status_code"`
    RootErr    error  `json:"_"`
    Message    string `json:"message"`
    Log        string `json:"log"`
    Key        string `json:"error_key"`
}
```

All transport handlers normalize errors through a small `abortErr(c, err)` helper:

```go
func abortErr(c *gin.Context, err error) {
    if appErr, ok := err.(*common.AppError); ok {
        c.AbortWithStatusJSON(appErr.StatusCode, appErr)
        return
    }
    appErr := common.ErrInternal(err)
    c.AbortWithStatusJSON(appErr.StatusCode, appErr)
}
```

Recover middleware (`middleware.Recover`) catches any unexpected panic and converts it to the same shape, so a stray `nil` deref still produces a JSON error rather than a connection-reset.

## Identifiers

Every row that surfaces over the API has both:

- A bigint primary key (`id`) — internal, never serialized.
- A base58 "fake id" (`FakeId`) computed from `(local_id, db_type, schema_version)` — the public identifier in JSON and URLs.

The `common.UID` helpers handle encode/decode. Handlers expose `FakeId.String()` and accept it back via `common.FromBase58`.

## Identity of the requester

`middleware.RequiredAuth` decodes the bearer token, loads the user, and stores it in the gin context under `common.CurrentUser`. Anything in the auth-gated path can do:

```go
requester := c.MustGet(common.CurrentUser).(common.Requester)
ownerId := requester.GetUserId()
```

`common.Requester` is satisfied by `*usermodel.User`. Biz functions that need the caller's id take it as an explicit `requesterId int` parameter — biz never reaches into HTTP context.

## Why the transport layer is "panic-thin"

Most transport handlers used to call `panic(err)` and rely on Recover middleware to serialize the error. That worked but had two issues:

1. Some handlers mixed `panic(...)` with `c.JSON(401, ...)` *without* a `return` — error paths fell through to the success response.
2. Test ergonomics: a handler that panics is harder to exercise than one that returns.

Current style: handlers call `abortErr(c, err); return` for every error path, leaving Recover middleware as a true safety net for unexpected panics only.
