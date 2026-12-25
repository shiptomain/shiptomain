# Claude Code Guardrails Cheat Sheet

**v1 · 25 Dec 2026 · Ship To Main**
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

## 3. Hooks: guardrails that actually block ([EP03](https://youtube.com/@ShipToMain), Wed 30 Dec)
- [ ] A PreToolUse hook blocks **only with exit 2**. Exit 0 allows. **Exit 1 shows an error and the call still runs.**
- [ ] Print the reason to **stderr** on exit 2. Claude Code shows it to the agent, which changes course.
- [ ] Turn your top 3 AGENTS.md rules into hooks and write a test for each allow and block case.
- [ ] Hooks see one tool call, not the design. Keep lint and CI as well.

## Quick reference
| Exit code from a PreToolUse hook | Result |
|---|---|
| 0 | Call goes ahead |
| 2 | Call blocked; stderr goes to the agent |
| 1 (or other) | Error shown, **call still runs** |

---
New episodes Wednesdays and Saturdays, Shorts daily: **[youtube.com/@ShipToMain](https://www.youtube.com/@ShipToMain)** · Code for every episode: [github.com/shiptomain/social-app](https://github.com/shiptomain/social-app)
