# 3. IDEs

An integrated development environment (IDE) or a good code editor gives you autocomplete, error highlighting, a debugger, a built-in terminal, git integration, and test runners in one place. Compared with a plain text editor, it catches mistakes as you type.

Pick **one** and learn it reasonably well. Both of these are free for Python work:

| | **VS Code** | **PyCharm** |
|---|---|---|
| Type | Lightweight editor, extended by plugins | Full Python IDE |
| Strengths | Fast, flexible, many languages, excellent Jupyter support, remote/SSH development | Powerful refactoring, debugger, and code inspection out of the box; scientific tooling |
| Cost | Free | Free (PyCharm, unified edition); some features require a paid subscription |
| Best if | You also use R, Julia, LaTeX, shell, etc., or work on remote machines | You mostly write Python and want everything pre-configured |

Other options: [JupyterLab](https://jupyter.org/) (notebooks), [Spyder](https://www.spyder-ide.org/) (MATLAB-like, popular in science), [Positron](https://positron.posit.co/) (data-science IDE from Posit), [Zed](https://zed.dev/), and Vim/Emacs for those who already use them.

## VS Code

**Install:** <https://code.visualstudio.com/> (or `winget install Microsoft.VisualStudioCode`).

**Extensions** (Ctrl/Cmd+Shift+X):

- **Python** and **Pylance** (Microsoft): language support, debugging, test discovery.
- **Jupyter** (Microsoft): run notebooks inside VS Code.
- **Ruff** (Astral): linting and formatting (see chapter 4).
- **GitLens** (optional): richer git history.
- **Claude Code** (optional): see chapter 5.

**First-time setup**

1. *File → Open Folder* and open your project folder (always open the project root).
2. Ctrl/Cmd+Shift+P → **Python: Select Interpreter** → choose `.venv` in your project (created by `uv sync`; see chapter 2).
3. Create `.vscode/settings.json` to share settings with collaborators:
   ```json
   {
     "python.testing.pytestEnabled": true,
     "python.testing.pytestArgs": ["tests"],
     "[python]": {
       "editor.defaultFormatter": "charliermarsh.ruff",
       "editor.formatOnSave": true,
       "editor.codeActionsOnSave": { "source.fixAll.ruff": "explicit" }
     }
   }
   ```

**Useful features**

- **Debugger:** click left of a line number to set a breakpoint, then press F5. Inspect variables instead of adding `print` everywhere.
- **Command Palette** (Ctrl/Cmd+Shift+P): everything is here.
- **Source Control panel:** stage, commit, diff, and resolve merge conflicts.
- **Integrated terminal** (Ctrl+\`): opens with your environment activated.
- **Remote - SSH:** edit code on a cluster or lab server as if it were local.

## PyCharm

**Install:** <https://www.jetbrains.com/pycharm/download/> (or via the JetBrains Toolbox).

**First-time setup**

1. *Open* your project folder (or *Get from VCS* to clone from GitHub).
2. *Settings → Project → Python Interpreter* → *Add Interpreter*. PyCharm supports uv, conda, and virtualenv environments; choose the one you created in chapter 2.
3. *Settings → Tools → Python Integrated Tools → Default test runner* → **pytest**.
4. Install the **Ruff** plugin (or use the built-in support in recent versions) for linting/formatting.

**Useful features**

- **Debugger** with variable inspection and conditional breakpoints.
- **Refactor → Rename** (Shift+F6) renames a symbol everywhere, safely.
- **Scientific mode:** data viewer for arrays/DataFrames and an integrated plot viewer.
- **Git tool window and local history** (even uncommitted changes can be recovered).
- **Code → Inspect Code** gives a project-wide list of potential problems.

## Best practices (either IDE)

- **Select the project's environment** as the interpreter so autocomplete and linting see your installed packages.
- **Learn the debugger.** It is the fastest way to find out why code misbehaves.
- **Enable format-on-save** so style never needs a thought.
- **Show type and lint errors** in the editor and fix them as they appear (chapter 4).
- **Learn ~10 keyboard shortcuts**: go to definition, find usages, rename, run, debug, command palette/search everywhere.
- **Commit editor settings that help the team** (`.vscode/settings.json`); keep personal ones out. PyCharm's `../.idea` folder is usually git-ignored except for shared run configurations.
- **Notebooks vs scripts:** notebooks are great for exploration; move reusable logic into `.py` modules that notebooks import, so it can be tested and reviewed.

## Advanced

- **Dev containers** ([VS Code](https://code.visualstudio.com/docs/devcontainers/containers)) give everyone an identical environment.
- **Remote development:** [VS Code Remote SSH](https://code.visualstudio.com/docs/remote/ssh) and [PyCharm remote interpreters](https://www.jetbrains.com/help/pycharm/remote-development-overview.html).
- **Workspace-specific tasks** (`.vscode/tasks.json`) to run common commands.
- **Profiling:** both IDEs integrate with `cProfile`; see also [py-spy](https://github.com/benfred/py-spy).

## Resources

- [VS Code: Python tutorial](https://code.visualstudio.com/docs/python/python-tutorial)
- [VS Code: Python debugging](https://code.visualstudio.com/docs/python/debugging)
- [PyCharm documentation](https://www.jetbrains.com/help/pycharm/)
- [PyCharm: Getting started](https://www.jetbrains.com/help/pycharm/quick-start-guide.html)
