# AGENTS.md — opencode-config Repository

This repository holds the agent configuration submodule. All agent rules and
skills are in the submodule — not here. This file is a slim pointer to the deck plus the per-root
facts it states; other per-root facts arrive from session-init.

## Agent Deck

The deck lives at `.opencode/` (submodule, upstream
`michael-conrad/.opencode`). The agent instruction floor is
[`.opencode/floor.md`](.opencode/floor.md). Deck changes go through the
deck's own governance card and its repository's PR process.

## `.opencode` Development Work

This repository is the main repository that houses the `.opencode` submodule for `.opencode` development work: the `.opencode/` checkout here is the deck repository's own working copy (upstream `michael-conrad/.opencode`), not a read-only vendored copy.

The checkout may be treated as writable when the submodule's `origin` is a direct SSH remote of the deck repository: the URL names `michael-conrad/.opencode` (the repository path, with an optional `.git` suffix) on `github.com`, in one of the two SSH-family forms — `git@github.com:michael-conrad/.opencode.git` or `ssh://git@github.com/michael-conrad/.opencode.git`. The `git://`, `https://`, `file://`, and local-path forms, and any URL naming another repository or another host, do not satisfy the condition. Check it with `git -C .opencode remote get-url origin`. The credential in use must also be permitted to push to that repository: the URL condition is a proxy for write access, not a claim of it.

`.opencode` development work is performed in this checkout — the work is authored here and pushed to the deck repository. The deck's read-only rules, and the applicability of the deck's terminology to this repository, are the deck's to state; the deck owns them, and this section names them by pointer only.

Under the condition above, `.opencode` development work — branching, committing, pushing — may be performed in this tree. Where the URL condition or the credential precondition fails, the permission does not apply and this section authorizes no write into `.opencode/`.

Such work's pull request is opened against `michael-conrad/.opencode` — not against this repository.

`.opencode` work is tracked in the deck's issue store at `.opencode/.issues/` (tracker `michael-conrad/.opencode`); this repository's own work is tracked in `.issues/` (tracker `michael-conrad/opencode-config`).

## Trunk-Based Development

Main is the single trunk. Dev branch has been removed.

## Canonical Build and Test Commands

The repository's canonical build and test commands — the declared source
the release clean-room gate resolves first (#378):

- **Build:** `cd .opencode && uv sync` — provisions the deck's test
  environment (uv-managed pytest dependencies).
- **Test:** `cd .opencode && uv run pytest` — the deck tool unit suite
  (`local-issues`, `session-init`), running in the composed parent layout.

## Submodule Pointer Discipline

Submodule pointer updates ride with real parent-repo changes in the same
commit — never pointer-only commits. This file's slimming is that pattern
in practice: pointer to the new deck rides with this rewrite.

## `.issues/` Is a Worktree — NOT a Regular Directory

`.issues/` is an orphan-branch git worktree (branch `issues-data`), gitignored
in this repo. File tools may read/write files inside it, but every git
operation on it goes through `.opencode/tools/local-issues` or explicit
`git -C .issues/` commands — parent-repo git operations on `.issues/` paths
corrupt branches.

## Reference Files

| File | Purpose |
|------|---------|
| `.opencode/floor.md` | agent instruction floor (always-injected) |
| `.opencode/.issues/AGENTS.md` | submodule issue-store workspace guide |
| `.issues/AGENTS.md` | local issue-store workspace guide |

🤖 Co-authored with AI: OpenCode (minimax-m3.1-flash)