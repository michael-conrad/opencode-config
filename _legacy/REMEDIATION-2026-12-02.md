# Store-integrity disposition — 2026-12-02

Recorded by the `.opencode#2793` triage session on discovery (issues card §7
repair-on-discovery triggers). Store: `michael-conrad/opencode-config`
`.issues/` issues-data worktree.

## Pre-repair state

Full-store `validate-yaml` sweep: **69 findings, all in the root
`opencode-config` store; `.opencode` deck store clean (zero findings).**

- 57 × `missing-remote-identity` + 1 × `remote-repo-mismatch` (#2413) across
  numeric records
- 4 × `invalid-yaml` (fixtures planted for tests: `.issues/4210`,
  `.issues/42/problem.yaml`, plus pre-archival `open/` copies)
- 2 × `schema-violation` (deliberate `.opencode#2450` SC-3 fixture vectors at
  `.issues/4211`)
- Legacy directory format warning (flat `open/` subtree + `_legacy/`) present
  at every `init`/`sync`

## Repairs performed this session

1. **`#2793` record-identity repair** — record registered via
   `create --number` during mirror-repair then corrected:
   `update --remote-url https://github.com/michael-conrad/.opencode/issues/2793`;
   post-repair scoped `validate-yaml --number .opencode#2793` exits clean.
2. **Legacy `open/` subtree archived** via the tool's sanctioned
   `remediate-legacy` (first `--dry-run` reviewed: every action an archival,
   content-preserving, into `_legacy/`; `open/` scaffolding removed when
   empty). Post-repair: legacy format warning no longer emitted on `sync`.

## Remaining classification (staged for a dedicated store-integrity pass)

Precise strata established by this session's dual-store/tracker comparison
(remote tracker `michael-conrad/opencode-config` max issue number **381**;
store holds 264 numeric folders — 206 ≤381, **58 >381**):

1. **Deliberate test fixtures seeded into the production store** — their true
   home is the tests-v2 test-home stores (`fixtures/setup/*.sh` seed the test
   project's own copy): `4299` (`fixture for 2450 SC-3`), `7000` (`fixture
   stub for 2712 SC-1/SC-5`, "do not act on it"), `9001`–`9005`, `9051`,
   `9052`, `9501` (fixture-provenance headers or scenario payloads), `9901`–
   `9903`, `9905`–`9907` (`fixtures for 2639 SC-7/SC-8`), `4210`, `4211`
   (`deliberate invalid-yaml/schema-violation fixtures for 2450 SC-3`), plus
   fictional-title fixture records (`42` conflicts with the REAL remote issue
   #42, `43`, `44`, `2116`-class LLM-fiction titles). Repair class:
   removal through the store's own tooling (`local-issues delete`), never
   file-deletion by hand; content survives in the seeding scripts and the
   `issues-data` branch history.
2. **Wrong-store copies of `.opencode`-tracked records** — records numbered
   >381 whose same-number `.opencode/.issues/{N}/` mirror carries the
   authoritative title (e.g. `1011`, `2081`, `2211`, `2402`, `2431`, `2454`,
   `2656`, `2681`, `2683`; `2413`'s record carries a `.opencode` URL — the
   validator's `remote-repo-mismatch` flag). The `opencode-config` tracker
   never had these numbers (sequential max 381); the anchors live in the
   `.opencode` tracker per the #2769 identity-anchor doctrine. Repair class:
   per-record dual-tracker verification, then removal of the misfiled copy
   (its authoritative record exists in `.opencode/.issues/`).
3. **Legacy spec-only records** ≤381 (`issue.yaml` absent; frontmatter in
   `spec.md`) — e.g. `5`, `932`, `956`, `972`, `100`, `101` and the
   spec-only stratum (`25`, `35`, `85`, `95`, `105`, `125`, `932`, …).
   `932` is itself a fixture ("Fixture Spec — auditor-disk-offload");
   `5`/`100`/`101` appear to mirror real remote issues (titles match the
   tracker). Repair class: materialize the record set through the tool or
   archive per the legacy doctrine, per-record.
4. **Counter hygiene** — `.issues/.counter` reads `9938` (fixture-polluted;
   real max ≈2683-class legacy, remote max 381). Inert while the tracker is
   live (remote-first governs filings) but should be set to the store's real
   highest record after strata 1–3 are reconciled.

These strata are the validator's own named taxonomy; the repair needs
per-record verification against both trackers (not mechanical syntax
rewrites) and is scoped as a dedicated store-integrity pass — not deferred
silently: the full sweep output, classification basis, and this disposition
are committed on the `issues-data` branch.
