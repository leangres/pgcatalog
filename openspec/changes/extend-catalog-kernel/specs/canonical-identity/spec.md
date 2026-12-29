## ADDED Requirements

### Requirement: Policy and trigger keys
Policies and triggers SHALL be keyed by their relation's key and their own name.

#### Scenario: Same name on two tables
- **WHEN** two tables each have a policy with the same name
- **THEN** the keys differ
