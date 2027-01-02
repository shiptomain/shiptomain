# Ship To Main

**AI coding agents tested on real, large codebases. Real numbers, and what broke.**

Every episode runs Claude Code (and other agents) on a real open-source app, here a 344K-line TypeScript codebase for iOS, Android and web, and shows the commands, the diffs and the numbers. Nothing staged, nothing in an empty folder.

▶️ **YouTube:** [@ShipToMain](https://www.youtube.com/@ShipToMain) · New episodes Wednesdays and Saturdays, Shorts daily

📸 **Instagram:** [@shiptomain](https://www.instagram.com/shiptomain/)

📄 **Free: [Claude Code Guardrails Cheat Sheet](CHEATSHEET.md)** ([PDF](Claude-Code-Guardrails-Cheat-Sheet.pdf)) · every line tested on a real 344K-line app

## Episodes and their code

| # | Episode | Code |
|---|---|---|
| 01 | [CLAUDE.md vs AGENTS.md: How a Real Team Sets Up Claude Code](https://youtu.be/vrl7opA14Gw) | [bluesky-social/social-app @ ac6fdc4](https://github.com/bluesky-social/social-app/tree/ac6fdc4) (the setup we review) |
| 02 | [Claude Code Refactor on a Real 344K-Line Codebase: 5 Traps, 0 Missed](https://youtu.be/Fv3NaKsNdnA) | [branch `ep02-errormessage`](https://github.com/shiptomain/social-app/tree/ep02-errormessage) |
| 03 | [Claude Code Hooks on a Real Codebase: Why Exit 1 Doesn't Block](https://youtu.be/aRwNG8H-NYc) | [branch `ep03-agent-guardrails`](https://github.com/shiptomain/social-app/tree/ep03-agent-guardrails) · hook + 7 tests: [claude-hook-guard](https://github.com/shiptomain/claude-hook-guard) |
| 04 | [Claude Code vs Codex: 100% Coverage, Only One Found the Bugs](https://youtu.be/uEBsMdrlC2c) | branches [`ep04-claude`](https://github.com/shiptomain/social-app/tree/ep04-claude) · [`ep04-codex`](https://github.com/shiptomain/social-app/tree/ep04-codex) · score sheet + reproduction: [`ep04-evidence`](https://github.com/shiptomain/social-app/tree/ep04-evidence/ep04) |

All work happens on our fork, [shiptomain/social-app](https://github.com/shiptomain/social-app), one branch per episode, on top of upstream commit `ac6fdc4` (4 Dec 2026). Every number on screen comes from a command you can run on that branch.

## What to steal from EP01

- One instructions file, imported by every agent (`CLAUDE.md` is one line: `@AGENTS.md`)
- List the commands agents must **not** run
- Name your legacy folders, or agents extend them
- Enforce what matters with lint and CI, not prose
