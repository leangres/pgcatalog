# Match foreign key targets the way Postgres does

## Why

`CatalogState.hasUniqueIndexOn` decides whether a foreign key may reference a set of columns.
It differs from Postgres 17 in both directions. Postgres's rule is `transformFkeyCheckAttrs` in
`src/backend/commands/tablecmds.c`:

- Postgres skips partial indexes and indexes with expressions. The lookup never reads `indpred`, so it accepts a foreign key that points at a partial unique index.
- Postgres says the columns "may match the index columns in any order". The lookup compares the lists in order, so it refuses `REFERENCES t (b, a)` when the index is on `(a, b)`. `StateTest.lean` states the opposite of Postgres's rule in a comment.

## What Changes

- Skip partial indexes and indexes that have an expression element.
- Compare the columns without regard to order, and refuse a list with duplicates.
- Correct the docstring and the comment in `StateTest.lean`.

## Capabilities

### New Capabilities
None.

### Modified Capabilities
- `catalog-model`: Foreign key target lookup follows Postgres's rule

## Impact

- `State.lean` and `StateTest.lean`.
- pgmigrate's foreign key check changes its answer. Release pgcatalog first.
