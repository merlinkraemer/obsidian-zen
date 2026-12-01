# obsidian-zen — state

_Updated: 2026-12-01 by orchestrator on dev (Omarchy thread). Live state only, max ~80 lines. History → docs/journal.md._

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

## Rundown
1.1.8 (2026-11-17): Only in Zen mode, reset to Obsidian defaults, Windows window buttons fix. 1.1.9 (2026-11-17): settings tab row inset in Obsidian 1.15 cards.
Issues: #2 closed 2026-11-17 (completed) without a Windows confirmation from the reporter; #3 open, reply posted, no answer from the author yet (checked 2026-12-01). No open PRs.
main = home branch, released at 1.1.9 (ed70c91); docs pushed 2026-11-24 with Merlin's go, docs pushed again 2026-12-01 with Merlin's go. Thread taken over 2026-12-01 from the Mac app (old thread 21e15d35 stays idle). No worktrees, no workers. Cleanup 2026-11-24: merged branches deleted (drain/Q6b, Q7, Q8, test/q6-q7), remote refs pruned, stale .agent briefs/drafts removed. CI and Release workflows green on 1.1.9, match the build (node 20, npm ci, npm run build). Unmerged branches left: drain/Q6-20261106 (drop: discarded Q6 attempt, superseded by Q6b), feat/drag-file-tree (drop: squash-merged as PR #1, 9b4d3f9).
Mac: test vault mbp ~/dev/build/zen-test-vault (only zen-ui). iCloud vault still runs the pre-release test build (manifest says 1.1.7); updating to 1.1.9 from the store fixes that. Backup: mbp ~/dev/build/zen-ui-backup-20261106.
