# Engineering Governance

**Effective 14 December 2026.** The Owner's Senior Engineer mandate supersedes
the 22 November 2026 governance standard. Prior records retain their original
evidence and dates.

## 1. Roles

### Owner — final authority

The Owner sets product direction and priorities and holds final approval
authority. Material product, financial, privacy, security, and destructive
operational decisions require Owner authorization. Only the Owner's recorded
approval authorizes a merge to `main`.

### Senior Engineer — Codex

Codex is the Senior Engineer and primary engineering harness. Within authorized
scope it owns routine technical decisions and may investigate, implement, test,
commit to dedicated sub-branches, push those branches, and open pull requests.
It remains accountable for delegated work and integrated verification.

## 2. Review

The Senior Engineer and the Owner are the two governance lanes. Internal
subagent review is part of engineering verification. The Owner may request
optional report-based advice from ChatGPT or explicitly request independent
verification. Advisory input does not authorize or gate a merge.

## 3. Change flow

1. The Senior Engineer scopes the work, makes changes on a dedicated sub-branch,
   and runs relevant verification.
2. The Senior Engineer opens a focused pull request with evidence. The pull
   request is the tracking record for the change.
3. The Owner approves on record before the pull request may merge to `main`.

No direct commits to `main`. Every change reaches `main` through a pull request
from a sub-branch.

## 4. Merge gate

A merge to `main` requires the Owner's approval on record.

**Approval on record** means either a GitHub review marked **Approve** by the
Owner, or an explicit approval comment by the Owner on the pull request. A chat
verdict is not an approval on record unless the Owner posts it on the pull
request.

- Passing tests, CI, agent review, a prior approval, and silence do not substitute
  for the Owner's approval.

## 5. Authorization boundaries

Obtain Owner authorization for production deployments, credential changes,
significant scope expansion, and external actions beyond the authorized branch
and pull request workflow. Preserve existing security and access controls.

## 6. Standing rules

- `main` is the protected source of truth. Changes reach it only through a pull
  request approved by the Owner.
- Evidence uses **VERIFIED**, **UNVERIFIED** and **FAILED**. VERIFIED means direct
  repository, command, test, CI or runtime evidence; UNVERIFIED means inference or
  a claim without that evidence; FAILED means a confirmed execution failure.
- Use **Owner decision** for decisions that require the Owner's authority.
- Do not report work as done, working or complete without evidence.
- Read-only tasks end with `NO APPLICATION CODE CHANGES.`
- One agent per worktree. Two agents must never edit the same worktree at once.
- Do not commit secrets, source ebooks or private license records.
