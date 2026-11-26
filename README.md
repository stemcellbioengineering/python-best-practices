# Guide: Best Practices for Scientific Computing With Python

A short, practical guide to writing better Python for people who use it as a tool but don't write it for a living.

You already know enough Python to write scripts. This guide covers the tools and habits that make those scripts **reproducible, shareable, and less likely to break**, without turning you into a full-time software engineer.

## Objectives

- Lower the barrier to setting up and using standard development tools.
- Promote coding practices that make your results easier to trust and reproduce.

## How to use this guide

Each chapter stands alone. If you are new to all of this, read them in order; chapters 1–4 give the most benefit for the least effort. Advanced material is placed at the end of each chapter and can be skipped on a first read.

| # | Chapter | You will learn |
|---|---------|----------------|
| 1 | [Version control with Git](01-version-control.md) | Track changes, undo mistakes, collaborate, contribute to others' projects |
| 2 | [Dependency management](02-dependency-management.md) | Isolated, reproducible environments with `uv` or `conda` |
| 3 | [IDEs](03-ides.md) | Choose and configure VS Code or PyCharm |
| 4 | [Coding tools](04-coding-tools.md) | Type checking, linting/formatting, and automated tests |
| 5 | [Using Claude Code](05-claude-code.md) | AI-assisted coding with guardrails, `CLAUDE.md`, hooks, and skills |
| 6 | [Creating packages](06-packaging.md) | Documentation, installable packages, PyPI, Read the Docs |

An example [`CLAUDE.md`](examples/CLAUDE.md) that you can adapt for your own projects is in the `examples/` directory.

## TL;DR

If you read nothing else:

1. Put every project in a **git** repository, and commit often.
2. Give every project its own **environment** and record its dependencies (`pyproject.toml` + lock file).
3. Use an **editor that understands Python** (VS Code or PyCharm).
4. Run a **linter/formatter** (`ruff`) and write a few **tests** (`pytest`) for the code your results depend on.
5. Keep **data, code, and results** separate; never edit raw data.
6. If you use AI tools, **review everything** they write, and keep them under version control so you can undo it.

## Prerequisites

- Basic Python (functions, imports, running scripts).
- Comfort opening a terminal (PowerShell on Windows, Terminal on macOS/Linux). Commands in this guide are shown for a generic shell; Windows differences are noted where they matter.

## A suggested project layout

```
my-analysis/
├── README.md            # what this is and how to run it
├── pyproject.toml       # dependencies and tool settings
├── uv.lock              # exact versions (generated)
├── .gitignore
├── data/
│   ├── raw/             # never modified; often not committed (see chapter 1)
│   └── processed/
├── src/my_analysis/     # reusable code
├── scripts/             # entry-point scripts that call the code above
├── notebooks/
├── tests/
└── results/
```

## Further reading

- [The Turing Way](https://book.the-turing-way.org/) – handbook for reproducible research.
- [Good Enough Practices in Scientific Computing](https://doi.org/10.1371/journal.pcbi.1005510) – Wilson et al., PLOS Computational Biology, 2017.
- [Python Packaging User Guide](https://packaging.python.org/) – the authoritative packaging reference.
- [The Python Tutorial](https://docs.python.org/3/tutorial/) – official language documentation.
