# obsidian-zen — state

_Updated: 2026-11-17 by orchestrator on dev. Live state only, max ~80 lines. History → docs/journal.md._

## Direction
Not in Compass (~/dev/brief/baseline.md missing on dev). Thread runs on dev since 2026-11-06 (moved from lab2; lab2 copy left in place, stale). Maintenance mode: plugin is shipped; keep it healthy, answer contributors, cut releases when Merlin says.

## Ship target
Zen UI is live in the Obsidian community store at 1.1.9 (GitHub release with main.js/manifest.json/styles.css). Done for the current queue: issues #2 and #3 answered and shipped (1.1.8), settings tab row fixed (1.1.9).

## Rulebook
AGENTS.md ## Unattended. Pushing a tag = public release; always gated.

## Waiting on Merlin
(none)

## Queue
Empty. Landed (details in journal): Q1 PR #1 drag-file-tree, Q2 CI build, Q3 release checklist, Q4 settings tabs, Q5 Git tab opt-in, Q6 Windows window buttons (#2), Q7 reset button + Only in Zen mode (#3), Q8 settings tab row spacing.

## Branches
main = home branch, released at 1.1.9 (ed70c91); local docs commits ahead of origin, unpushed. No worktrees. Kept merged branches: drain/Q6b, drain/Q7, drain/Q8, test/q6-q7; drain/Q6-20261106 is a discarded attempt; feat/drag-file-tree is old PR #1 work.
Mac test vault: mbp ~/dev/build/zen-test-vault (only zen-ui). Old iCloud vault plugin backup: mbp ~/dev/build/zen-ui-backup-20261106 (iCloud vault still runs the pre-release test build until the store update lands).

## Rundown
1.1.8 (2026-11-17): Only in Zen mode, reset to Obsidian defaults, Windows window buttons fix. 1.1.9: settings tab row inset in Obsidian 1.15 cards. Replies posted on #2 and #3; both issues still open. #2 fix is unverified on Windows; waiting on the reporter. CLAUDE.md "## Orchestrator" still says lab2 (stale, not changed in this refresh).
