# Multi-Lane Worktree Promotion

A small, battle-tested git workflow for repositories where **multiple AI agents (or humans) work concurrently** — each on its own *lane branch* in a *linked worktree* — and finished work is promoted into a clean canonical `main` by a **human-only push gate**.

Packaged as an agent skill (`SKILL.md`, Claude Code skill format) that any coding agent can also read as plain markdown.

## The three ideas

1. **Lanes, not shared checkouts.** Each agent gets one branch (`lane-<repo>-<agent>`) checked out in its own linked worktree (`git worktree add`). Agents never collide on working-tree state; the canonical checkout stays clean. All worktrees share one object store, so promotion is a purely local merge.
2. **Agent prepares, human pushes.** The agent runs a read-only preflight — including a `merge-base --is-ancestor` check that *proves* the merge cannot conflict — and only when every condition holds hands the operator a single paste-safe block. The agent never pushes.
3. **Post-merge lane resync.** After the merge, the block fast-forwards the merged lane onto the merge commit and pushes it, so every worktree ends exactly even with its remote. Skipping this step is how two-lane repositories quietly diverge into real conflicts — it is the gap most ad-hoc setups have.

## The chain block (shape)

```bash
(
  set -e
  cd <WORKTREES_DIR>/<LANE_DIR>      # the requesting agent's lane
  <PUSH_CMD>                          # idempotent if already pushed
  cd <REPO_ROOT>                      # canonical worktree
  <FETCH_CMD>
  git merge --ff-only @{u}            # sync canonical; fails closed on local-only commits
  git merge --no-ff --no-edit <LANE_BRANCH>   # one merge commit per slice
  <PUSH_CMD>
  cd <WORKTREES_DIR>/<LANE_DIR>
  git merge --ff-only <MAIN_BRANCH>   # post-merge lane resync
  <PUSH_CMD>
)
```

`SKILL.md` carries the full procedure: parameters, one-time setup, the preflight, hand-block conditions with rationale, line-by-line whys, and failure modes.

## Install

**As a Claude Code skill:**

```bash
git clone https://github.com/RobertsonPower/multi-lane-worktree-promotion.git \
  ~/.claude/skills/multi-lane-worktree-promotion
```

(or into `<project>/.claude/skills/` for a single project).

**For any other agent / plain humans:** copy `templates/RUNBOOK-section.md` into your repo's runbook, fill in the placeholders, and point your agent instructions at it.

## Works with any remote

The push/fetch commands are parameters. Plain GitHub/GitLab needs `git push` / `git fetch origin`; self-hosted forges behind tunnels or container networks substitute their wrapper commands — the block's structure is unchanged.

## Provenance

Extracted from a production multi-agent setup (two agents + one human operator on the same repository) after the workflow's gaps — hard-coded lane names, a missing lane resync, an undefined preflight — caused real confusion and were fixed and re-proven live.

## License

MIT — see [LICENSE](LICENSE).
