# Run every catalog test in CI

## Why

CI's build job runs only `//lean:snapshot_emit_test`. `//lean:state_test` and
`//lean:canonical_test` were added in 17.6.2 and 17.6.3 and are in no CI job. They hold
the evidence for constraints, `RESTRICT`, the cascade closure and canonical identity, which
pgmigrate depends on. A regression there would merge with every check green.

## What Changes

- Run `state_test` and `canonical_test` in the fast job.
- Fail CI when a test target under `//lean` is in no job, so that the next one cannot be missed.

## Capabilities

### New Capabilities
- `continuous-integration`: Which tests CI must run

### Modified Capabilities
None.

## Impact

- `.github/workflows/ci.yml` only. The slow `.dat` gate stays in its own job.
