## ADDED Requirements

### Requirement: Enum values
The catalog state SHALL hold each enum type's values in order.

#### Scenario: Two values with the same label
- **WHEN** a type already has a label
- **THEN** the lookup finds it, so a caller can refuse a duplicate

### Requirement: Policies and triggers
The catalog state SHALL hold the policies and triggers of each relation.

#### Scenario: Find update triggers
- **WHEN** a caller asks which triggers fire on update of a table
- **THEN** it gets exactly those triggers

### Requirement: Row security flags
The catalog state SHALL record whether row security is enabled and forced for each relation.

#### Scenario: Enable row security
- **WHEN** row security is enabled on one relation
- **THEN** that relation reports it and the others do not
