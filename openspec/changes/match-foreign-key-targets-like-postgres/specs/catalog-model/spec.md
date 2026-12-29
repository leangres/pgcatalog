## MODIFIED Requirements

### Requirement: Foreign key target lookup
The unique-index lookup SHALL succeed only for a valid, unique, non-partial index without expression elements whose columns are the given columns in any order.

#### Scenario: An index that is still building
- **WHEN** the only matching index is marked invalid
- **THEN** the lookup reports no unique index

#### Scenario: A partial unique index
- **WHEN** the only matching index has a predicate
- **THEN** the lookup reports no unique index

#### Scenario: Columns in another order
- **WHEN** the index is on (a, b) and the lookup asks for (b, a)
- **THEN** the lookup succeeds
