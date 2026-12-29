# Design

## Context

pgmigrate's `Fold` produces a `Snapshot` and claims byte-equivalence with a retired C tool.
`Generated.lean` holds thousands of `Snapshot` literals.

## Decisions

**Add to `CatalogState`, not to `Snapshot`.** This is how constraints and indexes were added in
17.6.2. Adding a field to `Snapshot` would touch the generated literals and reopen the
equivalence claim.

**Keep expressions as text.** Policy conditions and trigger predicates follow `conbin`. Typed
expressions would create a dependency cycle with pgast.

**Enum order is a list.** Postgres stores a float sort key so that it can insert between values.
The model needs only the order.

## Risks

- A trigger's function body is still not modeled. This change makes a trigger visible; it does not say what the trigger does.
