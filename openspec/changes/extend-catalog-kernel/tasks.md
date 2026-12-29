# Tasks

## 1. Model

- [ ] 1.1 Add the rows, object kinds and lookups to the state. Verify with new pins in `StateTest.lean`.
- [ ] 1.2 Add row-security flags beside the snapshot. Verify that `Snapshot.lean` and `Generated.lean` have no diff.

## 2. Identity

- [ ] 2.1 Add canonical keys for policies and triggers. Verify with pins in `CanonicalTest.lean`, including one with disjoint OIDs.
- [ ] 2.2 Break each new lookup once and confirm that a pin fails.

## 3. Release

- [ ] 3.1 Update `CHANGELOG.md` and release with the `leangres-release` skill. Verify that pgmigrate resolves the new version from the registry.
