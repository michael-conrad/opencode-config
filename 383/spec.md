# [SPEC] Root AGENTS.md — declare this repository the main repo housing the `.opencode` submodule for `.opencode` development work

## Intent and Executive Summary

| Field | Content |
|-------|---------|
| **Problem Statement** | The root `AGENTS.md` of `michael-conrad/opencode-config` states only that "This repository holds the agent configuration submodule" and that "Deck changes go through the deck's own governance card and its repository's PR process". It never states the operating facts a session needs in this repository: that `.opencode/` is the deck repository's own working copy (origin `git@github.com:michael-conrad/.opencode.git`, a direct SSH remote), that the checkout is writable, that `.opencode` development work is authored and landed from this tree, and where deck work is tracked. The deck's own floor rule (`.opencode/floor.md` — "In a consuming-repo session, the `.opencode/` checkout is read-only: the agent never writes into it — no commits, no untracked artifacts, no branches") consequently reads as forbidding exactly the work this repository exists to host, although deck branches and pull requests have in fact been authored and merged from here (deck merges `f9f5c5466` (PR #2842) and `70a6df130` (PR #2846); local deck branches `2408-spec`, `2835-spec-self-containment-delta`). |
| **Root Cause / Motivation** | The root file is a pointer-only artifact whose "Agent Deck" section names the upstream repository but states no operating facts about the relationship between the two repositories, and the deck's floor states exactly one rule governing writes into a `.opencode/` checkout — the consuming-repo read-only rule, whose term does not distinguish this repository from a genuine consumer of the deck. A session here therefore has no stated basis for branching, committing, or pushing inside `.opencode/`, and no stated destination for that work once produced. The missing facts, not a missing permission, are the defect: the repository's role, the checkout's write access, the landing surface, and the issue-store split are all unstated. |
| **Approach Chosen** | Add one section to the root `AGENTS.md`, placed beside "Agent Deck", stating the per-root operating facts as facts: this repository is the main repository housing the `.opencode` submodule for `.opencode` development work; `.opencode/` is the deck repository's own working copy; the checkout is writable when the submodule origin is a direct SSH/git remote of the deck repository (determinable by `git -C .opencode remote get-url origin`), and under that condition `.opencode` development work — branching, committing, pushing — may be performed in this tree; that work lands as a pull request against `michael-conrad/.opencode`, merged by a human, never as a pull request against this repository; that the submodule pointer to a merged deck tip rides with a real change here; and that deck work is tracked in the deck's store `.opencode/.issues/` while this repository's own work is tracked in `.issues/`. The section states no deck rule and overrides none. |
| **Alternatives Considered & Why Discarded** | (a) Amend the deck's `floor.md` so the deck-consumption boundary carries an exception for the deck's home repository — discarded as this spec's deliverable: `.opencode/floor.md` is deck content in another repository, authored under the deck's own governance card and landed as a pull request against `michael-conrad/.opencode`; the spec card's single-repo scope rule splits the work, one spec per repository (named in §Not Included as the sibling spec). (b) Put the carve-out in the deck's own `.opencode/AGENTS.md` — discarded: that file states it "must stay a pointer and carry no rules", and it is deck content. (c) Rely on the existing "Agent Deck" paragraph, editing its wording — discarded: it names the upstream repository but states no operating facts; a reader still cannot tell whether in-tree deck work is permitted or where it lands, and the ambiguity is the defect. (d) Perform `.opencode` development work from a separate clone of the deck repository outside this tree — discarded: the developer's statement places the work in this repository, and the floor's target-entity scoping binds every operation to the session's project root. |
| **Key Design Decisions** | DEC-1: the carve-out is stated as a per-root operating fact with a checkable condition (the origin's transport) rather than as an unconditional permission; the tradeoff is that a session must determine the origin before the permission applies, and the condition is a proxy for write permission rather than a forge permission query. DEC-2: the permission and the landing surface are stated together, so "writable" can never be read as "landed in this repository"; the tradeoff is that one section carries two coupled facts that a reader must hold together. DEC-3: the section states the deck's rules nowhere — the deck remains the single owner of its own normative content, and the root file points at it; the tradeoff is that a reader consulting only this file sees a pointer, not the deck's rules. DEC-4: each stated fact is checkable against the repository's current state (the origin URL, the local deck branches, the deck merge commits, the two stores) rather than asserted; the tradeoff is that a later change to any of those states makes the file's facts stale, and no mechanism keeps them current. |
| **User Intent / Original Prompt** | Developer statements, 2026-12-17, verbatim: "this is the main repo for working on .opencode submodule" and "if the .opencode remote is ssh/git direct, then that implies we have proper r/w access to the repo does it not? factor this in to your analysis." and "this may need a fix in the root repo's AGENTS.md file" and "file root repo spec to fix agents.md with explicit carve-out about this being the main repo that houses the submodule .opencode for .opencode dev work". |

## Not Included

- **The deck's own floor carve-out.** The exception to the deck-consumption boundary in `.opencode/floor.md` is deck content in another repository; it is a separate spec, filed in that repository's issue store under the deck's governance card, and is a sibling of this one — not part of it.
- **`.opencode/AGENTS.md` and every deck card, skill, reference, guideline, and floor file.** No deck content changes under this spec.
- **Issue-routing guidance for deck bugs** — open `opencode-config#207` ("Add `.opencode/` issue routing guidance to /AGENTS.md"). Different requirement class (where to file a defect report, not where to perform development work), and it adds a different section to the same file; it is a seam, not a match.
- **This repository's workflows, hooks, store tooling, build/test commands, and submodule pointer discipline.** The pointer to a merged deck tip continues to ride with a real change here under the existing rule; this spec states that rule, it does not change it.

## Requirements

- **R-1 (home declaration):** Root `AGENTS.md` SHALL state that this repository is the main repository housing the `.opencode` submodule for `.opencode` development work, and that the `.opencode/` checkout is the deck repository's own working copy (upstream `michael-conrad/.opencode`), not a read-only vendored copy.
- **R-2 (write-access condition):** Root `AGENTS.md` SHALL state that the `.opencode/` checkout is writable when the submodule origin is a direct SSH/git remote of the deck repository, and SHALL name `git -C .opencode remote get-url origin` as the command that determines the condition.
- **R-3 (permitted operations):** Root `AGENTS.md` SHALL state that, under R-2's condition, `.opencode` development work — branching, committing, pushing — MAY be performed in this tree. The permission SHALL NOT be granted unconditionally: where the origin is not a direct SSH/git remote of the deck repository, the carve-out does not apply.
- **R-4 (landing target):** Root `AGENTS.md` SHALL state that `.opencode` development work lands as a pull request against `michael-conrad/.opencode`, merged by a human.
- **R-5 (not landing here):** Root `AGENTS.md` SHALL NOT state that deck content lands as a pull request against this repository.
- **R-6 (pointer ride):** Root `AGENTS.md` SHALL state that the submodule pointer to a merged deck tip rides with a real change in this repository, under the existing pointer discipline.
- **R-7 (issue-store routing):** Root `AGENTS.md` SHALL state that `.opencode` work is tracked in the deck's issue store at `.opencode/.issues/` (tracker `michael-conrad/.opencode`) and that this repository's own work is tracked in `.issues/` (tracker `michael-conrad/opencode-config`).
- **R-8 (deck rules untouched):** The change SHALL NOT restate, amend, or override any deck rule — the floor's deck-consumption boundary, the cards, or the deck's own governance. The new section MAY reference the deck's rules by pointer only.
- **R-9 (no off-tree direction):** The change SHALL NOT direct `.opencode` development work to a checkout outside this repository's tree.
- **R-10 (preservation):** The change SHALL leave the pre-existing lines of the root `AGENTS.md` sections "Agent Deck", "Trunk-Based Development", "Canonical Build and Test Commands", "Submodule Pointer Discipline", "`.issues/` Is a Worktree — NOT a Regular Directory", and the "Reference Files" table byte-identical, with the added content confined to the new section and at most one added cross-reference line in the "Agent Deck" section. The file's trailing attribution footer lies outside those sections and MAY be re-stamped.

## Success criteria

| ID | Criterion | Class | Instrument |
|----|-----------|-------|------------|
| SC-1 | The new `AGENTS.md` section states that this repository is the main repository housing the `.opencode` submodule for `.opencode` development work, and that `.opencode/` is the deck repository's own working copy. | structural | read `AGENTS.md` at the changed tip and confirm both statements |
| SC-2 | The section states the write-access condition (direct SSH/git origin of the deck repository) and names `git -C .opencode remote get-url origin` as the command that determines it. | structural | read `AGENTS.md` at the changed tip and confirm the condition and the command |
| SC-3 | The section states that under that condition branching, committing, and pushing inside `.opencode/` are permitted in this tree, and states that the permission does not apply where the origin is not a direct SSH/git remote of the deck repository. | structural | read `AGENTS.md` at the changed tip and confirm the operations and the conditional limit |
| SC-4 | The section states the landing target: a pull request against `michael-conrad/.opencode`, merged by a human. | structural | read `AGENTS.md` at the changed tip and confirm the target repository and the human merge |
| SC-5 | The section states no landing of deck content as a pull request against this repository. | structural | read `AGENTS.md` at the changed tip and confirm the absence of such a statement |
| SC-6 | The section states that the submodule pointer to a merged deck tip rides with a real change in this repository. | structural | read `AGENTS.md` at the changed tip and confirm the statement |
| SC-7 | The section states the issue-store routing split: deck work in `.opencode/.issues/` (tracker `michael-conrad/.opencode`), this repository's work in `.issues/` (tracker `michael-conrad/opencode-config`). | structural | read `AGENTS.md` at the changed tip and confirm both stores and both trackers |
| SC-8 | The new section neither restates nor contradicts the deck's deck-consumption boundary; the deck's rules are referenced by pointer only. | structural | read the new section against `.opencode/floor.md`'s deck-consumption paragraph and confirm no restatement and no contradiction |
| SC-9 | The changed `AGENTS.md` contains no instruction to perform `.opencode` development work outside this repository's tree. | structural | read the changed `AGENTS.md` and confirm the absence of such an instruction |
| SC-10 | The change branch's diff against its base commit shows the pre-existing lines of the six named sections byte-identical, with the added content confined to the new section and at most one added cross-reference line in the "Agent Deck" section. | structural | read `git diff <base-commit>..<tip-commit> -- AGENTS.md` against those six sections |

## Dependencies

| Reference | Relationship | Status |
|-----------|--------------|--------|
| `AGENTS.md` (root, this repository) | The edit target — the new section and, at most, one cross-reference line in "Agent Deck" | satisfied (read at the working tree, 2026-12-17) |
| `.opencode/floor.md` — deck-consumption boundary (lines 257–263) | The deck rule the new section must neither restate nor contradict (R-8) | satisfied (read 2026-12-17) |
| `.opencode/AGENTS.md` — "pointer only … must stay a pointer and carry no rules" | The character the root file's sibling rule states; the reason the deck's rules stay in the deck | satisfied (read 2026-12-17) |
| `opencode-config#207` (open) — issue-routing guidance for deck bugs | Same-file seam: a distinct section of the same root `AGENTS.md`, added by a separate spec; this spec's criteria are confined to its own section plus R-10's preservation criterion | open — not blocking; the two sections coexist |
| `opencode-config#228` (open) — lessons-learned tracking in `AGENTS.md` | Same-file seam: a distinct section of the same root `AGENTS.md`, added by a separate spec | open — not blocking |
| Sibling spec in the deck repository — the deck-consumption boundary's exception for the deck's home repository | The normative counterpart of this spec's local operating facts; tracked in the deck's store, authored under the deck's governance card | pending — not blocking; this spec's requirements stand on their own |

## Traceability

| Requirement | SCs |
|-------------|-----|
| R-1 | SC-1 |
| R-2 | SC-2 |
| R-3 | SC-3 |
| R-4 | SC-4 |
| R-5 | SC-5 |
| R-6 | SC-6 |
| R-7 | SC-7 |
| R-8 | SC-8 |
| R-9 | SC-9 |
| R-10 | SC-10 |

## Documentation Sources

| Source | Type | Location | Verification |
|--------|------|----------|--------------|
| `AGENTS.md` (root, this repository) | repository file | full file, sections "Agent Deck", "Trunk-Based Development", "Canonical Build and Test Commands", "Submodule Pointer Discipline", "`.issues/` Is a Worktree — NOT a Regular Directory", "Reference Files" | read, dated 2026-12-17 |
| `.opencode/floor.md` | deck file | deck-consumption boundary, lines 257–263 | read, dated 2026-12-17 |
| `.opencode/AGENTS.md` | deck file | "pointer only" rule, lines 1–9 | read, dated 2026-12-17 |
| `.gitmodules` | repository file | submodule path `.opencode`, url `git@github.com:michael-conrad/.opencode.git`, branch `main` | read, dated 2026-12-17 |
| `git -C .opencode remote -v` | live command output | `origin git@github.com:michael-conrad/.opencode.git (fetch)` and `(push)` — a direct SSH remote | executed, dated 2026-12-17 |
| `git -C .opencode push --dry-run origin main` | live command output | `Everything up-to-date`, exit 0 — the SSH path to the deck repository accepts writes | executed, dated 2026-12-17 |
| `git -C .opencode branch -vv` | live command output | local deck branches `2408-spec`, `2835-spec-self-containment-delta`, `feature/2314-plan-missing-gate`, `feature/2505-approved-for-pr-phases`, `backup/2657-monolithic` | executed, dated 2026-12-17 |
| `git -C .opencode log` | live command output | deck merges `f9f5c5466` ("Merge pull request #2842 from michael-conrad/2835-spec-operative-truth") and `70a6df130` ("Merge pull request #2846 from michael-conrad/2845-deferred-equals-discarded") — deck pull requests merged upstream from work authored in this checkout | executed, dated 2026-12-17 |
| `git log --oneline -- .opencode` (parent) | live command output | parent commits carrying the pointer with real parent changes: `b0bf104d`, `86bf9569`, `ecfc2190` | executed, dated 2026-12-17 |
| `.opencode/tools/local-issues init` / `sync` | live command output | both stores (`opencode-config`, `.opencode`) `pull_result: up_to_date` — the root tracker is reachable | executed, dated 2026-12-17 |
| `gh issue list -R michael-conrad/opencode-config` | live command output | remote tracker reachable; newest root issue `234` before this filing | executed, dated 2026-12-17 |
| Root issue store (`.issues/`) | store artifacts | search before filing over `*/spec.md` and `*/issue.yaml` titles: `opencode-config#207` (issue routing for deck bugs), `#228` (lessons-learned tracking), `#10` (closed — pointer discipline) — none covers the requirement class of this spec | searched, dated 2026-12-17 |

## Cost Frame

| SC | Acting on the verification costs | Skipping it costs |
|----|-------------------------------|--------------------|
| SC-1 | one section read | a root file that never names this repository's role, so the deck work arrangement stays ambiguous |
| SC-2 | one section read | a permission with no stated condition and no stated check, so a session cannot decide its own case |
| SC-3 | one section read | an unconditional permission (or an unconditional prohibition), so the carve-out misfires whenever the origin changes |
| SC-4 | one section read | deck work offered for landing against the wrong repository |
| SC-5 | one section read | deck content offered as a pull request against this repository's tracker |
| SC-6 | one section read | a pointer bump with no stated carrier, so the pointer discipline's ride-along rule goes unstated at the point of use |
| SC-7 | one section read | deck work tracked in this repository's store and deck work tracked in the deck's store without either file saying which is which |
| SC-8 | one read of the new section against one floor paragraph | the root file quietly restating or contradicting a deck rule it does not own |
| SC-9 | one read of the changed file | the arrangement silently reverts to an off-tree clone, outside the session's project root |
| SC-10 | the change branch's diff, read against the six named sections | the existing pointer, build, store, and reference guidance erodes under an edit that adds a section beside it |

## Edge Cases

- **Condition:** the submodule origin is not a direct SSH/git remote of the deck repository (an HTTP mirror, or a read-only remote). **Expected behavior:** the carve-out does not apply; the file states the condition so the session's conclusion is derivable from one command. **Resolution:** R-2 and R-3's conditional limit; SC-2, SC-3.
- **Condition:** a session reads the deck's floor rule (the `.opencode/` checkout is read-only in a consuming-repo session) and concludes that in-tree deck work is forbidden here. **Expected behavior:** the root file states this repository's role and the checkout's write access, and points at the deck for the deck's rules rather than restating them; the normative exception belongs to the deck's own spec. **Resolution:** R-1 and R-8; the sibling deck spec named in §Dependencies.
- **Condition:** deck work is authored in this tree, its pull request merges upstream, and the deck tip moves. **Expected behavior:** the pointer in this repository advances to the merged deck tip riding with a real change here, under the existing pointer discipline. **Resolution:** R-6.
- **Condition:** two other open specs (`opencode-config#207`, `#228`) add sections to the same root `AGENTS.md`. **Expected behavior:** the sections coexist; this spec's criteria are confined to its own section and to the preservation criterion. **Resolution:** R-10 and SC-10.

## Completion Gate

Every SC passes before the deliverable is complete — partial implementation is not permitted. If any SC fails, the whole change is incomplete and the deliverable does not proceed to the PR boundary.

🤖 Co-authored with AI: OpenCode (minimax-m3.1-flash)
