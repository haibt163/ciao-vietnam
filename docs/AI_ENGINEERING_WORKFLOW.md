# Ciao Vietnam — AI Engineering Workflow

**Last updated 14 December 2026.** The two governance lanes and merge gate are
defined in `docs/ENGINEERING_GOVERNANCE.md`. This file describes the session flow
and handoff formats.

## 1. Source of truth

- GitHub `main` is the canonical source of truth.
- Local folders and sandboxes are working copies.
- Repository files, Git history, pull requests, CI/Vercel evidence and Owner
  decisions outrank session history and prior reports.
- Current project state is in `docs/HANDOVER.md`.

## 2. Session start

1. State which Git / GitHub / shell / network capabilities this session has.
2. Read `docs/ENGINEERING_GOVERNANCE.md`, `docs/HANDOVER.md`, `AGENTS.md` and
   `AGENTS.project.md`.
3. Inspect live Git state and the relevant code.
4. Identify the task type (implementation or read-only) and authorized scope.
5. Independently verify important prior claims before relying on them.

## 3. Flow

```text
Owner sets the objective and scope
        ↓
Senior Engineer works on a dedicated sub-branch and verifies the change
        ↓
Pull request opened for tracking
        ↓
Owner approves on record
        ↓
Pull request merges to main
```

A task may move between harnesses. The incoming engineer reads the governance,
`docs/HANDOVER.md` and live Git state before continuing.

## 4. Implementation handoff

```markdown
# Implementation Handoff
## Task
## Scope
## Approach
## Changes (files / surfaces)
## Tests / Verification (real output, labelled sandbox or live)
## Evidence (screenshots, logs)
## Remaining Risks
## Unverified
## Git
Branch:
Commit:
PR:
Task type:
Engineer:
Review performed, if applicable:
```

## 5. Pull request

Every pull request states:

- what changed;
- what was verified, with real output;
- what could not be verified;
- files left unchanged on purpose;
- open questions for the Owner;
- the engineer and any review performed.

Owner steps are written in plain language, with exact commands and what to expect.

Keep the description under 200 words. Use the pull request as the review surface:
diff, commit history and visible CI/preview results. A review states what it
actually inspected and what it could not see.

## 6. Verification

- **VERIFIED** — direct repository, command, test, CI or runtime evidence.
- **UNVERIFIED** — proposal, inference or claim lacking direct evidence.
- **FAILED** — confirmed execution failure.

Run the checks defined by the repository and report actual output. Do not call
work fixed, passing, complete or production-ready without that evidence. Label
checks run in a sandbox as sandbox evidence.

## 7. Isolation and audits

- Each effort uses its own feature branch or worktree. Never let two agents edit
  the same worktree at once.
- Read-only audits may inspect concurrently, change no application code, and end
  with `NO APPLICATION CODE CHANGES.`
- Do not stack pull requests on each other when avoidable; merge or close the
  earlier one first, or say clearly that a later one contains it.
