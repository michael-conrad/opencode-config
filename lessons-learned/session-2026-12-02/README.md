# Session 2026-12-02 — correction catalog: root-store identity & fixture pollution

## Context

Discovered during the `.opencode#2791` triage workflow (work-entry conversion;
its validation dispatches are the work that found the findings). The
`local-issues validate-yaml` sweep over this store reported 69 findings
(61 `missing-remote-identity`, 5 `invalid-yaml`, 2 `schema-violation`,
1 `remote-repo-mismatch`); 4 findings sat in `_legacy/` archives, 65 in live
records.

## Pre-repair state

- Full sweep: 69 findings (output preserved at repair time; counts per class
  above).
- Root store HEAD before repairs: `4f6da523b851ad147ea55d2c73f7c217a9a2690a`.

## Repair performed

1. **Cross-store misfile & fixture records — removed via the store's tool**
   (64 records deleted; content preserved in git history at the pre-repair
   commit):
   - Self-declared test fixtures squatting on tracker numbers (9901-9907,
     7000, 9051, 9052, 4299, 2444, and the two live defect fixtures 4210,
     4211 whose `_legacy` archives remain).
   - Synthetic scenario specs (dark-mode/CSV/password-policy-style titles)
     squatting on both `opencode-config` numbers that exist remotely with
     different subjects (5, 42, 43, 44, 100, 101) and on `.opencode` numbers
     (mid-range 1011-2683 blocks).
   - Cross-repo misfiled mirrors whose authoritative copies live in the
     `.opencode` store (2241, 2267, 2313, 2413, and the remaining mid-range
     collision set).
2. **Data-preserving handoffs into `.opencode/.issues/` before deletion:**
   extra artifacts for 1244, 1364, 1414, 1735, 2081, 2242, 2301, 972 copied
   into their `.opencode` mirrors; missing mirrors registered at
   tracker-assigned numbers with remote bodies mirrored (1188, 932, 956);
   `.opencode#1188` also received its summary spec. Self-declared fixture
   specs (932, 956) were not handed off.
3. **Mechanical `_legacy` repairs (one sub-agent per file, content preserved
   byte-exactly except the defect):** quoted the colon-bearing scalar
   (`_legacy/42/problem.yaml`); removed a mid-file `---` separator
   (`_legacy/43/audit/validation.yaml`); quoted an unclosed-bracket scalar
   (`_legacy/4210-sc3-unrelated-a/issue.yaml`); added a mapping key over the
   bare list (`_legacy/4211-sc3-unrelated-b/issue.yaml`).

## Post-repair state

- `validate-yaml` full sweep: **0 findings** (both stores).
- Root `.issues/` worktree clean; `.opencode/.issues/` worktree clean; both
  synced to `origin/issues-data`.

## Systemic lesson

Behavioral-scenario fixture data leaks into the live issue store when test
flows write through the shared `issues-data` branch: fixtures carry synthetic
tutorial titles, no provenance markers, or raw GitHub-API-shaped records
(9001's labels-as-JSON-string), and they pollute the tracker number space for
both host repos. Tests must keep fixture records out of the shared store; if
a scenario needs store-shaped data, it belongs in the scenario's own
harness container (the behavioral harness is self-contained per its §12
contract), never in `michael-conrad/opencode-config`'s live
`issues-data` branch. A 2026-12-02-dated record (9501) shows the leak is
still active in some flow; until the source flow is found and fixed, periodic
`validate-yaml` sweeps remain the detection instrument.

consumed: 2026-12-02 (repaired in place this session — 64 removals, 3 mirror
registrations, 9 artifact handoffs, 4 mechanical `_legacy` repairs)

🤖 Co-authored with AI: OpenCode (huggingface/zai-org/GLM-5.3-Flash)
