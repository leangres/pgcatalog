# Tasks

## 1. CI

- [ ] 1.1 Run `//lean:snapshot_emit_test`, `//lean:state_test` and `//lean:canonical_test` in the build job. Verify in the pull request's run log that all three report.
- [ ] 1.2 Add a check that compares `bazel query 'tests(//lean/...)'` with the targets the jobs run. Verify by adding a throwaway test and watching CI fail.
- [ ] 1.3 Break one pin in `StateTest.lean` on a scratch commit and confirm that CI goes red, then drop the commit.
