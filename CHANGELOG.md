# Changelog

Every release of grav-orbit, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.6.0 (2026-12-29)

### Requirements

- Needs grav 1.25.0 or later.

### Changed

- `toJson()` writes values straight into its text with the standard library's `Json.write`, nested maps and
  lists included (they went through a JSON tree): about 20% fewer instructions for a flat model, 30% with a map or a
  list in it. The JSON is byte for byte the same. `@Cast("json")` fields and `Debugbar.toJson()` are written the same way.

## 0.5.0 (2026-12-29)

### Added

- **Lists one by one.** Beside the forms that take an `Array`, which are unchanged:
  `select("id", "name")`, `whereIn("role", "admin", "editor")` (and `whereNotIn`,
  `orWhereIn`, `orWhereNotIn`), `whereKey(1, 2)`, `findMany(1, 2)`, `destroy(1, 2)`,
  `with("posts", "roles")`, `groupBy("a", "b")`, `hasMorph("commentable", "Post")`,
  `scope("between", 18, 65)`; the arguments of `whereRaw`, `orWhereRaw`, `selectRaw`,
  `havingRaw` and of `DB.select`, `selectOne`, `scalar`, `insert`, `update`, `delete` and
  `statement`; `insertMany`, `insertOrIgnore`, `saveAll` and `saveMany`; `sync(1, 2)`,
  `syncWithoutDetaching`, `toggle`, `detach(1, 2)` and `withPivot("level", "note")`;
  `only`, `except`, `makeHidden`, `makeVisible` and `append`; the schema's `index`,
  `unique`, `primary`, `fullText`, `dropColumns`, `dropUnique`, `enumeration` and
  `hasColumns`; `Orbit.register` and `Fake.pick`. Lists of values and ids take at least
  two items this way, so that an `Array<long>` passed to them stays a compile error.

### Changed

- `toJson()` writes the fields in the order the class declares them, then appended
  properties, extra columns and relations. The order was a hash table's; the names and
  values are the same. Code that compares the text, or hashes it (an ETag), sees it change
  once.
- A list loaded by `with()` is kept once, not also as a copy for `toMap()`: what you add to
  the list `get()` gives is now in `toMap()` and `toJson()`, and `push()` saves it.
- An index with no columns is a `ValueError` (it was SQL the database refused).

### Fixed

- `with("posts.comments", "posts.tags")` read the posts a second time for the tags and lost
  their comments; `with("posts", f).with("posts.comments")` lost `f`, and loaded every
  post. Paths through the same relation now load it once and keep what is below it.

### Performance

- Against 0.4.0 on SQLite in memory (`bench/phases.grav`), in CPU instructions: `toJson`
  55% fewer, a page of an API (filter, count, eager load, JSON) 28%, `find` 23%, `create`
  21%, building a query 20%, `whereHas` 11%, eager loading 8 to 11%. Loading plain rows and
  updates gain 2%: their time is in SQLite and in reading and writing dates.
- 20,000 rows with two related rows each, eagerly loaded: 9% less memory at the peak.

### Requirements

- Needs grav 1.24.0 or later, for variadic methods.

## 0.4.0 (2026-12-18)

- **Migrations on PostgreSQL:** several servers migrating an empty database at once no
  longer fail with "duplicate key value violates unique constraint": the migrations table
  is made under the migration lock.
- Uses grav-db 0.4.1, with its fixes to transactions, insert ids and reconnecting. A
  connection that ran migrations, or `Schema.withoutForeignKeyConstraints`, still
  reconnects after the server drops it.

### Requirements

- Needs grav 1.17.0 or later.

## 0.3.5 (2026-12-15)

- Route model binding with no code on the model, as in Laravel: `Model` has
  `routeKeyName()` (the id), `routeKey()`, `resolveRouteBinding(value, field)`,
  `resolveSoftDeletableRouteBinding`, `resolveChildRouteBinding(child, value,
  field)` (through the relation named after the parameter in the plural:
  `{line_item}` uses `lineItems()`) and `resolveSoftDeletableChildRouteBinding`,
  all overridable. apogee-routing calls them. A route value that cannot be the
  field's type finds nothing (a 404), not an error.
- `Naming.camel("line_item")` is `"lineItem"`.

## 0.3.4 (2026-12-11)

- `Orbit.rememberTotals(seconds)`: `paginate()` remembers the `COUNT(*)` behind
  its total for that long, by the query's SQL and values, and Orbit's own writes
  to the table drop it at once. In a CRM's contacts list on MySQL (2,000 rows,
  25 a page) this cut the database's CPU per request from about 1.9 ms to
  0.56 ms, and raised throughput from about 1,900 to 2,900 requests a second.

- A NULL in a column under a plain `string`, number or `bool` field loads as
  `""`, `0` or `false`. Before, it threw "cannot hold null" and failed the whole
  query: one row with a NULL in a nullable `TEXT` column (`notes`,
  `description`) broke every list that loaded it. `T?` fields still load null,
  and an unchanged model's save leaves the NULL in its column.

## 0.3.3 (2026-12-10)

- `Model.loadCounts(list, relation, f)` counts a relation for objects read
  already, as `withCount` does for a query: for a hasMany, one `GROUP BY` query
  for all of them. `withCount`'s subquery per row made MariaDB read 23,000
  folders once for each folder under the same parent (over two minutes a page).
- `hasMany.replaceWith(rows)` replaces the related rows in a transaction,
  deleting the old ones by their keys: `WHERE foreign_key = ?` locks the index
  gap on MySQL even when nothing matches, so two owners made at once deadlocked.
- `Model.withCount(relation, f)`, with a constraint (it was only on `Query`).
- `DB.connectLazily(open, name)` opens the connection at its first use
  (`DB.isOpen(name)` says whether it has), so a program that reads no rows
  never connects.
- A deadlock inside nested transactions reaches the caller as the deadlock
  (code 1213), so `DB.transaction(body, attempts)` retries it: with grav-db
  0.2.2, which no longer hides it behind "SAVEPOINT grav_sp1 does not exist".

## 0.3.2 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).

## 0.3.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of grav-db.

## 0.3.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- `DB.afterCommit(fn)`: work run once the transaction commits, dropped when it
  (or its savepoint) rolls back, run at once outside a transaction.
- Tidied with `grav lint --fix`; three deliberately empty catches say why.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

### Queries

- `iterate(size)` on a query or a model class: its rows as a `for` loop, read
  `size` at a time in id order; a loop that stops early reads no further pages.

## 0.1.1 (2026-11-19)

### Performance

- Loading rows is about 25% cheaper: a field's kind is worked out once instead
  of compared as text on every row, and the dirty-check snapshot no longer reads
  strings and whole numbers back through reflection.
- Model hooks (`saving`, `retrieved`, ...) are dispatched by the `ModelHook`
  enum instead of by name; `TableMap.fire(string, ...)` still works.
- Building a query is about 75% cheaper: behaviors that add no conditions
  (`Behavior.scopes()` false: Timestamps, SoftDeletes, Uuids) no longer cost a
  scratch builder per query, the alias map is made only when needed, and a
  builder looks its quoting connection up once.
- Uses grav-db v0.1.1 (its faster `quote()`).

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

An ORM for [Grav](https://github.com/venomous-maker/grav), in the manner of Laravel's Eloquent: models that save and find themselves, a query builder, relations (polymorphic ones too) with eager loading, soft deletes, timestamps, change tracking, model traits by decorator, a schema builder, migrations, factories and seeders, read replicas, and a query log, debugbar, N+1 detection and query cache for seeing what it sends. It sits on [grav-db](https://github.com/venomous-maker/grav-db), so the same code runs on **SQLite**, **MySQL/MariaDB** and **PostgreSQL**. Values always go to the database as `?` arguments, and the names in a query are checked against the model's fields, so a typo is an error before any SQL runs.
