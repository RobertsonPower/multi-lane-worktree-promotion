# Runbook template — Git Promotion: Chain Push And Merge

Copy this section into your repository's runbook and replace every `<PLACEHOLDER>` with real values. Rendering it once means future agent sessions copy the block instead of re-deriving it.

---

## Git Promotion: Chain Push And Merge

Promote a finished lane slice into canonical `<MAIN_BRANCH>`. The operator is the only one who pushes: the agent runs the read-only preflight and, only when every condition holds, hands the operator one paste block.

Worktrees (linked, shared object store):

- Canonical `<MAIN_BRANCH>`: `<REPO_ROOT>`
- <AGENT_1> lane: `<WORKTREES_DIR>/<LANE_DIR_1>` on `<LANE_BRANCH_1>`
- <AGENT_2> lane: `<WORKTREES_DIR>/<LANE_DIR_2>` on `<LANE_BRANCH_2>`

Substitute the requesting lane below. Never merge a lane the operator did not name.

### Preflight (agent runs, read-only)

```bash
C=<REPO_ROOT>
L=<WORKTREES_DIR>/<LANE_DIR>
git -C $C status --short --branch && git -C $C log -1 --oneline && \
git -C $L status --short --branch && git -C $L log -1 --oneline && \
git -C $C merge-base --is-ancestor HEAD $(git -C $L rev-parse HEAD) && \
echo "clean merge path"
```

Hand the operator the block only when all of these hold:

- Canonical worktree clean; `<MAIN_BRANCH>` even with its remote; no unpushed canonical commits that are not explicitly in scope.
- Lane worktree clean on its expected branch — the slice is fully committed.
- Ancestor check prints `clean merge path`. If it fails, the lanes diverged (for example the other lane merged first): stop and report; resync the lane onto `<MAIN_BRANCH>` and re-validate before promoting.
- No safety-sensitive change lacking the operator's explicit approval.

### Operator's paste block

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

Notes:

- The opening lane push is idempotent, so the block is valid whether or not the lane was already pushed.
- The final three lines are the post-merge lane resync: fast-forward the merged lane onto the merge commit and push it, so the lane never lingers "ahead N" of its remote and the next lane slice starts from merged `<MAIN_BRANCH>`. Skipping this is how two-lane work diverges.
- `git merge --ff-only @{u}` only syncs canonical to its remote; if canonical holds unpushed commits it fails and `set -e` aborts before the merge.
