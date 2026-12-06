# obsidian-zen - state

_Updated: 2026-12-06 by orchestrator on dev (Omarchy thread). Live state only, max ~80 lines. History -> docs/journal.md._

## Direction
Not in Compass (~/dev/brief/baseline.md missing on dev). Thread runs on dev since 2026-11-06 (moved from lab2; lab2 copy left in place, stale). Stage: maintenance (Merlin's triage 2026-12-04, via PM): bugfixes only, no new features. Plugin is shipped; keep it healthy, answer contributors, cut releases when Merlin says.

## Ship target
Zen UI is live in the Obsidian community store at 1.1.10 (GitHub release with main.js/manifest.json/styles.css). Done for the current queue: issues #2 and #3 answered and shipped (1.1.8), settings tab row fixed (1.1.9), Tabs side setting (1.1.10).

## Rulebook
AGENTS.md ## Unattended. Pushing a tag = public release; always gated.

## Waiting on Merlin
(none)

## Queue
Empty. Landed (details in journal): Q1 PR #1 drag-file-tree, Q2 CI build, Q3 release checklist, Q4 settings tabs, Q5 Git tab opt-in, Q6 Windows window buttons (#2), Q7 reset button + Only in Zen mode (#3), Q8 settings tab row spacing.

## Rundown
1.1.10 (2026-12-02, released from the Omarchy setup thread with Merlin's go): new "Tabs side" setting (Left/Right, key sidebarTabsSide, default left) in the Sidebar tabs settings tab. Tabs Zen UI creates (new vault/device) go to that sidebar via sidebarLeaf(split); existing tabs don't move; Reset to Obsidian defaults leaves it alone. Why: Omarchy vault had no workspace.json, tabs landed left while Merlin's sidebar is right. Merlin's vault: sidebarTabsSide "right". Feature ad4a361, release e95e39f, tag 1.1.10, CI + Release green, 3 assets.
Earlier: 1.1.8 (2026-11-17) Only in Zen mode, reset to defaults, Windows window buttons; 1.1.9 (2026-11-17) settings tab row inset in Obsidian 1.15.
Issues: #2 closed 2026-11-17 without a Windows confirmation; #3 open, reply posted, no answer from the author (checked 2026-12-06). No open PRs.
main = home branch and only branch; docs commits since 1.1.10 not pushed (need Merlin's go). Recon 2026-12-06: CI + Release green on 1.1.10, no PRs, CLAUDE.md/AGENTS.md match the orchestrator skill; AGENTS.md ## Unattended doesn't yet carry the maintenance stage (bugfixes only), left for Merlin since it's a rulebook change. No worktrees, no workers. Thread runs on Omarchy since 2026-12-01 (old Mac thread 21e15d35 idle).
Mac: test vault mbp ~/dev/build/zen-test-vault; iCloud vault still on pre-release 1.1.7 build until updated from the store. Backup: mbp ~/dev/build/zen-ui-backup-20261106.
