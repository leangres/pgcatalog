# Bootstrap data

## Purpose
Read Postgres's own catalog bootstrap files, and carry Postgres 17.6's bootstrap catalog as Lean data.

## Requirements

### Requirement: Bootstrap files round-trip
Each of Postgres 17.6's 24 bootstrap `.dat` files SHALL parse, print and parse again to the same value. Evidence: `//lean:gate_catalog_dat_round_trip`, which runs in its own CI job.

#### Scenario: A value with escapes
- **WHEN** a file contains quoted strings with escaped quotes and backslashes
- **THEN** printing and reparsing gives the same rows

### Requirement: Source is pinned, not vendored
The files SHALL be read from the pinned Postgres source tree through a development-only dependency.

#### Scenario: A consumer depends on the model
- **WHEN** a module depends on pgcatalog
- **THEN** it does not fetch Postgres source

### Requirement: Snapshot to Lean source
A snapshot SHALL be printable as Lean source. Evidence: `//lean:snapshot_emit_test`.

#### Scenario: Emit a snapshot
- **WHEN** a snapshot is printed
- **THEN** the output contains the expected rows and declarations
