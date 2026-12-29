# pgcatalog OpenSpec

`specs/` says what this module does today, and each requirement names the target or
file that shows it. `changes/` holds proposed work. A change is a plan, not a
capability: nothing in it is true until its tasks are done and it is archived.

## Specs

| Spec | Covers |
| --- | --- |
| [catalog-model](specs/catalog-model/spec.md) | OIDs, kernel tables, lookups |
| [name-resolution](specs/name-resolution/spec.md) | The `search_path` theorems |
| [bootstrap-data](specs/bootstrap-data/spec.md) | `.dat` round trip and snapshot printing |
| [drop-dependencies](specs/drop-dependencies/spec.md) | `RESTRICT` and the cascade closure |
| [canonical-identity](specs/canonical-identity/spec.md) | Comparing catalogs without OIDs |

## Open changes

| Change | What it closes |
| --- | --- |
| [run-all-catalog-tests-in-ci](changes/run-all-catalog-tests-in-ci/proposal.md) | Two of the four test targets run in no CI job |
| [match-foreign-key-targets-like-postgres](changes/match-foreign-key-targets-like-postgres/proposal.md) | The unique-index lookup accepts partial indexes and refuses reordered columns |
| [extend-catalog-kernel](changes/extend-catalog-kernel/proposal.md) | Enums, policies, triggers and row-security flags are not modeled |

## Commands

```sh
npm install -g @fission-ai/openspec@2.4.2
openspec list
openspec status --change NAME
openspec validate --all --strict --no-interactive
```

CI runs the last command on every pull request. The `openspec-*` skills in
`.agents/skills` are OpenSpec 2.4.2's own output. Refresh them with `openspec update`
instead of editing them.
