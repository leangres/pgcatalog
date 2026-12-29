# Catalog model

## Purpose
Represent Postgres 17.6's system catalog as typed Lean data that migrations can be checked against.

## Requirements

### Requirement: Kind-indexed identifiers
Object identifiers SHALL carry the kind of object they name in their type. Evidence: `lean/Pg/Catalog/Oid.lean`.

#### Scenario: Mix up two kinds
- **WHEN** a relation identifier is passed where a type identifier is expected
- **THEN** the build fails

### Requirement: Kernel tables
A snapshot SHALL hold namespaces, relations, types, functions, attributes and roles, and a catalog state SHALL add constraints, indexes, dependencies and column defaults beside an unchanged snapshot. Evidence: `Snapshot.lean`, `State.lean`, `//lean:state_test`.

#### Scenario: A constraint that is not validated
- **WHEN** a constraint is recorded as `NOT VALID`
- **THEN** the state distinguishes it from a validated constraint

### Requirement: Foreign key target lookup
The unique-index lookup SHALL succeed only for a valid unique or primary-key index whose column list equals the given list, in order. It does not read the index predicate, and Postgres itself accepts the columns in any order, so the lookup is not yet Postgres's rule. Evidence: `//lean:state_test`.

#### Scenario: An index that is still building
- **WHEN** the only matching index is marked invalid
- **THEN** the lookup reports no unique index

### Requirement: Expressions held as text
Check expressions, index predicates and column defaults SHALL be stored as rendered text. The module cannot hold expression trees, because the expression type is in pgast, which depends on this module.

#### Scenario: Ask which columns an expression uses
- **WHEN** a caller needs the columns referenced by a check expression
- **THEN** this module cannot answer, and the analysis belongs in pgmigrate
