# Name resolution

## Purpose
Resolve relation, type, function and column names against a snapshot the way Postgres resolves them.

## Requirements

### Requirement: Qualified names ignore search_path
Resolving a schema-qualified relation, type, function or column SHALL give the same answer for every `search_path`. This is proven for all snapshots. Evidence: the `*_qualified_sp_independent` theorems in `Resolution.lean` and `AttributeRef.lean`.

#### Scenario: Change search_path
- **WHEN** the same qualified name is resolved under two different search paths
- **THEN** both resolutions give the same result

### Requirement: Empty search_path resolves nothing unqualified
Resolving an unqualified relation, type or function with an empty `search_path` SHALL find nothing. This is proven for all snapshots. Evidence: the `*_empty_searchPath_none` theorems.

#### Scenario: No schemas to search
- **WHEN** an unqualified name is resolved with an empty search path
- **THEN** the result is none
