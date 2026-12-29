## ADDED Requirements

### Requirement: Every test runs
Every test target under `//lean` SHALL run in some CI job.

#### Scenario: A new test is added
- **WHEN** a pull request adds a test target and no job runs it
- **THEN** CI fails and names the target

### Requirement: Slow gate stays separate
The bootstrap round-trip gate SHALL run in its own job, apart from the fast tests.

#### Scenario: Edit the model
- **WHEN** a pull request changes the catalog model
- **THEN** the fast job reports without waiting for the round trip
