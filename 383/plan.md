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
- **RED:** the root `AGENTS.md` contains no `.opencode` development-work section and no sentence naming this repository as the home of `.opencode` development work — the assertion "the file states that this repository is the main repository housing the `.opencode` submodule for `.opencode` development work" fails against the pre-change file.
- **GREEN:** insert the section heading and the home-declaration sentence directly after the "Agent Deck" section.
- **Tier marks:** no authored test — fact check only (the repository's test suite covers the deck's tools, not this file's prose).
- **Instrument:** read the root `AGENTS.md` at the branch tip and confirm the section exists and carries the home-declaration sentence, naming both the main-repository role and the working-copy status.
- **Guard:** the pre-existing sections ("Agent Deck", "Trunk-Based Development", "Canonical Build and Test Commands", "Submodule Pointer Discipline", "`.issues/` Is a Worktree — NOT a Regular Directory", "Reference Files") and the preamble's first two sentences must be byte-identical after the insert — the guard is the diff instrument of Item 9.

### Item 2 — the write-access condition (R-2)

- **Deliverable:** the section states the condition under which the `.opencode/` checkout may be treated as writable: the `origin` URL naming the repository `michael-conrad/.opencode` (repository path with an optional `.git` suffix) on host `github.com`, in one of the two SSH-family forms `git@github.com:michael-conrad/.opencode.git` or `ssh://git@github.com/michael-conrad/.opencode.git`; the `git://`, `https://`, `file://`, and local-path forms and any URL naming another repository or another host as non-qualifying; the determining command `git -C .opencode remote get-url origin`; and the credential precondition — the credential in use must be permitted to push to that repository, the URL condition being a proxy for write access and not a claim of it.
- **RED:** against the pre-change file, the assertion "the file states the write-access condition, its qualifying and non-qualifying URL forms, the determining command, and the credential precondition" fails — the section does not exist.
- **GREEN:** add the condition sentence(s) to the section.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** read the section at the branch tip and confirm all four content points; cross-check the stated forms against the repository's own origin (`git -C .opencode remote get-url origin`), which must satisfy the stated condition.
- **Guard:** the section must not grant an unconditional permission — the guard is Item 4's conditional-limit check, and the section must not name a credential as a precondition of the deck's rules (R-8's guard).

### Item 3 — the development-work scope statement (R-3)

- **Deliverable:** the section states the operational fact that `.opencode` development work is performed in this checkout and pushed to the deck repository, and states that the deck's read-only rules and the applicability of the deck's terminology to this repository are the deck's to state, naming the deck as their owner — without reproducing their text, characterizing their scope beyond the deck's own wording, or classifying this repository in the deck's terminology.
- **RED:** against the pre-change file, the assertion "the file states where `.opencode` development work is performed and names the deck as the owner of its rules" fails — the section does not exist.
- **GREEN:** add the scope sentences to the section.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** read the section at the branch tip and confirm the operational fact, the deck-as-owner pointer, and the absence of reproduced deck-rule text and of any deck-terminology classification of this repository.
- **Guard:** the deck's rules remain unmodified — the guard is Item 7's deck-rule check and the path-confinement guard of Item 10.

### Item 4 — the permitted operations and their limits (R-4)

- **Deliverable:** the section states that under the condition of Item 2 — its URL predicate together with its credential precondition — `.opencode` development work (branching, committing, pushing) may be performed in this tree, and that where either fails (a non-qualifying `origin` URL, or a credential not permitted to push to the deck repository) the write permission does not apply and the section authorizes no write into `.opencode/`.
- **RED:** against the pre-change file, the assertion "the file states the permitted operations together with both failure branches" fails — the section does not exist.
- **GREEN:** add the permission sentence and its two failure branches to the section.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** read the section at the branch tip and confirm the three operations, the two-condition precondition, and both failure branches.
- **Guard:** no unconditional permission may appear — the guard is this item's own failure-branch check, verified by reading the section for any unconditional permission wording.

### Item 5 — the landing target, and where deck content does not land (R-5, R-6)

- **Deliverable:** the section states that `.opencode` development work's pull request is opened against `michael-conrad/.opencode` — not against this repository. One sentence carries both requirements: the named target states where the work lands, and the negated clause states that deck content does not land here.
- **RED:** against the pre-change file, the assertion "the file names `michael-conrad/.opencode` as the deck pull request's target and names no landing target in this repository" fails — the section does not exist.
- **GREEN:** add the landing-target sentence to the section.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** read the section at the branch tip and confirm the target repository is named and that no sentence states that deck content lands as a pull request against this repository.
- **Guard:** the repository's own pull-request workflow is untouched — the guard is the path-confinement guard of Item 10.

### Item 6 — the issue-store routing (R-7)

- **Deliverable:** the section states that `.opencode` work is tracked in the deck's issue store at `.opencode/.issues/` (tracker `michael-conrad/.opencode`), and that this repository's own work is tracked in `.issues/` (tracker `michael-conrad/opencode-config`).
- **RED:** against the pre-change file, the assertion "the file names both stores and both trackers" fails — the section does not exist.
- **GREEN:** add the routing sentence to the section.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** read the section at the branch tip and confirm both store paths and both tracker repositories; cross-check the paths against the repository's actual layout (`.opencode/.issues/` and `.issues/` exist).
- **Guard:** the existing "`.issues/` Is a Worktree — NOT a Regular Directory" section stays byte-identical — the guard is the diff instrument of Item 9.

### Item 7 — the deck's rules referenced by pointer only (R-8)

- **Deliverable:** every deck rule the section names is a pointer-style reference that names the deck as that rule's owner; the section reproduces no deck rule's text, amends no deck rule, and overrides no deck rule, and any statement of a deck rule's applicability to this repository uses the deck's own wording or is left to the deck.
- **RED:** against the pre-change file, the assertion "the section contains no reproduced deck-rule text and every deck reference names the deck as owner" cannot pass — the section does not exist, so no deck reference exists to check; the check fails on the missing section.
- **GREEN:** write the section's deck references as owner-pointers (as drafted in Items 1–6), and re-read them against the deck's own texts.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** read the new section against the deck's cited texts — `.opencode/floor.md`'s deck-consumption boundary (lines 257–263), the deck README's "Consuming checkouts are read-only" paragraph (lines 124–126), `tests-v2/AGENTS.md`'s Scope Anchor (lines 11–13), and the deck's governance and merge rules — and confirm no rule text is reproduced, no rule is amended or overridden, and each reference names the deck as owner.
- **Guard:** the deck's files remain unmodified — the guard is the path-confinement guard of Item 10.

### Item 8 — no off-tree direction (R-9)

- **Deliverable:** the changed root `AGENTS.md` contains no instruction to perform `.opencode` development work outside this repository's tree; the section's statements direct the work into this checkout and its push target.
- **RED:** against the pre-change file, the assertion "the file contains no instruction to perform `.opencode` development work outside this repository's tree" fails, because the file's deck-work statements are the pointer "Deck changes go through the deck's own governance card and its repository's PR process", which locates the work in the deck repository without saying where it is authored — the absence this criterion guards is not observable until the section states the authoring location.
- **GREEN:** the section states that the work is authored in this checkout (Item 3), so no other location is named as an authoring site; verify by reading the changed file.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** read the changed `AGENTS.md` in full and confirm the absence of any instruction to perform `.opencode` development work outside this repository's tree.
- **Guard:** the file's existing references to the deck's own repository remain as they are — the guard is the diff instrument of Item 9.

### Item 9 — the preservation guard over the accumulated diff (R-10)

- **Deliverable:** the branch's diff over `AGENTS.md` adds the new section and leaves every other pre-existing line byte-identical, the trailing attribution footer excepted; no pre-existing line is removed or modified, and no "Agent Deck" cross-reference line is added.
- **RED:** with Items 1–8 committed, the diff check over the accumulated branch diff fails on any pre-existing line that was removed or modified, and on any added line outside the new section — the guard is what forces each earlier item's edit to land inside the section.
- **GREEN:** run the diff instrument over the accumulated branch diff and correct any drift so that only the new section's lines are added; confirm the preamble's first two sentences and every other pre-existing line are byte-identical.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** `git diff <base-commit>..<tip-commit> -- AGENTS.md` — with `<base-commit>` the merge-base of the change branch and the trunk `main` tip at branch creation, recorded in the pull request's Provenance section — and confirm the added lines are confined to the new section and that no other pre-existing line is removed or modified.
- **Guard:** the guard is the item itself: it observes the preservation state of every pre-existing line, including the pointer-discipline and build/test sections, and its failure mode is a drifted line rather than a missing one.

### Item 10 — the path-confinement guard over the accumulated diff (R-11)

- **Deliverable:** the branch's full diff touches no path other than the root `AGENTS.md` — no file under `.opencode/`, no `.gitmodules`, and no other path; the submodule pointer is not advanced by this change.
- **RED:** with Items 1–9 committed, the branch-wide name-only diff fails if any path beyond `AGENTS.md` appears — the guard is what keeps the change's reach to the file the spec names.
- **GREEN:** run the name-only diff over the accumulated branch diff and confirm `AGENTS.md` is the only listed path; leave the parent repo's recorded gitlink untouched.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** `git diff --name-only <base-commit>..<tip-commit>` — with `<base-commit>` the merge-base of the change branch and the trunk `main` tip at branch creation, recorded in the pull request's Provenance section — and confirm `AGENTS.md` is the only listed path.
- **Guard:** the guard is the item itself: it observes the change's reach, and its failure mode is an extra path in the diff (a staged submodule pointer, an unrelated file) rather than a missing one.

### Item 11 — the preamble reconciliation (R-12)

- **Deliverable:** the preamble paragraph's third sentence is amended so that it no longer claims the file carries no facts of its own, names session-init as the source of the per-root facts the file does not state, and does not assert that the file states no rules; the preamble's first sentence ("This repository holds the agent configuration submodule.") and second sentence ("All agent rules and skills are in the submodule — not here.") remain byte-identical.
- **RED:** against the pre-change file, the assertion "the preamble's third sentence no longer claims the file carries no facts of its own" fails — the sentence reads "This file is a slim pointer only; per-root facts arrive from session-init.", which the section's four per-root facts contradict.
- **GREEN:** amend that sentence in place, leaving the first and second sentences untouched.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** read the changed preamble paragraph and compare it against `git show <base-commit>:AGENTS.md` — confirm the first and second sentences byte-identical, and the third sentence's three content points.
- **Guard:** the first and second sentences remain byte-identical, and the deck remains the owner of the agent rules — the guard is this item's comparison against the base-commit text.

### Item 12 — the attribution footer re-stamp

- **Deliverable:** the file's trailing attribution footer is re-stamped with this session's runtime stamp, `🤖 Co-authored with AI: OpenCode (minimax-m3.1-flash)` — the footer R-10 exempts from byte-identity and the deck's attribution reference requires in a consuming repository for an authored or edited tracked file.
- **RED:** against the pre-change file, the assertion "the footer names this session's runtime stamp" fails — the footer still carries the previous session's stamp (`huggingface/zai-org/GLM-5.3-Flash`).
- **GREEN:** replace the footer line with the runtime stamp.
- **Tier marks:** no authored test — fact check only.
- **Instrument:** read the file's last line and confirm it carries the runtime stamp in the attribution reference's form.
- **Guard:** the footer's position and the file's no-trailing-newline ending are preserved — the guard is Item 9's diff instrument, which observes every added and changed line outside the new section.

## Dependency order

1. **Item 1** precedes every other item: it creates the section the remaining items write into, and its RED is the precondition every later item's RED builds on.
2. **Items 2–4** follow Item 1 in that order, because Item 4's permission is conditioned on Item 2's URL predicate and credential precondition — Item 4's RED presupposes both statements exist.
3. **Item 5** follows Item 3, because the landing target is meaningful only once the section states that the work is performed in this checkout and pushed to the deck repository.
4. **Item 6** follows Item 1 and is independent of Items 2–5; it is sequenced here so the section's issue-store routing is stated before the guard items read it.
5. **Item 7** follows Items 1–6: it re-reads the deck references those items introduced, so its check observes the finished set of references rather than a partial one.
6. **Item 8** follows Items 3 and 5, whose statements supply the section's only authoring-location and landing-target content; the absence it checks is observable only once those exist.
7. **Items 9 and 10** follow Items 1–8: both are guards over the accumulated branch diff, so their RED precondition is the eight committed items.
8. **Item 11** follows Items 1–8: the preamble is reconciled against the section those items produced, not against an empty section.
9. **Item 12** follows Item 11, so the file's footer is stamped last, after every content edit is in place.

No cycle: no item's RED or GREEN depends on a later item.

## Deferrals

- **The deck-side terminology clarification** (the deck's own term for a repository that hosts deck development) — owned by a sibling spec in the deck repository's store, not yet filed. It conditions the section's deck-terminology wording only; the operational statements this plan writes stand without it. Route: that sibling spec, filed under the deck's governance card.
- **The deck's own floor carve-out** — the normative counterpart in the deck, owned by `.opencode#2852` (Part 1 of the umbrella `.opencode#2851`). Route: that issue's own pipeline; nothing in this plan depends on it.
- **The submodule pointer advance** to a merged deck tip — excluded by R-11 and placed in a separate parent-repository change under the existing pointer discipline. Route: the next real parent change in this repository.
- **The wording of the amended preamble sentence** — R-12 fixes its three content points and leaves the phrasing free; this plan fixes the phrasing it will write so the implementer need not decide it, and any other phrasing satisfying R-12 is equally acceptable.

No other decision the implementation needs is deferred; each item's GREEN states the change it makes.

## Traceability

| Item | SCs implemented |
|------|------------------|
| Item 1 — home declaration | SC-1 |
| Item 2 — write-access condition | SC-2 |
| Item 3 — development-work scope | SC-3 |
| Item 4 — permitted operations and limits | SC-4 |
| Item 5 — landing target and not-landing-here | SC-5, SC-6 |
| Item 6 — issue-store routing | SC-7 |
| Item 7 — deck rules by pointer only | SC-8 |
| Item 8 — no off-tree direction | SC-9 |
| Item 9 — preservation guard over the diff | SC-10 |
| Item 10 — path-confinement guard over the diff | SC-11 |
| Item 11 — preamble reconciliation | SC-12 |
| Item 12 — attribution footer re-stamp | SC-10 (R-10's footer exception) |

## Verification summary

- **Fact checks (the plan's whole instrument class):** Items 1–8 and 11–12 verify by reading the branch's `AGENTS.md` and confirming stated content points — the repository's own test suite covers the deck's tools (`local-issues`, `session-init`) and says nothing about this file's prose, so no authored test exists or is warranted. Items 9–10 verify by running `git diff` over the accumulated branch diff.
- **Authored tests:** none. No test file is created, and no test tier applies.
- **Run timing:** every fact check runs at item cycle time, immediately after the item's commit; Items 9 and 10 re-run at PR-check time against the final tip, since they observe the accumulated diff.
- **Unobserved failure modes and their routes:**
  - *The prose conveys a different meaning than the spec's requirement states* (a wording defect no text check detects) — caught by the fresh-context verification review at the PR boundary, which reads the changed file against the spec's requirements.
  - *The section reads well but misleads a session about where work is performed* (a semantic defect the spec's criteria do not observe) — caught by the same fresh-context verification review.
  - *The file's provenance or diff shape deviates from the recorded base commit* — caught by the PR body's Provenance section naming the branch, base tip, and issue, and by the branch-side diff instruments of Items 9 and 10.

🤖 Co-authored with AI: OpenCode (minimax-m3.1-flash)
