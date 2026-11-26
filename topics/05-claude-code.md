# 5. Using Claude Code

[Claude Code](https://code.claude.com/docs/en/overview) is an AI coding assistant from Anthropic that runs in your terminal (and in your IDE). It can read your project, edit files, run commands such as tests, and use git, all by following plain-English instructions.

For scientists, it is useful for writing boilerplate, refactoring scripts into functions, writing tests, explaining unfamiliar code, and debugging error messages. It requires a Claude subscription (Pro, Max, Team, or Enterprise) or an Anthropic API account.

> **Use it with care.** AI-generated code can be plausible but wrong, and a subtly incorrect analysis is worse than an obvious crash. Always read the changes, run your tests, and sanity-check results against known answers. Work in a git repository so every change can be reviewed and undone. Follow your institution's and journal's policies on AI use, and don't give it sensitive or restricted data.

## Install and setup

Check the [official setup page](https://code.claude.com/docs/en/setup) for current instructions. At the time of writing:

- macOS/Linux/WSL: `curl -fsSL https://claude.ai/install.sh | bash`
- Windows (PowerShell): `irm https://claude.ai/install.ps1 | iex`
- Or with Homebrew: `brew install --cask claude-code`; or with WinGet: `winget install Anthropic.ClaudeCode`.

Then start it from inside your project folder and log in when prompted:

```bash
cd my-analysis
claude
```

Basics:

- Type a request: `Add a function that removes outliers beyond 3 sigma, with tests.`
- Claude asks permission before editing files or running commands. Review what it proposes. **Plan mode** (Shift+Tab to cycle modes) lets it propose a plan before it changes anything.
- `/help` lists commands; `/init` generates a starter `CLAUDE.md`; `/clear` starts a fresh conversation; `/resume` returns to an earlier one; `/permissions` shows what it may do without asking.
- Press `Esc` to interrupt. Commit before a big task so you can `git diff` or `git restore` afterwards.

**Habits that work well**

- Give specific goals and constraints ("use pandas, no new dependencies, keep the existing function signatures").
- Ask it to **run the tests and linter** after changing code, and to explain what it did.
- Work in small steps; commit each one that you have reviewed.
- Tell it how to verify its work (a test command, an expected output).
- Don't let it silently change data files or your raw data; see the guardrails section below.

## Writing a CLAUDE.md

`CLAUDE.md` is a markdown file that Claude Code reads at the start of every session. It is how you tell it about your project and your preferences, so that you don't repeat yourself. See the [memory documentation](https://code.claude.com/docs/en/memory).

Locations (all are combined):

- `./CLAUDE.md` — project instructions, committed to git and shared with collaborators.
- `~/.claude/CLAUDE.md` — personal preferences for all your projects.
- `./CLAUDE.local.md` or subdirectory `CLAUDE.md` files — personal or directory-specific notes.

Run `/init` to generate a first draft, then edit it by hand. A good file is **short and specific**; it contains what Claude can't work out by reading the code:

1. **What the project is**, in two or three sentences.
2. **Commands**: how to install, test, lint, and run.
3. **Layout**: where code, data, and results live.
4. **Conventions**: style, naming, units, required libraries.
5. **Rules and guardrails**: things it must never do (modify `data/raw/`, add dependencies without asking).
6. **Scientific context**: the domain facts it needs (units, coordinate conventions, known quirks).

A minimal example:

```markdown
# Project: Tide-gauge analysis

Python package analyzing sea-level time series. Managed with uv.

## Commands
- Install: `uv sync`
- Test: `uv run pytest`
- Lint/format: `uv run ruff check --fix . && uv run ruff format .`

## Rules
- Never modify files in `data/raw/`.
- Ask before adding a dependency.
- All sea-level values are in millimetres; timestamps are UTC.
```

A fuller template is in [`../examples/CLAUDE.md`](../examples/CLAUDE.md). Tips: keep it under ~200 lines; prefer "do X" with a reason over long lists; update it whenever Claude makes the same mistake twice; use `@path/to/file.md` to import other files; type `#` at the prompt to add a note to memory.

## Using hooks to control behavior and enforce guardrails

A **hook** is a command that Claude Code runs automatically at certain points, for example before it runs a tool or after it edits a file. Unlike `CLAUDE.md` (which is a *request* the model usually follows), hooks are **deterministic**: your code always runs. Use hooks for things that must always happen or must never happen. Full reference: [Hooks](https://code.claude.com/docs/en/hooks).

Common events:

| Event | When it fires | Typical use |
|---|---|---|
| `PreToolUse` | Before a tool runs | Block dangerous actions (e.g. writes to `data/raw/`) |
| `PostToolUse` | After a tool succeeds | Auto-format or lint edited files |
| `UserPromptSubmit` | When you send a prompt | Add context or validate input |
| `Stop` | When Claude finishes responding | Run tests; require them to pass |
| `SessionStart` | When a session begins | Load context, e.g. environment info |

Hooks are configured in JSON settings files: `~/.claude/settings.json` (all projects), `.claude/settings.json` (project, shared via git), or `.claude/settings.local.json` (personal). Run `/hooks` to view what is active.

**Example 1: auto-format Python files after every edit**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "uv run ruff format . && uv run ruff check --fix ."
          }
        ]
      }
    ]
  }
}
```

**Example 2: block edits to raw data**

The hook receives a JSON description of the tool call on standard input. Exiting with code 2 blocks the action and sends the message written to stderr back to Claude.

`.claude/hooks/protect_raw_data.py`:

```python
#!/usr/bin/env python3
import json
import sys

event = json.load(sys.stdin)
path = event.get("tool_input", {}).get("file_path", "")

if "data/raw/" in path.replace("\\", "/"):
    print("Blocked: data/raw/ is read-only. Write derived data to data/processed/.", file=sys.stderr)
    sys.exit(2)
sys.exit(0)
```

`.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "python3 .claude/hooks/protect_raw_data.py" }
        ]
      }
    ]
  }
}
```

(On Windows, use `python` instead of `python3`.)

Hooks run with your user's permissions, so only use hooks you understand, and review any from a project you cloned.

**Other guardrails**

- **Permissions** in `.claude/settings.json` allow or deny specific tools and commands without prompting:
  ```json
  {
    "permissions": {
      "allow": ["Bash(uv run pytest:*)", "Bash(uv run ruff:*)"],
      "deny": ["Read(./.env)", "Bash(rm:*)", "Bash(git push:*)"]
    }
  }
  ```
- Keep the default permission prompts for anything that writes, deletes, or contacts the network until you trust a workflow.
- Keep secrets out of the working directory, or deny read access to them as above.

## IDE integration

Claude Code integrates with [VS Code](https://code.claude.com/docs/en/vs-code) (and compatible editors such as Cursor) and [JetBrains IDEs](https://code.claude.com/docs/en/jetbrains) such as PyCharm. See [IDE integrations](https://code.claude.com/docs/en/ide-integrations).

- **VS Code:** install the *Claude Code* extension from the Extensions view. It offers a chat panel inside the editor, shows proposed edits as diffs, and shares your current selection and open file with Claude. Running `claude` in VS Code's integrated terminal also connects automatically.
- **JetBrains / PyCharm:** install the *Claude Code* plugin from the JetBrains Marketplace, then run `claude` in the IDE's terminal. Use `/ide` inside Claude Code to connect to an IDE if it hasn't done so automatically.

Benefits: review changes as visual diffs, let Claude see your selected lines and diagnostics (lint/type errors), and use the IDE's own undo and git tools next to it.

## Skills

A **skill** is a folder of instructions (and optionally scripts) that teaches Claude how to do a specific, repeatable task. Claude loads a skill only when it is relevant, or you can invoke it by name as `/skill-name`. Skills are the right tool when `CLAUDE.md` would otherwise get long with procedures. See [Skills](https://code.claude.com/docs/en/skills).

Locations: `.claude/skills/<name>/SKILL.md` (project, shared via git) or `~/.claude/skills/<name>/SKILL.md` (personal).

Example: `.claude/skills/new-analysis/SKILL.md`

```markdown
---
name: new-analysis
description: Create a new analysis script with tests. Use when the user asks to start a new analysis or add a processing step.
---

# New analysis

1. Put reusable logic in `src/my_analysis/<name>.py` as small, typed functions.
2. Put the command-line entry point in `scripts/<name>.py`; it only parses arguments and calls the functions.
3. Add tests in `tests/test_<name>.py` using small synthetic data and `pytest.approx`.
4. Run `uv run ruff check --fix . && uv run pytest` and fix any failures.
5. Add a short entry to `README.md` describing how to run it.
```

Ideas for scientists: a skill that scaffolds an analysis; one that reviews a script for reproducibility (seeds, hard-coded paths, unrecorded parameters); one that produces a figure in your lab's style; one that writes a methods paragraph from a script.

## Advanced

- **Subagents** run focused tasks in a separate context (for example, a code reviewer): [Subagents](https://code.claude.com/docs/en/sub-agents).
- **MCP servers** connect Claude to external tools and data sources: [MCP](https://code.claude.com/docs/en/mcp).
- **Slash commands** you define yourself (markdown files in `.claude/commands/`); skills largely supersede these.
- **Headless mode** (`claude -p "prompt"`) for scripts and CI.
- **Plugins** bundle skills, hooks, and commands for sharing.
- **Context management:** long sessions get less accurate; use `/clear` between unrelated tasks and `/compact` to summarize.
- **Cost and usage:** check `/cost` or `/usage` (depending on your plan).
- **Run in a sandbox or container** if you want to let it work with fewer permission prompts.

## Resources

- [Claude Code documentation](https://code.claude.com/docs/en/overview)
- [Common workflows](https://code.claude.com/docs/en/common-workflows)
- [Settings reference](https://code.claude.com/docs/en/settings)
- [Hooks reference](https://code.claude.com/docs/en/hooks)
- [Skills](https://code.claude.com/docs/en/skills)
- [Anthropic Skills repository](https://github.com/anthropics/skills)
