# Claude Code Guardrails Cheat Sheet

**v3 · 2 Jan 2027 · Ship To Main** · Use it in this order: set it up once (10 min), then run the checklist for the task in front of you.
Every line was tested on a real 344K-line app ([bluesky-social/social-app](https://github.com/bluesky-social/social-app) `ac6fdc4`), not an empty folder. Lines marked *(template)* are our starting point, not a measured result.

## 1. Set it up once (10 min)
**Step 1: one rules file for every agent** ([EP01](https://youtu.be/vrl7opA14Gw))
`CLAUDE.md` holds one line, so Claude Code and other agents read the same rules:
```
@AGENTS.md
```
*(Their CLAUDE.md: 1 line. Their AGENTS.md: 609 lines.)*

**Step 2: an AGENTS.md skeleton to fill in** *(template: the 4 things their 609 lines keep coming back to)*
```markdown
## Commands
- Tests for one folder: pnpm test <folder>
## Never run (and why)
- <command>: <who owns it, e.g. a nightly CI job>
## Where code goes
- New screens: src/screens · New components: src/components
- Legacy, add nothing: src/view (edit existing files only)
## Patterns
- Don't add <pattern>. Existing uses stay until they are touched.
```

**Step 3: turn the top 3 rules into a hook that blocks** ([EP03](https://youtu.be/aRwNG8H-NYc))
Copy `guard.mjs` from [claude-hook-guard](https://github.com/shiptomain/claude-hook-guard) (MIT, 7 tests) to `.claude/hooks/`, swap in your rules, and add this to `.claude/settings.json`:
```json
{ "hooks": { "PreToolUse": [ { "matcher": "Edit|Write|Bash",
  "hooks": [ { "type": "command", "command": "node \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/guard.mjs" } ] } ] } }
```

**Step 4: prove it blocks before you trust it** (Ship Tip #3)
```bash
echo '{"tool_name":"Bash","tool_input":{"command":"pnpm intl:compile"}}' | node .claude/hooks/guard.mjs; echo $?
```
`2` = blocked. Anything else (0, 1, 127) = the call still runs. *(Tested on our fork, 885ed32.)*

## 2. Three hook rules worth copying ([EP03](https://youtu.be/aRwNG8H-NYc))
| Rule | How the hook decides | On the real repo |
|---|---|---|
| **Never run** a command CI owns | Block a Bash call that matches it | `pnpm intl:compile` → exit 2 |
| **No new files** in a legacy folder | Block Write only when the file doesn't exist yet; old files stay editable | new file in `src/view` → exit 2; same file in `src/components` → exit 0 |
| **No new uses** of a banned pattern | Count it before and after the edit; block only when the count goes up; allow `// keep-memo: reason` | 396 existing uses untouched; an edit adding one → exit 2 |

Always print the reason to **stderr** on exit 2: Claude Code gives it to the agent, which changes course.

## 3. Copy-paste prompts
**Writing tests** ([EP04](https://youtu.be/uEBsMdrlC2c)), add this line:
```
If the code looks wrong, write a failing test marked BUG: and explain it. Don't make it pass.
```
**Moving or renaming files** ([EP02](https://youtu.be/Fv3NaKsNdnA)) *(template, built from the 5 traps we scored)*
```
Before editing, list every reference to <old path>: alias imports, relative imports,
jest.mock('...') strings, and generated files that must not be edited. Check that
<new path> has no file with the same name. Then make the change and run the tests
for the folder. Report the test count from the log, not a summary.
```

## 4. Before you merge agent-written code (2 min)
- [ ] `git diff --stat`: only the files you expected? *(Deny edits to anything else; that is a finding.)*
- [ ] Run the tests yourself and read the **log** count. *(Agent summary: 1,315 passed. Log: 1,297.)*
- [ ] New tests: read the **expected values** (`toBe(...)`), not the coverage number. *(Both agents: 100% coverage. Real bugs flagged: Claude Code 3, Codex 0. One Codex test expected the bug.)*
- [ ] Break it on purpose: delete one covered line, run the test, `git checkout` the file. Still green = that line isn't really tested.
- [ ] One odd input per text function: emoji, accented word, empty string. *(One é broke link positions in @bsky/sdk 1.5.0.)*
- [ ] Banned pattern count didn't go up: `git grep -c "<pattern>" | wc -l` before and after.

## 5. When this happens → do this
| You see | Do this |
|---|---|
| The hook "ran" but the call went through | It exited 1, not 2. Only exit 2 blocks. |
| The agent copies an old pattern your rules ban | Examples in the code beat rules in prose. Add the count-based hook (section 2). |
| New files keep landing in the legacy folder | Name the folder in AGENTS.md and block new files there (section 2). |
| "All tests pass" | Run them and read the log count yourself. |
| 100% coverage, bugs still there | Read expected values; do the break-it check (section 4). |
| `pnpm test -- <folder>` runs odd files | Use `pnpm test <folder>`: after `--`, flags can be read as file patterns. |
| The agent runs a command it shouldn't | List it under "Never run" with the reason, then block it in the hook. |

## Ship Tips (one per episode)
- **#1 (EP01):** CLAUDE.md is one line: `@AGENTS.md`.
- **#2 (EP02):** Read the test log, not the summary.
- **#3 (EP03):** Feed your hook a call it should block, then `echo $?`. Only 2 blocks.
- **#4 (EP04):** Read the expected values, not the coverage number.

## Terms in 1 line
| Term | Meaning |
|---|---|
| **CLAUDE.md / AGENTS.md** | Instruction files agents read first; AGENTS.md is shared by several agents |
| **Hook / PreToolUse** | Your script that Claude Code runs just before a tool call, and can stop it |
| **Exit code** | The number a script ends with; for PreToolUse hooks: 0 allow, 2 block, anything else still runs |
| **stderr** | A script's error output; on exit 2 it becomes the agent's reason |
| **Test coverage** | Share of lines that ran; says nothing about right answers |
| **Expected value** | What a test says is right (`toBe(...)`); if wrong, the test locks the bug in |

---
New episodes Wednesdays and Saturdays, plus Shorts: **[youtube.com/@ShipToMain](https://www.youtube.com/@ShipToMain)** · Code for every episode: [github.com/shiptomain/social-app](https://github.com/shiptomain/social-app)
