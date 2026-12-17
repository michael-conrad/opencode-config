# Plan — Root `AGENTS.md`: declare this repository the main repo housing the `.opencode` submodule for `.opencode` development work

## Goal

This plan delivers the root-repository change specified by `opencode-config#383`: one new section in the root `AGENTS.md` that states this repository's role for the `.opencode` submodule (the deck repository's working copy), the condition under which that checkout may be treated as writable, the scope in which the deck's own rules and terminology apply, the landing target for deck work, the issue-store routing, and the constraints that keep the section free of deck-rule text, off-tree directions, and off-file edits — together with the preamble reconciliation the added facts require. It answers issue `opencode-config#383` and touches exactly one tracked file in this repository, the root `AGENTS.md`.

## Execution surface

- **Repository:** `michael-conrad/opencode-config` (this repository — the root of the session's project), trunk `main`.
- **Branch:** `feature/383-agents-md-deck-work-carve-out`, created from the verified trunk tip `906a2cd29aa8f69c633ac88a2fa2bd7a87b304b2` (parent `origin/main` at the time of the trunk-freshness pass; the submodule checkout stood at `f9f5c54666e71e1d2b9f8c6bab3d5811789c8b44`, equal to the deck remote's `origin/main` for the `.gitmodules`-tracked branch `main` — `at-tip` for both, no sync action required).
- **Environment facts the items depend on:** the working tree is the repository's own checkout with the `.opencode/` submodule present; the deck's remote is reachable over SSH (`git@github.com:michael-conrad/.opencode.git`), so the write-access condition the section states is checkable in place with `git -C .opencode remote get-url origin`. No fixture, no test environment, and no build step is involved: the deliverable is one Markdown file.
- **Diff base:** the items' diff instruments use the merge-base of the change branch and the trunk `main` tip at branch creation, recorded in the pull request's Provenance section.
- **Boundary exclusions** (each with its ground):
  - The deck's own content — `skills/`, `guidelines/`, `floor.md`, `reference/`, `tests-v2/`, and the deck's `AGENTS.md` — is not touched: the spec's R-11 confines the change to the root `AGENTS.md`, and the deck's rules and terminology remain the deck's to state (R-3, R-8).
  - The submodule pointer is not advanced by this change: the spec's R-11 and its Not Included section place the pointer advance in a separate parent-repository change under the existing pointer discipline. The parent's recorded gitlink (`81ac6934`) therefore stays as recorded while the checkout stands at `f9f5c5466`; the drift rides with a later real parent change.
  - No "Agent Deck" cross-reference line is added, although R-10 permits at most one: the spec's requirements are satisfied by the new section alone, and the smaller diff keeps the preservation criterion (R-10, SC-10) trivially checkable.
  - No new file, workflow, hook, tool, script, or store artifact is created: the spec's R-11 admits no path beyond the root `AGENTS.md`, and the issue's own artifacts live in the store's `issues-data` branch, outside the repository's tracked tree.
  - The repository's untracked working-tree debris (`.playwright-cli/`, `linux-x64-deb`, `out.txt`, `vendor.c`) is not staged and not touched: it is outside the spec's scope and outside every item's reach.

## Items

### Item 1 — the section's home declaration (R-1)

- **Deliverable:** a new `## .opencode Development Work` section in the root `AGENTS.md`, opened by the sentence stating that this repository is the main repository that houses the `.opencode` submodule for `.opencode` development work and that the `.opencode/` checkout here is the deck repository's own working copy (upstream `michael-conrad/.opencode`), not a read-only vendored copy.
- **RED:** read the root `AGENTS.md` on the branch tip: the file contains no `.opencode` development-work section and no sentence naming this repository as the home of `.opencode` development work — the SC-1 instrument read fails against the pre-change file.
- **GREEN:** insert the section heading and the home-declaration sentence directly after the "Agent Deck" section.
- **Tier marks:** no authored test — instrument class: fact check (the repository's test suite covers the deck's tools, not this file's prose).
- **Instrument:** read the root `AGENTS.md` at the branch tip and confirm the section exists and carries the home-declaration sentence, naming both the main-repository role and the working-copy status.
- **Guard:** the pre-existing sections ("Agent Deck", "Trunk-Based Development", "Canonical Build and Test Commands", "Submodule Pointer Discipline", "`.issues/` Is a Worktree — NOT a Regular Directory", "Reference Files") and the preamble's first two sentences must be byte-identical after the insert — the guard is the diff instrument of Item 7.

### Item 2 — the write-access condition (R-2)

- **Deliverable:** the section states the condition under which the `.opencode/` checkout may be treated as writable: the `origin` URL naming the repository `michael-conrad/.opencode` (repository path with an optional `.git` suffix) on host `github.com`, in one of the two SSH-family forms `git@github.com:michael-conrad/.opencode.git` or `ssh://git@github.com/michael-conrad/.opencode.git`; the `git://`, `https://`, `file://`, and local-path forms and any URL naming another repository or another host as non-qualifying; the determining command `git -C .opencode remote get-url origin`; and the credential precondition — the credential in use must be permitted to push to that repository, the URL condition being a proxy for write access and not a claim of it.
- **RED:** read the branch's `AGENTS.md`: the SC-2 instrument read fails against the pre-change file — the file states no write-access condition, no URL forms, no determining command, and no credential precondition.
- **GREEN:** add the condition sentence(s) to the section.
- **Tier marks:** no authored test — instrument class: fact check.
- **Instrument:** read the section at the branch tip and confirm all four content points; cross-check the stated forms against the repository's own origin (`git -C .opencode remote get-url origin`), which must satisfy the stated condition.
- **Guard:** the section must not grant an unconditional permission — the guard is Item 4's conditional-limit check; and the deck's rules stay untouched — the guard is Item 8's path-confinement check.

### Item 3 — the development-work scope, the deck's rules by pointer only, and the absence of an off-tree direction (R-3, R-8, R-9)

- **Deliverable:** the section states the operational fact that `.opencode` development work is performed in this checkout and pushed to the deck repository; it names the deck as the owner of its read-only rules and of the applicability of its terminology to this repository, by pointer only — reproducing no deck rule's text, amending no deck rule, overriding no deck rule, characterizing no rule's scope beyond the deck's own wording, and classifying this repository in no deck terminology; and it names this checkout as the only authoring location for `.opencode` development work, with no sentence directing that work elsewhere.
- **RED:** read the branch's `AGENTS.md`: the SC-3 instrument read fails against the pre-change file — the file states nowhere that `.opencode` development work is performed in this checkout; the pre-change deck-work statement ("Deck changes go through the deck's own governance card and its repository's PR process") locates the work in the deck repository without naming an authoring site, so neither the SC-3 scope statement nor the SC-9 absence is yet decidable against any section. The SC-8 read is likewise empty: no section exists whose deck references could be checked for reproduced rule text.
- **GREEN:** add the scope sentences to the section, with the authoring location stated once, the deck named as owner by pointer, and no other location named.
- **Tier marks:** no authored test — instrument class: fact check.
- **Instrument:** read the section at the branch tip and confirm the operational fact and the deck-as-owner pointer; read the section against the deck's cited texts — `.opencode/floor.md`'s deck-consumption boundary (lines 257–263), the deck README's "Consuming checkouts are read-only" paragraph (lines 124–126), `tests-v2/AGENTS.md`'s Scope Anchor (lines 11–13), and the deck's governance and merge rules — and confirm no rule text is reproduced, no rule is amended or overridden, and each reference names the deck as owner; confirm the section nowhere classifies this repository in the deck's terminology (no "this repository is the deck's home repository", no "this repository is not a consuming checkout", no equivalent classification) and nowhere characterizes the scope of the deck's read-only rules beyond the deck's own wording; then read the whole changed file and confirm the absence of any instruction to perform `.opencode` development work outside this repository's tree.
- **Guard:** the deck's files remain unmodified — the guard is Item 8's path-confinement check.

### Item 4 — the permitted operations and their limits (R-4)

- **Deliverable:** the section states that under the condition of Item 2 — its URL predicate together with its credential precondition — `.opencode` development work (branching, committing, pushing) may be performed in this tree, and that where either fails (a non-qualifying `origin` URL, or a credential not permitted to push to the deck repository) the write permission does not apply and the section authorizes no write into `.opencode/`.
- **RED:** read the branch's `AGENTS.md`: the SC-4 instrument read fails against the pre-change file — the file states no permitted operations and no failure branch.
- **GREEN:** add the permission sentence and its two failure branches to the section.
- **Tier marks:** no authored test — instrument class: fact check.
- **Instrument:** read the section at the branch tip and confirm the three operations, the two-condition precondition, and both failure branches.
- **Guard:** no unconditional permission may appear — the guard is this item's own failure-branch check, verified by reading the section for unconditional permission wording.

### Item 5 — the landing target, and where deck content does not land (R-5, R-6)

- **Deliverable:** the section states that `.opencode` development work's pull request is opened against `michael-conrad/.opencode` — not against this repository. One sentence carries both requirements: the named target states where the work lands, and the negated clause states that deck content does not land here.
- **RED:** read the branch's `AGENTS.md`: the SC-5 instrument read fails against the pre-change file — the file names no deck pull-request target, and the pre-change deck-work sentence sends deck changes to the deck's own PR process without naming the repository. SC-6's absence already holds pre-change (no pre-existing line states that deck content lands as a pull request against this repository); it is observed after the change by this item's absence-observing instrument.
- **GREEN:** add the landing-target sentence to the section.
- **Tier marks:** no authored test — instrument class: fact check.
- **Instrument:** read the section at the branch tip and confirm the target repository is named and that no sentence states that deck content lands as a pull request against this repository.
- **Guard:** the repository's own pull-request workflow is untouched — the guard is Item 8's path-confinement check.

### Item 6 — the issue-store routing (R-7)

- **Deliverable:** the section states that `.opencode` work is tracked in the deck's issue store at `.opencode/.issues/` (tracker `michael-conrad/.opencode`), and that this repository's own work is tracked in `.issues/` (tracker `michael-conrad/opencode-config`).
- **RED:** read the branch's `AGENTS.md`: the SC-7 instrument read fails against the pre-change file — the file states no issue-store routing for deck work and names no tracker repository for either store.
- **GREEN:** add the routing sentence to the section.
- **Tier marks:** no authored test — instrument class: fact check.
- **Instrument:** read the section at the branch tip and confirm both store paths and both tracker repositories; cross-check the paths against the repository's actual layout (`.opencode/.issues/` and `.issues/` exist).
- **Guard:** the existing "`.issues/` Is a Worktree — NOT a Regular Directory" section stays byte-identical — the guard is the diff instrument of Item 7.

### Item 7 — the preservation guard over the accumulated diff (R-10)

- **Deliverable:** the branch's diff over `AGENTS.md` adds the new section and leaves every other pre-existing line byte-identical, with exactly two exceptions: the preamble paragraph's third sentence (pre-change lines 4–5), whose amendment Item 9 governs, and the trailing attribution footer, whose re-stamp Item 10 governs. No "Agent Deck" cross-reference line is added.
- **RED:** run the SC-10 instrument over the accumulated branch diff (Items 1–6 committed): the read fails on any pre-existing line that was removed or modified other than the two stated exceptions, and on any added line outside the new section — except that the preamble paragraph's amended third sentence may occupy the preamble's pre-change lines 4–5 and must not add a preamble line. The guard is what forces each content item's edit to land inside the section's added lines. Its failure mode is a drifted or removed pre-existing line, not a missing one.
- **GREEN:** run the diff instrument over the accumulated branch diff and correct any drift so that only the new section's lines are added, plus the two stated exceptions once Items 9 and 10 have landed; confirm the preamble's first and second sentences and every other pre-existing line are byte-identical.
- **Tier marks:** no authored test — instrument class: fact check.
- **Instrument:** `git diff <base-commit>..<tip-commit> -- AGENTS.md` — with `<base-commit>` the merge-base of the change branch and the trunk `main` tip at branch creation, recorded in the pull request's Provenance section — and confirm the added lines are confined to the new section, the changed lines are confined to the preamble's pre-change lines 4–5 and the trailing footer, that the preamble paragraph still occupies exactly its pre-change three lines, and that no other pre-existing line is removed or modified.
- **Guard:** the guard is the item itself: it observes the preservation state of every pre-existing line, including the pointer-discipline and build/test sections.

### Item 8 — the path-confinement guard over the accumulated diff (R-11)

- **Deliverable:** the branch's full diff touches no path other than the root `AGENTS.md` — no file under `.opencode/`, no `.gitmodules`, and no other path; the submodule pointer is not advanced by this change.
- **RED:** run the SC-11 instrument over the accumulated branch diff (Items 1–6 committed, and Item 7's preservation check run — Item 7 commits only when it corrects drift, so the precondition is the accumulated diff, not a guard commit): the read fails if any path beyond `AGENTS.md` appears in the branch-wide name-only diff — the guard is what keeps the change's reach to the file the spec names. Its failure mode is an extra path in the diff (a staged submodule pointer, an unrelated file), not a missing one.
- **GREEN:** run the name-only diff over the accumulated branch diff and confirm `AGENTS.md` is the only listed path; leave the parent repository's recorded gitlink untouched.
- **Tier marks:** no authored test — instrument class: fact check.
- **Instrument:** `git diff --name-only <base-commit>..<tip-commit>` — with `<base-commit>` the merge-base of the change branch and the trunk `main` tip at branch creation, recorded in the pull request's Provenance section — and confirm `AGENTS.md` is the only listed path.
- **Guard:** the guard is the item itself: it observes the change's reach across the whole branch.

### Item 9 — the preamble reconciliation (R-12)

- **Deliverable:** the preamble paragraph's third sentence is replaced with "This file is a slim pointer to the deck plus the per-root facts it states; other per-root facts arrive from session-init." — a sentence that no longer claims the file carries no facts of its own, names session-init as the source of the per-root facts the file does not state, and does not assert that the file states no rules. The paragraph keeps its three lines: its first line stays byte-identical, its second line ends with the new sentence's first half, and its third line carries the new sentence's remainder. The preamble's first sentence ("This repository holds the agent configuration submodule.") and second sentence ("All agent rules and skills are in the submodule — not here.") remain byte-identical.
- **RED:** read the branch's `AGENTS.md`: the SC-12 instrument read fails against the pre-change file — the preamble's third sentence still claims that the file is a slim pointer carrying no facts of its own, which the section's four per-root facts contradict.
- **GREEN:** replace that sentence in place, leaving the first and second sentences untouched.
- **Tier marks:** no authored test — instrument class: fact check.
- **Instrument:** read the changed preamble paragraph and compare it against `git show <base-commit>:AGENTS.md` — confirm the first and second sentences byte-identical, and the third sentence's three content points.
- **Guard:** the first and second sentences remain byte-identical, and the deck remains the owner of the agent rules — the guard is this item's comparison against the base-commit text.

### Item 10 — the attribution footer re-stamp

- **Deliverable:** the file's trailing attribution footer is re-stamped with this session's runtime stamp, composed at emission time from the session's own identity data in the form the deck's attribution reference sets for a consuming repository's tracked file (`🤖 Co-authored with AI: <AgentName> (<ModelId>)`, per `.opencode/reference/attribution.md` §"Stamping in consuming repositories") — the footer R-10 exempts from byte-identity, and which that reference requires for an authored or edited tracked file outside the deck's own checkout.
- **RED:** read the branch's `AGENTS.md`: the footer still carries a previous session's runtime stamp — its agent name and model id are not this session's — so the assertion that the footer carries this session's stamp fails.
- **GREEN:** compose the stamp from this session's runtime identity data (the agent name and model id supplied per session, never a value hardcoded in this plan) and replace the footer line with it.
- **Tier marks:** no authored test — instrument class: fact check.
- **Instrument:** read the file's last line and confirm it carries the attribution reference's consuming-repository footer form, with the agent name and model id matching this session's runtime data (the reference's form for this footer is distinct from the floor's chat byline form, which carries a status icon and status word).
- **Guard:** the footer's position and the file's no-trailing-newline ending are preserved — the guard is Item 7's diff instrument, which observes every added and changed line outside the new section.

## Dependency order

1. **Item 1** precedes every other item: it creates the section the remaining items write into, and its RED is the precondition every later item's RED builds on.
2. **Items 2–4** follow Item 1 in that order, because Item 4's permission is conditioned on Item 2's URL predicate and credential precondition — Item 4's RED presupposes both statements exist.
3. **Item 3** follows Item 1 and precedes Item 5, because the landing target is meaningful only once the section states that the work is performed in this checkout and pushed to the deck repository; Item 3 also supplies the authoring-location statement whose absence Item 3's own SC-9 check observes, and the deck references whose fidelity Item 3's SC-8 check reads.
4. **Item 6** follows Item 1 and is independent of Items 2–5; it is sequenced here so the section's issue-store routing is stated before the guard items read it.
5. **Items 7 and 8** follow Items 1–6: both are guards over the accumulated branch diff, so their RED precondition is the six committed content items — the accumulated diff itself, whether or not a guard commit was needed.
6. **Item 9** follows Items 1–8: the preamble is reconciled against the section those items produced, not against an empty section.
7. **Item 10** follows Item 9, so the file's footer is stamped last, after every content edit is in place.

No cycle: no item's RED or GREEN depends on a later item.

## Deferrals

- **The deck-side carve-out and terminology clarification** — the deck's own statement of how its read-only rules and its terminology apply to a repository that hosts deck development work — is owned by the sibling spec in the deck repository's store that the governing spec records as not yet filed (number not yet assigned). It conditions the section's deck-terminology wording only; the operational statements this plan writes stand without it. Route: that sibling spec, filed under the deck's governance card.
- **The submodule pointer advance** to a merged deck tip — excluded by R-11 and placed in a separate parent-repository change under the existing pointer discipline. Route: the next real parent change in this repository.
- **The "Agent Deck" cross-reference line** R-10 permits at most one — this plan does not add it; the section stands on its own. Route: a later parent-repository change, if the developer asks for the pointer.

No other decision the implementation needs is deferred; each item's GREEN states the change it makes, including the exact preamble replacement sentence (Item 9).

## Traceability

| Item | SCs implemented |
|------|------------------|
| Item 1 — home declaration | SC-1 |
| Item 2 — write-access condition | SC-2 |
| Item 3 — development-work scope, deck rules by pointer only, off-tree absence | SC-3, SC-8, SC-9 |
| Item 4 — permitted operations and limits | SC-4 |
| Item 5 — landing target and not-landing-here | SC-5, SC-6 |
| Item 6 — issue-store routing | SC-7 |
| Item 7 — preservation guard over the diff | SC-10 |
| Item 8 — path-confinement guard over the diff | SC-11 |
| Item 9 — preamble reconciliation | SC-12 |
| Item 10 — attribution footer re-stamp | SC-10 (R-10's footer exception) |

## Verification summary

- **Fact checks (the plan's whole instrument class):** Items 1–6 and 9–10 verify by reading the branch's `AGENTS.md` and confirming stated content points — the repository's own test suite covers the deck's tools (`local-issues`, `session-init`) and says nothing about this file's prose, so no authored test exists or is warranted. Items 7–8 verify by running `git diff` over the accumulated branch diff.
- **Authored tests:** none. No test file is created, and no test tier applies.
- **Run timing:** every fact check runs at item cycle time, immediately after the item's commit; Item 7 re-runs at PR-check time against the final tip, since it observes the accumulated diff after Items 9 and 10 have landed their two permitted exceptions.
- **Unobserved failure modes and their routes:**
  - *The prose conveys a different meaning than the spec's requirement states* (a wording defect no text check detects) — caught by the fresh-context verification review at the PR boundary, which reads the changed file against the spec's requirements.
  - *The section reads well but misleads a session about where work is performed* (a semantic defect the spec's criteria do not observe) — caught by the same fresh-context verification review.
  - *The file's provenance or diff shape deviates from the recorded base commit* — caught by the PR body's Provenance section naming the branch, base tip, and issue, and by the branch-side diff instruments of Items 7 and 8.

🤖 Co-authored with AI: OpenCode (minimax-m3.1-flash)
