# handoff-plan

An agent skill that turns a spec into a test-first implementation plan that someone new to the codebase could pick up and execute without guessing.

Works with Claude Code and any agent harness that loads `SKILL.md` skills.

## Why

When an agent plans before it codes, the plan tends to go wrong in one of two ways:

- **Too vague.** You get "add validation", "handle edge cases", or "TBD". The person (or agent) executing the plan has to make the real decisions, and they make them differently from task to task.
- **Too detailed.** The plan contains every function body. It's longer than the code, slow to review, and out of date as soon as the first test fails.

This skill keeps the plan to the decisions that matter: which files, exact signatures, exact values from the spec, and the test that proves each task. Everything else is left to the implementer.

## How it works

```
  spec arrives
       │
       ▼
  1. Check scope ────── several subsystems? → one plan each
       │
       ▼
  2. Map the files ──── one job per file, grouped by what changes together
       │
       ▼
  3. Size the tasks ─── smallest reviewable unit with its own test cycle
       │
       ▼
  4. Write the plan ─── header · global constraints · risk list · tasks
       │
       ▼
  5. Self-review ────── coverage · gaps/transcripts · names · risks · proportion
       │
       ▼
  6. Hand off ───────── user reviews the plan and picks how to execute it
```

Every task lists the files it touches, what it **Uses** from earlier tasks, and what it **Provides** to later ones. That way an implementer who only sees one task still gets the names and types right.

## Install

**Claude Code (personal, all projects):**

```bash
git clone https://github.com/RK905/handoff-plan /tmp/hp
cp -r /tmp/hp/skills/handoff-plan ~/.claude/skills/
```

**One project only:** copy `skills/handoff-plan` into `<project>/.claude/skills/`.

**Other harnesses:** point your agent at `skills/handoff-plan/SKILL.md`. Codex, Cursor, Gemini CLI, and others can load it as an instruction file or rule.

## Usage

The skill triggers on its own when you hand the agent a spec for a multi-step task. You can also call it directly:

```
/handoff-plan docs/specs/csv-import.md
```

| Input | What it is | Example |
|---|---|---|
| `spec` | The requirements or design doc to plan from | `docs/specs/csv-import.md` |
| `location` | Where to save the plan (optional) | `plans/` (default `docs/plans/`) |
| `execution` | How you want it executed, if you already know (optional) | `single session` |

**Example task from a generated plan:**

````markdown
### Task 2: Row parser

**Files:** Create `importer/parse.py` · Test `tests/test_parse.py`
**Uses:** `Schema` from Task 1 (`importer/schema.py`)
**Provides:** `parse_row(raw: list[str], schema: Schema) -> Record`

- [ ] Write failing test `test_rejects_short_row`, which asserts `parse_row(["a"], SCHEMA)` raises `RowError("expected 3 columns, got 1")`
- [ ] Run `pytest tests/test_parse.py -v`. Expect FAIL.
- [ ] Implement `parse_row` in `importer/parse.py`
- [ ] Run `pytest tests/test_parse.py -v`. Expect PASS.
- [ ] Commit: `git commit -m "feat: parse and validate CSV rows"`
````

## Tips

- Write a spec first, even a short one. The plan copies exact values from it, so it can only be as precise as the spec.
- Read the **Risk list** carefully. It names the inputs the spec never mentioned but real users will hit.
- If the plan has more code than prose, ask the agent to run step 5 again with a focus on proportion.
- It pairs well with a test-first skill such as [fail-first](https://github.com/RK905/fail-first) during execution.

## Credits

Based on the `writing-plans` skill from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent, licensed under MIT. See [NOTICE](NOTICE) for what changed.

## License

MIT. See [LICENSE](LICENSE).
