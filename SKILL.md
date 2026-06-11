---
name: multi-lane-worktree-promotion
description: Use when multiple AI agents or humans work the same git repository on per-agent lane branches in linked worktrees and a finished lane slice must be promoted into the canonical main branch. The agent runs a read-only preflight, and only when every condition holds hands the human operator one paste-safe chain block (lane push, canonical sync, no-fast-forward merge, canonical push, post-merge lane resync). Trigger phrases: "chain push and merge", "promote the lane", "merge my lane into main", "reconcile lane to main", "promote this slice".
---

# Multi-Lane Worktree Promotion

A promotion workflow for repositories where multiple AI agents (or humans) each work on their own **lane branch** in a **linked git worktree**, while the canonical `main` checkout stays clean. The agent prepares everything; a human runs the push.

## The model

- One canonical worktree holds `<MAIN_BRANCH>` and is never used for agent edits. *Why:* a clean canonical checkout means merges, reviews, and emergency inspection always have an uncontaminated baseline.
- Each agent gets one lane branch (`lane-<repo>-<agent>`) checked out in a linked worktree (`git worktree add`). All worktrees share one object store, so lane branches are mergeable locally without any fetch of the lane itself. *Why:* lanes isolate concurrent agents from each other's uncommitted state while keeping promotion a purely local merge.
- **The human operator is the only one who pushes.** The agent's job ends at handing over a verified paste block. *Why:* pushing publishes; keeping a human on that trigger is the cheapest effective control against an agent publishing broken or unreviewed state.

## Agent execution notes

- The preflight is read-only and safe to run unprompted.
- The agent must never run the paste block itself: pushing is operator-only, and the merge mutates the canonical branch. Hand the block over; stop.
- On any preflight failure, stop and report — do not "fix" the discrepancy and continue silently. *Why:* a failed preflight usually means another lane or the operator changed state the agent doesn't know about.
- Never record commit/push status (SHAs, ahead/behind counts, "pending push" notes) in handoff or memory documents — git itself is the source of truth and such notes go stale the moment the operator pastes the block. Record only durable facts (what changed and why).

## Parameters

Substitute these everywhere below:

| Placeholder | Meaning | Example |
|---|---|---|
| `<REPO_ROOT>` | canonical worktree path | `~/work/myrepo` |
| `<WORKTREES_DIR>` | parent dir of lane worktrees | `~/work/.worktrees/myrepo` |
| `<LANE_DIR>` | requesting agent's worktree dir | `claude` |
| `<LANE_BRANCH>` | requesting agent's lane branch | `lane-myrepo-claude` |
| `<MAIN_BRANCH>` | canonical branch | `main` |
| `<PUSH_CMD>` / `<FETCH_CMD>` | push/fetch commands | `git push` / `git fetch origin` |

If your remote needs a wrapper (self-hosted forge reachable only through a tunnel or container network), substitute it for `<PUSH_CMD>`/`<FETCH_CMD>` — the block's structure does not change. Render a copy of this procedure with real values into your repo's runbook so future sessions copy instead of re-derive.

## One-time setup

```bash
cd <REPO_ROOT>
git branch <LANE_BRANCH> <MAIN_BRANCH>
git worktree add <WORKTREES_DIR>/<LANE_DIR> <LANE_BRANCH>
```

Repeat per agent. Never merge a lane the operator did not name. *Why:* in a multi-lane repo, "merge the lane" is ambiguous — promoting the wrong agent's half-finished work is the predictable failure.

## Promotion procedure

### 1. Preflight (agent runs, read-only)

```bash
C=<REPO_ROOT>
L=<WORKTREES_DIR>/<LANE_DIR>
git -C $C status --short --branch && git -C $C log -1 --oneline && \
git -C $L status --short --branch && git -C $L log -1 --oneline && \
git -C $C merge-base --is-ancestor HEAD $(git -C $L rev-parse HEAD) && \
echo "clean merge path"
```

Hand the operator the block only when **all** of these hold:

- Canonical worktree clean; `<MAIN_BRANCH>` even with its remote; no unpushed canonical commits that are not explicitly in scope. *Why:* the block fast-forwards canonical to its upstream before merging — local-only canonical commits make that fail, and they signal work outside the promotion's scope.
- Lane worktree clean on its expected branch — the slice is fully committed. *Why:* dirty lane files would be silently left out of the promotion.
- The ancestor check prints `clean merge path`. *Why:* canonical HEAD being an ancestor of lane HEAD **proves** the merge cannot conflict. If it fails, the lanes diverged (typically another lane merged to `<MAIN_BRANCH>` first): stop, report, resync the lane onto `<MAIN_BRANCH>`, re-validate, then promote.
- No safety-sensitive change (deployment, credentials, exposure, destructive migration) lacking the operator's explicit approval. *Why:* promotion publishes; approval boundaries must be settled before, not after.

### 2. Operator's paste block

```bash
(
  set -e
  cd <WORKTREES_DIR>/<LANE_DIR>
  <PUSH_CMD>
  cd <REPO_ROOT>
  <FETCH_CMD>
  git merge --ff-only @{u}
  git merge --no-ff --no-edit <LANE_BRANCH>
  <PUSH_CMD>
  cd <WORKTREES_DIR>/<LANE_DIR>
  git merge --ff-only <MAIN_BRANCH>
  <PUSH_CMD>
)
```

Expected end state: canonical and the lane both clean and exactly even with their remotes, with `<MAIN_BRANCH>` carrying one no-fast-forward merge commit for the slice.

Line-by-line rationale:

- **Opening lane push** is idempotent — the block is valid whether or not the lane was already pushed. *Why:* one block shape covers both "push then merge" and "merge an already-pushed lane".
- **`git merge --ff-only @{u}`** only syncs canonical to its remote. With unpushed canonical commits it fails and `set -e` aborts **before** the merge — fail-closed, nothing to undo.
- **`--no-ff` merge** keeps each promoted slice as one merge commit. *Why:* the slice stays visible as a unit in history and is revertable as a unit.
- **The final three lines are the post-merge lane resync** — fast-forward the merged lane onto the merge commit and push it. *Why:* without this the lane lingers behind `<MAIN_BRANCH>` and "ahead N" of its own remote; the next session misreads that state, and once a *second* lane merges, the first lane no longer contains its work — that is how two-lane repos diverge into real conflicts. This step was learned the hard way; do not drop it.

## Failure modes

- **Ancestor check fails** → lanes diverged. Resync the lane (`git -C <lane> merge <MAIN_BRANCH>`, resolve, commit) and re-run the preflight. Never "fix" this by merging anyway.
- **`--ff-only @{u}` aborts mid-block** → canonical has local commits. The lane push already happened (harmless); nothing else ran. Investigate the canonical commits before retrying.
- **Block run with the wrong lane substituted** → prevented by rule, not by git: the agent names exactly one lane, taken from the operator's request.

## When not to use this

- Single agent, single clone: plain feature branches are simpler.
- Platform-merged flows (pull-request merges via the forge UI): use the platform's merge; keep only the preflight idea.
