# Canonical identity

## Purpose
Name catalog objects without OIDs, so that a predicted catalog can be compared with a real one.

## Requirements

### Requirement: Identity does not depend on OIDs
Two states that describe the same schema at different OIDs SHALL have the same canonical keys. Evidence: `//lean:canonical_test`, on concrete states.

#### Scenario: Disjoint OID ranges
- **WHEN** the same schema is built twice with no OID in common
- **THEN** the canonical key lists are equal

### Requirement: Failed lookups stay visible
An OID that does not resolve SHALL become a key of its own, and SHALL NOT be left out.

#### Scenario: Both sides dangle
- **WHEN** each of two states holds a reference to a missing object
- **THEN** the unresolved key appears in both lists and can be reported

### Requirement: Indexes use their own name
An index SHALL be keyed by its own name and not by its table's.

#### Scenario: Drop one of two indexes
- **WHEN** a table loses one of its two indexes
- **THEN** the key lists differ
