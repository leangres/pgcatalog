# Tasks

## 1. Lookup

- [ ] 1.1 Add pins for a partial index, an expression index, reordered columns and duplicate columns. Verify that they fail before the fix.
- [ ] 1.2 Change `hasUniqueIndexOn` and correct both comments. Verify with `//lean:state_test`.

## 2. Release

- [ ] 2.1 Update `CHANGELOG.md` and release with the `leangres-release` skill. Verify that pgmigrate's tests pass against the new version.
