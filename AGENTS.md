# Working on pgcatalog

A model of Postgres 17.6's system catalog: identifiers, tables, name lookup, dependencies and bootstrap data.

[README.md](README.md) explains the module. [openspec/README.md](openspec/README.md) lists what it does today and what is planned.

## Skill routing

| Task | Skill |
| --- | --- |
| Add a table, lookup or canonical key, or change the Postgres release | [pgcatalog-extend-kernel](.agents/skills/pgcatalog-extend-kernel/SKILL.md) |
| Edit or review any `.lean` file | [leangres-proof](.agents/skills/leangres-proof/SKILL.md) |
| Bump, tag, publish, or move a pin | [leangres-release](.agents/skills/leangres-release/SKILL.md) |
| Think through an idea, or write a change | [openspec-explore](.agents/skills/openspec-explore/SKILL.md), [openspec-propose](.agents/skills/openspec-propose/SKILL.md) |
| Implement a change | [openspec-apply-change](.agents/skills/openspec-apply-change/SKILL.md) |
| Revise, sync or archive a change | [openspec-update-change](.agents/skills/openspec-update-change/SKILL.md), [openspec-sync-specs](.agents/skills/openspec-sync-specs/SKILL.md), [openspec-archive-change](.agents/skills/openspec-archive-change/SKILL.md) |

Small fixes need no OpenSpec change. Write one when behavior, a public type or another module changes.

## Decisions

- Import no other leangres module. The others depend on this one.
- Add to `CatalogState` and leave `Snapshot` as it is.
- Never edit `lean/Pg/Catalog/Generated.lean` by hand.
- Compare catalogs by canonical key, never by OID.
- CI runs one of the four test targets on the fast path and the round trip in its own job. Run `state_test` and `canonical_test` yourself.
- State what supports a claim: proven for all inputs, checked on concrete data, pinned output, compared with Postgres, assumed, or planned.
- Lean core only. No mathlib, batteries or cslib.
- Published registry versions are immutable. Ask before pushing a tag or a registry entry.
- This repository is public. Do not name private consumers or describe unfixed problems in live systems.
- Use American English. Update the skill or spec when a workflow changes, instead of adding notes here.

## Commands

```sh
bazel test //lean:state_test //lean:canonical_test //lean:snapshot_emit_test
bazel test //lean:gate_catalog_dat_round_trip   # slow
bazel build //lean:pgcatalog_oleans
openspec validate --all --strict --no-interactive
```

CI decides. If the Bazel registry is not reachable, `leangres-proof` has a way to compile the Lean files without Bazel.
