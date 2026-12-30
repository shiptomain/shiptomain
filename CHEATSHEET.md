# Claude Code Guardrails Cheat Sheet

**v2 · 30 Dec 2026 · Ship To Main** · What's new: EP03 hooks live, Ship Tips #1-#3
Every line was tested on a real 344K-line TypeScript app ([bluesky-social/social-app](https://github.com/bluesky-social/social-app) at commit `ac6fdc4`, 4 Dec 2026), not an empty folder.

## 1. Rules: one file, written for agents ([EP01](https://youtu.be/vrl7opA14Gw))
- [ ] Keep all rules in **AGENTS.md**. Make **CLAUDE.md** one line: `@AGENTS.md`. Every agent then reads the same file. *(Their CLAUDE.md: 1 line. Their AGENTS.md: 609 lines.)*
- [ ] List the commands agents must **not** run, and why. *(Theirs: 2 translation commands a nightly CI job owns.)*
- [ ] Name your legacy folders, or agents copy them. *(Their legacy folder still holds 219 files.)*
- [ ] Rules in prose lose to examples in the code. *(396 files still use the useMemo/useCallback pattern their rules ban.)* Enforce what matters with lint or hooks.

## 2. Before a big change ([EP02](https://youtu.be/Fv3NaKsNdnA))
- [ ] Write the traps down **before** the run, then score the result. *(5 traps on a 24-file move; 0 missed.)*
- [ ] Search for every way the old path appears: alias imports, **relative** imports, `jest.mock('...')` strings, generated files that must not be edited.
- [ ] Check for a name collision at the destination before moving anything.
- [ ] Read the test **log**, not the agent's summary. *(Summary: 1,315 tests passed. Log: 1,297. An earlier run was added in.)*
- [ ] Run tests for a folder as `pnpm test <folder>`. With `pnpm test -- <folder>`, flags can be read as file patterns.

## 3. Hooks: guardrails that actually block ([EP03](https://youtu.be/aRwNG8H-NYc))
- [ ] A PreToolUse hook blocks **only with exit 2**. Exit 0 allows. **Exit 1 shows an error and the call still runs.**
- [ ] Print the reason to **stderr** on exit 2. Claude Code shows it to the agent, which changes course.
- [ ] Turn your top 3 AGENTS.md rules into hooks and write a test for each allow and block case.
- [ ] Hooks see one tool call, not the design. Keep lint and CI as well.
- [ ] Starter hook + 7 tests to copy: [github.com/shiptomain/claude-hook-guard](https://github.com/shiptomain/claude-hook-guard) (MIT).

## Ship Tips (one per episode)
- [ ] **#1 (EP01):** Make CLAUDE.md one line: `@AGENTS.md`. One file, every agent.
- [ ] **#2 (EP02):** Read the test log, not the summary. *(1,315 claimed vs 1,297 in the log.)*
- [ ] **#3 (EP03):** Before you trust a hook, feed it a call it should block, then `echo $?`. **2 = blocked.** Anything else (1, 0, 127) = the call still runs.
  `echo '{"tool_name":"Bash","tool_input":{"command":"pnpm intl:compile"}}' | node .claude/hooks/guard.mjs; echo $?` → `2` *(tested on our fork, 885ed32)*

## Quick reference
| Exit code from a PreToolUse hook | Result |
|---|---|
| 0 | Call goes ahead |
| 2 | Call blocked; stderr goes to the agent |
| 1 (or other) | Error shown, **call still runs** |

## Terms in 1 line
| Term | Meaning |
|---|---|
| **CLAUDE.md** | The file Claude Code reads first in a repo, holding the project's instructions |
| **AGENTS.md** | A shared instructions file that several coding agents (Codex and others) read |
| **`@AGENTS.md`** | A line in CLAUDE.md that imports another file's contents |
| **Hook** | Your own script that Claude Code runs automatically at a set moment |
| **PreToolUse** | The moment just before the agent runs a tool (edit a file, run a command), when a hook can stop it |
| **Exit code** | The number a script ends with: 0 = OK; for hooks, 2 = block |
| **stderr** | A script's error output; on exit 2, Claude Code passes it to the agent as the reason |
| **Lint** | An automatic code-style and rule checker |
| **CI** | Checks that run on a server for every change (tests, lint, builds) |
| **Legacy folder** | Old code kept around but no longer the pattern to copy |
| **Alias vs relative import** | `#/components/X` (alias) vs `../../X` (relative): two ways to refer to the same file |
| **`jest.mock('path')`** | A test line that fakes a module, with its path written as plain text |

---
New episodes Wednesdays and Saturdays, Shorts daily: **[youtube.com/@ShipToMain](https://www.youtube.com/@ShipToMain)** · Code for every episode: [github.com/shiptomain/social-app](https://github.com/shiptomain/social-app)
