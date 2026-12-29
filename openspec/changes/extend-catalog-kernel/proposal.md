# Model enum values, policies, triggers and row-security flags

## Why

The catalog state covers constraints, indexes, dependencies and defaults. It has no
`pg_enum`, `pg_policy` or `pg_trigger`, and a relation does not record its row-security
flags. As a result:

- the four row-security `ALTER TABLE` actions have nowhere to write, so pgmigrate accepts them and records nothing;
- `ALTER TYPE … ADD VALUE` cannot be modeled;
- a data change that fires a trigger whose body runs DDL is a known hole in pgmigrate's "DML leaves the catalog alone" theorems;
- a backfill cannot be checked for triggers that rewrite its column, or policies that hide rows from it.

## What Changes

- Add rows and lookups for enum values, policies and triggers to the catalog state.
- Record whether row security is enabled and forced for each relation, in the state and not in `Snapshot`.
- Give policies and triggers canonical keys.

## Capabilities

### New Capabilities
None.

### Modified Capabilities
- `catalog-model`: Adds three tables and row-security flags
- `canonical-identity`: Adds keys for policies and triggers

## Impact

- `State.lean`, `Canonical.lean`, their tests, and new object kinds in `Oid.lean`.
- pgmigrate consumes this. Release pgcatalog first.
- `Snapshot`, `Generated.lean` and `Fold` do not change.
