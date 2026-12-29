# Drop dependencies

## Purpose
Work out what blocks a drop, and what a cascading drop takes with it.

## Requirements

### Requirement: Restrict counts normal dependents only
An object SHALL be droppable under `RESTRICT` when no `normal` dependency points at it. Automatic and internal dependencies SHALL NOT block. Evidence: `//lean:state_test`.

#### Scenario: An index that backs a primary key
- **WHEN** the only dependent is an automatic one
- **THEN** the drop is allowed

### Requirement: Cascade closure
The cascade closure SHALL contain the object itself and everything that depends on it through `normal` edges, at any depth. Evidence: `//lean:state_test`.

#### Scenario: A chain of views
- **WHEN** a view depends on a view that depends on a table, and the table is dropped
- **THEN** all three are in the closure

#### Scenario: A dependency cycle
- **WHEN** two objects depend on each other
- **THEN** the closure terminates and contains both

### Requirement: Truncation is visible
A caller SHALL be able to tell whether the closure reached a fixed point.

#### Scenario: Bound reached first
- **WHEN** the search stops before it reaches a fixed point
- **THEN** the completeness check reports false
