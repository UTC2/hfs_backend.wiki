# Database Schema

The schema lives in `initDB/initdb.d/common-init.sql` and is auto-loaded by the MariaDB container on first boot. The file is a `mysqldump` snapshot, so it contains both DDL and any seed data that was in the source database when it was dumped.

## Active tables

| Table | Purpose | Notable columns |
|---|---|---|
| `users` | Accounts, auth | `email`, `password` (varchar 255 — fits bcrypt), `salt` (legacy MD5), `role` enum(user/admin/shipper), `status` |
| `products` | Product listings | `owner_id`, `sku`, `name`, `regular_price`, `discount_price`, `quantity`, `status`, `created_at`, `updated_at` |
| `houses` | House listings | `owner_id`, `name`, `lat`, `lng`, `price`, ~25 amenity flags, `room_images` (JSON), `status` |
| `images` | Uploaded image metadata | `url`, `width`, `height` |
| `uploads` | Upload records | `url`, `width`, `height` |
| `product_likes` | Like counter rows | `product_id`, `user_id` |
| `house_likes` | Like counter rows | `house_id`, `user_id` |

All "active" tables embed the `common.SQLModel` shape:

```go
Id        int        // bigint, hidden in JSON
FakeId    *UID       // base58 — surfaced as "id" in JSON
Status    int        // 1 = live, 0 = soft-deleted
CreateAt  *time.Time // column created_at
UpdateAt  *time.Time // column updated_at
```

## Ownership

Both `products.owner_id` and `houses.owner_id` reference `users.id`. Update and delete biz functions enforce `oldData.OwnerId == requesterId` before mutating the row. See [Authentication › Ownership checks](Authentication#ownership-checks).

## Soft delete

Delete operations set `status = 0` instead of issuing `DELETE FROM`. List/get queries currently do **not** filter on `status` — that is on the backlog. If you need a "live only" view today, add `WHERE status != 0` at the storage layer.

## Like counters

`product_likes` and `house_likes` are append-only join tables (one row per user-likes-thing). The `productLike/storage` and `houseLike/storage` packages aggregate counts via a `GROUP BY` and join the result into list responses (`Product.LikeCount`, `House.LikeCount`).

## Legacy / unused tables

The schema dump still carries tables from a prior food-delivery iteration of the project: `restaurants`, `foods`, `food_likes`, `food_ratings`, `coupons`, `categories`, `tags`, `roles`. None of them are referenced by current Go code. They can be dropped in a future schema cleanup; for now they exist mainly to keep the dump runnable end-to-end.

## Regenerating the dump

When you change the schema, refresh the seed:

```bash
docker exec hfs_database \
  mysqldump -u hfs_user --password=hfs_password hfs_database \
  > initDB/initdb.d/common-init.sql
```

Adjust the credentials to match your `.env`. Inspect the diff before committing — `mysqldump` shuffles row order in `INSERT` statements run-to-run, which inflates diffs.

## Things to know

- `users.password` is `varchar(255)`. Older snapshots had `varchar(50)`, which would silently truncate bcrypt hashes (60 chars). If you import an old dump, run `ALTER TABLE users MODIFY password VARCHAR(255) NOT NULL`.
- The `houses.air_conditioner` column was historically misspelled `air_conditionder`. Recent schema fixes the typo; if you have a live database from before that fix, run `ALTER TABLE houses CHANGE air_conditionder air_conditioner TINYINT(1) DEFAULT 0`.
- `products` originally had `inserted_at`/`updated_at`. The current schema standardizes on `created_at`/`updated_at` to match `common.SQLModel`.
