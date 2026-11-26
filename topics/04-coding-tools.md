# 4. Coding tools

Three kinds of automated checks catch most mistakes before they reach your results:

| Tool type | Question it answers | Recommended tool |
|---|---|---|
| **Linter / formatter** | Is this code suspicious or inconsistently styled? | [`ruff`](https://docs.astral.sh/ruff/) |
| **Type checker** | Are values being used in ways that don't match their types? | [`mypy`](https://mypy.readthedocs.io/) or [`pyright`](https://microsoft.github.io/pyright/) |
| **Tests** | Does the code produce the right answer? | [`pytest`](https://docs.pytest.org/) |

Install them as development dependencies (see chapter 2):

```bash
uv add --dev ruff mypy pytest
```

Run them:

```bash
uv run ruff format .      # reformat code
uv run ruff check --fix . # lint and auto-fix
uv run mypy src
uv run pytest
```

## Linting and formatting with ruff

A **formatter** rewrites code into a consistent layout, so that nobody argues about style and diffs stay small. A **linter** flags likely bugs: unused variables, undefined names, mutable default arguments, bare `except:`, and so on. Ruff does both, quickly, and replaces older tools (flake8, black, isort).

Configure in `pyproject.toml`:

```toml
[tool.ruff]
line-length = 88
target-version = "py311"

[tool.ruff.lint]
select = [
    "E", "F",   # pycodestyle errors, pyflakes (the basics)
    "I",        # import sorting
    "B",        # likely bugs (flake8-bugbear)
    "UP",       # modernize syntax
    "NPY",      # NumPy deprecations
    "PD",       # pandas anti-patterns
]
```

Install the Ruff extension in your IDE (chapter 3) so problems are underlined as you type and files are formatted on save.

Example of what it catches:

```python
def add_sample(sample, seen=[]):   # B006: mutable default argument is shared between calls
    seen.append(sample)
    return seen
```

## Type checking

Python doesn't require type annotations, but adding them to function signatures documents what the function expects and lets a checker find mistakes without running the code.

```python
import numpy as np
from numpy.typing import NDArray

def normalize(values: NDArray[np.float64], baseline: float = 0.0) -> NDArray[np.float64]:
    return (values - baseline) / values.std()

def load_ids(path: str) -> list[int]:
    ...

normalize([1, 2, 3])  # mypy: argument has incompatible type "list[int]"
```

Tips:

- **Start small.** Annotate function parameters and return values in new code; don't try to annotate everything at once.
- Configure strictness gradually:
  ```toml
  [tool.mypy]
  python_version = "3.11"
  warn_unused_ignores = true
  check_untyped_defs = true
  # ignore_missing_imports = true   # for libraries without type information
  ```
- Use `X | None` (Python 3.10+) for optional values, and `dict[str, float]` / `list[int]` (3.9+) rather than `typing.Dict`.
- Dataclasses or `TypedDict` describe structured records better than loose dictionaries.
- Pylance (VS Code) and PyCharm do basic type checking in the editor; a command-line checker makes it repeatable.
- Newer, fast alternatives: [`ty`](https://docs.astral.sh/ty/) (Astral) and [`pyrefly`](https://pyrefly.org/); both are young, so check their status before depending on them.

## Tests

Tests are small functions that run your code on inputs where you know the right answer. For scientific code they:

- catch bugs when you refactor or update packages,
- document what the code is supposed to do,
- give you (and reviewers) confidence in results.

You do not need 100% coverage. Prioritize the functions that transform data or compute results.

**Layout.** Put tests in `tests/`, in files named `test_*.py`, with functions named `test_*`:

```python
# tests/test_stats.py
import numpy as np
import pytest
from my_analysis.stats import normalize, mean_of

def test_normalize_has_unit_std():
    out = normalize(np.array([1.0, 2.0, 3.0, 4.0]))
    assert out.std() == pytest.approx(1.0)

def test_mean_of_known_values():
    assert mean_of([1, 2, 3]) == pytest.approx(2.0)

def test_mean_of_empty_raises():
    with pytest.raises(ValueError):
        mean_of([])

@pytest.mark.parametrize("values, expected", [([1, 1], 1.0), ([0, 10], 5.0)])
def test_mean_parametrized(values, expected):
    assert mean_of(values) == pytest.approx(expected)
```

Run with `uv run pytest` (add `-x` to stop at the first failure, `-k name` to select by name).

**What to test in analysis code**

- **Floating point:** compare with `pytest.approx` or `numpy.testing.assert_allclose`, never `==`.
- **Known answers:** small inputs you can compute by hand, or analytical results.
- **Edge cases:** empty input, NaNs, a single value, negative numbers.
- **Properties:** results that must always hold (probabilities sum to 1, output has the same shape as input).
- **Regression:** save a validated result from a small dataset and assert that the code still reproduces it.
- **Random code:** seed your generators: `rng = np.random.default_rng(42)`.
- **Fixtures** (`@pytest.fixture`) supply shared test data. Keep test data tiny and committed in `tests/data/`.

**Make code testable.** Put logic in functions that take inputs and return outputs, with file loading and plotting kept separate. A 500-line script that does everything cannot be tested; ten small functions can.

Measure how much your tests exercise with `uv add --dev pytest-cov` and `uv run pytest --cov=my_analysis`.

## Best practices

- **Run the checks automatically**, not only by remembering to. Options: IDE integration, [pre-commit](https://pre-commit.com/) (runs before each commit), and continuous integration (below).
- **Fix the cause, not the warning.** Use `# noqa` and `# type: ignore` sparingly, with a reason.
- **Commit the tool configuration** in `pyproject.toml` so everyone uses the same rules.
- **Write a test when you find a bug**, so that it stays fixed.
- Prefer clear names, short functions, and docstrings that describe units and shapes (`"""Return flux in W/m^2."""`).

## Advanced

**Pre-commit hooks.** `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0   # use the latest release
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

```bash
uv tool install pre-commit && pre-commit install
```

**Continuous integration (GitHub Actions).** `.github/workflows/ci.yml` runs the checks on every push and pull request:

```yaml
name: CI
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync
      - run: uv run ruff check .
      - run: uv run ruff format --check .
      - run: uv run mypy src
      - run: uv run pytest
```

**Other tools:**

- [`hypothesis`](https://hypothesis.readthedocs.io/): property-based testing; generates many inputs for you.
- [`nox`](https://nox.thea.codes/) / [`tox`](https://tox.wiki/): test across Python versions.
- [`doctest`](https://docs.python.org/3/library/doctest.html): run examples in docstrings as tests.
- [`pytest-regressions`](https://pytest-regressions.readthedocs.io/) for data-file regression tests.
- [`bandit`](https://bandit.readthedocs.io/): security linter (more relevant for packages you distribute).

## Resources

- [Ruff documentation](https://docs.astral.sh/ruff/)
- [mypy documentation, including the cheat sheet](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html)
- [Python typing documentation](https://typing.python.org/)
- [pytest documentation: Get started](https://docs.pytest.org/en/stable/getting-started.html)
- [NumPy testing utilities](https://numpy.org/doc/stable/reference/routines.testing.html)
- [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
