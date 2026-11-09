> This page mirrors the [docs](https://mizzle.readthedocs.io/en/latest/). Edit `docs/features.md` in the repo.

# All features

Every feature in one page, each with a short example. The links go to the full guide. The
examples use `Users` and `Posts` from [Getting started](Getting-started).

## Schema

**Tables and columns.** A table is a class; columns come from `mizzle.pg`.
[More](Schema#column-types)

```python
@final
class Users(Table, name="users"):
    id = serial().primary_key()
    email = varchar(255).not_null().unique()
    bio = text()
```

**Defaults and on_update.** Database defaults, Python defaults, and values set on every
update. [More](Schema#nullability-defaults-and-on_update)

```python
views = integer().not_null().default(0)
updated_at = timestamp(tz=True).not_null().default(sql("now()")).on_update_now()
```

**Keys, unique and check constraints.** [More](Schema#primary-keys-unique-and-check)

```python
weight = integer().not_null().check(sql("weight > 0"))
# in config(): primary_key(cls.a, cls.b), unique(cls.x, cls.y), check("name", sql(...))
```

**Foreign keys.** Single or composite, with actions and deferrable.
[More](Schema#foreign-keys)

```python
author_id = integer().not_null().references(lambda: Users.id, on_delete="cascade")
```

**Indexes.** Expression, partial, unique, gin/gist/hnsw with opclasses, storage options.
[More](Schema#indexes)

```python
index("users_lower_email").on(lower(cls.email)).where(eq(cls.deleted, False))
```

**Enums.** A Python `Enum` becomes a PostgreSQL enum. [More](Schema#enums)

```python
status = pg_enum(Status).not_null().default(Status.DRAFT)
```

**Columns of other types.** Domains, composites, ranges, `citext` and any extension type,
with `decode=` / `encode=`. [More](Schema#columns-of-other-types)

```python
nights = custom("int4range")
qty = custom("posint", py_type=int)
```

**Identity and generated columns.** [More](Schema#identity-and-generated-columns)

```python
id = integer().primary_key().generated_always_as_identity()
total = numeric(12, 2).generated_always_as(sql("qty * unit_price"))
```

**Schemas.** Tables in any PostgreSQL schema. [More](Schema#schemas)

```python
class AuditLog(Table, name="audit_log", schema="archive"): ...
```

**Relations.** `one` and `many`, for relational queries. [More](Schema#relations)

```python
posts = many(lambda: Posts)
author = one(lambda: Users, fields=lambda: [Posts.author_id], references=lambda: [Users.id])
```

**Views and materialized views.** [More](Migrations-and-database-objects#views)

```python
class PostCounts(View, name="post_counts"): ...  # columns + a query
await db.refresh(DailyPosts, concurrently=True)
```

**Row-level security, policies and roles.** [More](Migrations-and-database-objects#row-level-security-and-policies)

```python
rls(), policy("own_posts", using=eq(cls.author_id, sql("current_setting('app.user_id')::int")))
```

**Table options.** Comments, unlogged tables, storage parameters.

```python
class Org(Table, name="org", comment="customers", unlogged=False, storage={"fillfactor": 70}): ...
```

## Queries

**Select.** Whole rows, chosen columns as tuples, or named columns as dicts.
[More](Queries#select)

```python
users = await db.select().from_(Users)
pairs = await db.select(Users.id, Users.email).from_(Users)
```

**Where.** `eq`, `ne`, `gt`, `in_`, `between`, `like`, `ilike`, `is_null`, `and_`, `or_`,
`not_`... [More](Queries#where)

```python
await db.select().from_(Posts).where(and_(gt(Posts.views, 10), ilike(Posts.title, "%hi%")))
```

**Joins.** Inner, left, right, full; the optional side is typed `| None`.
[More](Queries#joins)

```python
await db.select(Users, Posts).from_(Users).left_join(Posts, eq(Posts.author_id, Users.id))
```

**Order, limit, offset.** [More](Queries#order-limit-offset)

```python
await db.select().from_(Posts).order_by(desc(Posts.views, nulls="last")).limit(20).offset(40)
```

**Group by and aggregates.** `count`, `sum_`, `avg`, `min_`, `max_`, `having`.
[More](Queries#group-by-and-aggregates)

```python
await db.select(Posts.author_id, count()).from_(Posts).group_by(Posts.author_id)
```

**Expressions and functions.** Arithmetic, string functions, `coalesce`, `cast`, any SQL
function with `func`. [More](Queries#expressions-and-functions)

```python
await db.select(lower(Users.email), coalesce(Users.bio, "")).from_(Users)
```

**CASE.** [More](Queries#case)

```python
case_().when(gt(Posts.views, 100), "hot").else_("cold")
```

**Dates and times.** `now`, `date_trunc`, `extract`, timedelta arithmetic.
[More](Queries#dates-and-times)

```python
await db.select(date_trunc("month", Events.starts_at)).from_(Events)
```

**Subqueries.** `in_`, `exists`, and subqueries in `FROM`. [More](Queries#subqueries)

```python
await db.select().from_(Users).where(in_(Users.id, db.select(Posts.author_id).from_(Posts)))
```

**CTEs, also recursive.** [More](Queries#ctes)

```python
ranked = db.select({"id": Posts.id}).from_(Posts).cte("ranked")
await db.with_(ranked).select(ranked.c("id", int)).from_(ranked)
```

**Window functions.** `row_number`, `rank`, `lag`, `lead`, running totals.
[More](Queries#window-functions)

```python
row_number().over(partition_by=Posts.author_id, order_by=desc(Posts.views))
```

**Union, intersect, except.** [More](Queries#union-intersect-except)

```python
await staff.union(writers).order_by(Users.id)
```

**Aliases.** The same table twice in one query. [More](Queries#aliases)

```python
manager = alias(Users, "manager")
```

**Full-text search.** [More](Queries#full-text-search)

```python
doc = to_tsvector(Posts.title, config="english")
await db.select().from_(Posts).where(matches(doc, websearch_to_tsquery("cats -dogs")))
```

**Raw SQL.** Values are always parameters. [More](Queries#raw-sql)

```python
await db.execute(sql("SELECT id FROM users WHERE id = {}", user_id))
```

**Explain, prepared queries, SQL text.** [More](Queries#explain-a-query)

```python
by_role = db.select().from_(Users).where(eq(Users.role, placeholder("role"))).prepare()
await by_role.execute(role=Role.ADMIN)
```

## Writes

**Insert, with returning.** [More](Queries#insert)

```python
[ann] = await db.insert(Users).values(email="ann@example.com").returning()
```

**Upserts.** `on_conflict_do_nothing` and `on_conflict_do_update` with `excluded()`.
[More](Queries#upserts)

```python
await db.insert(Users).values(email="a@x.io", name="A").on_conflict_do_update(
    target=Users.email, set_=
)
```

**Update and delete.** A `where` is required; `.all_rows()` to touch every row. Also
`UPDATE ... FROM` and `DELETE ... USING`. [More](Queries#update-and-delete)

```python
await db.update(Users).set(name="Ann").where(eq(Users.id, 1))
```

**MERGE.** `when_matched_then_update`, `when_not_matched_then_insert`...

```python
await db.merge(Users).using(Imports).on(eq(Users.email, Imports.email)).when_matched_then_update(
).when_not_matched_then_insert({"email": Imports.email, "name": Imports.name})
```

**Bulk insert.** Many rows in batches, one transaction. [More](Bulk-COPY-and-LISTEN#insert_many)

```python
await db.insert_many(Users, rows, batch_size=1000)
```

**Streaming.** Large results from a server-side cursor. [More](Bulk-COPY-and-LISTEN#stream)

```python
async for user in db.select().from_(Users).stream(batch_size=1000): ...
```

**COPY.** The fastest bulk load, and exports to CSV, text or binary.
[More](Bulk-COPY-and-LISTEN#copy_into)

```python
await db.copy_into(Users, rows)
await db.copy_to(db.select().from_(Users), "users.csv", header=True)
```

**LISTEN / NOTIFY.** Notifications with reconnects, JSON payloads and a queue limit.
[More](Bulk-COPY-and-LISTEN#listen-and-notify)

```python
async with db.listen("orders", decode=json.loads) as events:
    async for event in events: ...
await db.notify("orders", {"id": 7})
```

## Relational queries

**find_many / find_first with nested relations.** Filters, order, limit and columns at
every level, in one SQL statement. [More](Relational-queries)

```python
users = await db.query(Users).find_many(
    with_={"posts": {"where": gt(Posts.views, 10), "order_by": desc(Posts.views), "limit": 5}}
)
```

## Transactions and errors

**Transactions and savepoints.** [More](Transactions-and-errors#dbtransaction)

```python
async with db.transaction() as tx:
    async with tx.transaction() as sp:  # SAVEPOINT
        ...
```

**Isolation levels, read-only, after-commit hooks.** [More](Transactions-and-errors#isolation-levels-and-read-only)

```python
async with db.transaction("serializable", readonly=True) as tx: ...
```

**Retry on serialization failure.** [More](Transactions-and-errors#retrying-serialization-failures)

```python
await db.retry(transfer, attempts=5)
```

**Row locks.** `for_update`, `skip_locked`, `nowait`. [More](Transactions-and-errors#row-locks)

```python
jobs = await tx.select().from_(Jobs).limit(10).for_update(skip_locked=True)
```

**Timeouts.** Per database or per query. [More](Transactions-and-errors#timeouts)

```python
await db.with_timeout(0.5).execute(sql("SELECT pg_sleep(2)"))  # raises QueryTimeout
```

**Typed errors.** `UniqueViolation`, `ForeignKeyViolation`, `CheckViolation`,
`QueryTimeout`... [More](Transactions-and-errors#errors)

```python
try:
    await db.insert(Users).values(email="ann@example.com")
except UniqueViolation:
    ...
```

## Migrations

**generate and migrate.** SQL migrations from your schema, applied once even with many
servers starting at the same time. [More](Migrations-and-database-objects#the-loop)

```bash
mizzle generate --name init
mizzle migrate
```

**Renames and data-loss checks.** [More](Migrations-and-database-objects#renames)

```bash
mizzle generate --rename users.name=full_name
mizzle generate --allow-data-loss
```

**Enum values.** Added, renamed, removed or reordered, with the rows converted.
[More](Migrations-and-database-objects#enum-values)

```bash
mizzle generate --rename status.done=finished
```

**Custom migrations.** Your own SQL, in the same history. [More](Migrations-and-database-objects#custom-migrations)

```bash
mizzle generate --custom --name backfill
```

**push for development databases.** [More](Migrations-and-database-objects#push-for-development-databases)

```bash
mizzle push --dry-run
```

**pull from an existing database.** Writes the schema module and a baseline.
[More](Migrations-and-database-objects#mizzle-pull)

```bash
mizzle pull
```

**check, status, doctor, drop, reset, squash, seed.** [More](CLI)

```bash
mizzle check    # in CI: folder and journal agree
mizzle doctor   # drift between the database and the migrations
```

## Integrations

**Pydantic models from tables.** Insert, update and select models. [More](Pydantic-Supabase-Studio#pydantic-models)

```python
UserIn, UserOut = insert_model(Users), select_model(Users)
await db.insert(Users).values(UserIn.model_validate_json(body))
```

**Supabase.** `auth.uid()`, roles and ready-made policies. [More](Pydantic-Supabase-Studio#supabase)

```python
*crud_policy("notes_owner", to=[AUTHENTICATED], read=eq(cls.owner_id, auth_uid()),
             modify=eq(cls.owner_id, auth_uid()))
```

**pgvector.** `vector`, `halfvec`, `sparsevec`, distances and hnsw / ivfflat indexes.
[More](pgvector)

```python
await db.select().from_(Items).order_by(cosine_distance(Items.embedding, query)).limit(5)
```

**mizzle studio.** A data browser in the browser, with a read-only mode. [More](Pydantic-Supabase-Studio#mizzle-studio)

```bash
mizzle studio --read-only
```

**typegen.** TypedDicts for rows, inserts and updates. [More](Pydantic-Supabase-Studio#typegen)

```bash
mizzle typegen --out app/types.py
```

## Production

**Read replicas, pooling, PgBouncer, timeouts.** [More](Production)

```python
db = await Database.connect(url, replicas=[replica_url], pool_size=20, query_timeout=5)
await db.primary.select().from_(Users)  # read your own write
```

**Faster JSON reads.** With orjson installed, json and jsonb values are parsed 1.5 to 3
times faster, with the same values.

```bash
pip install "mizzle[speed]"
```

For what mizzle does not do, see [Known gaps](Known-gaps).
