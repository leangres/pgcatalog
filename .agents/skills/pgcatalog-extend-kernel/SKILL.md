---
name: pgcatalog-extend-kernel
description: Add a system table, column, lookup or canonical key to the pgcatalog model, or regenerate its bootstrap data for a Postgres release.
---

# Extend the catalog model

## Add a table or lookup

1. Add the row type to `lean/Pg/Catalog/Tables.lean`, using Postgres's own column names. If it names a new kind of object, add the kind to `Oid.lean`.
2. Add the list to `CatalogState` in `State.lean`, with an empty default. Do not add fields to `Snapshot`: `Generated.lean` has thousands of its literals, and pgmigrate's `Fold` has a frozen equivalence claim over it.
3. Store expressions as rendered text. Typed expressions live in pgast, which depends on this module.
4. Read the rule you are modeling in the Postgres 17 source, and name the file and function in the docstring.
5. Add a canonical key in `Canonical.lean`. Never leave out a reference that does not resolve; give it a key of its own.
6. Pin the lookup in `StateTest.lean` and the key in `CanonicalTest.lean`. Include a case where the answer is no.

## Check

```sh
bazel test //lean:state_test //lean:canonical_test //lean:snapshot_emit_test
```

CI runs only the last of these today, so run the other two yourself and say so in the pull request. `bazel test //lean/...` also runs the bootstrap round trip, which is slow.

## Another Postgres release

`Generated.lean` is rendered from one release's `.dat` files. A minor release changes the version prefix. A major release starts a new line for every module, so plan it with the maintainer first.
