# 2. Dependency management

Your analysis depends on Python itself and on packages (numpy, pandas, ...). Results can change, or code can stop working, when those versions change. A **virtual environment** isolates each project's packages, and a **lock file** records the exact versions used so that you (and others) can recreate it later.

Never install packages into your system Python, and avoid `pip install` into a shared environment that every project uses.

Two good options:

| | **uv** | **conda / mamba** |
|---|---|---|
| Best for | Pure-Python and most scientific packages from PyPI | Packages with non-Python dependencies (GDAL, CUDA, R, compilers, bioinformatics tools) |
| Speed | Very fast | Slower (mamba/micromamba is faster) |
| Project files | `pyproject.toml` + `uv.lock` | `environment.yml` (+ `conda-lock` optional) |
| Manages Python versions | Yes | Yes |

If you're unsure, start with **uv**. Use **conda** if you need a package that is only available there, or if your lab/cluster already uses it.

## uv

### Install and setup

- macOS/Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
- Or: `pipx install uv`, `brew install uv`, or `winget install --id=astral-sh.uv -e`.

Check with `uv --version`. Update with `uv self update`.

### A project from scratch

```bash
uv init my-analysis          # creates pyproject.toml, README, etc.
cd my-analysis
uv add numpy pandas matplotlib      # runtime dependencies
uv add --dev pytest ruff            # development-only tools
uv run python scripts/analyze.py    # runs inside the project's environment
uv run pytest
```

`uv` creates `.venv/` automatically, installs the right Python version if needed, and writes `uv.lock`. You rarely need to activate the environment manually; `uv run` does it. (If you want to: `source .venv/bin/activate`, or `.venv\Scripts\activate` on Windows.)

### Working with someone else's project

```bash
git clone <url> && cd <project>
uv sync              # recreate the exact environment from uv.lock
```

### Single-file scripts

For a one-off script, declare dependencies inline ([PEP 723](https://peps.python.org/pep-0723/)):

```bash
uv add --script analyze.py pandas
uv run analyze.py
```

### Existing `requirements.txt`

```bash
uv init && uv add -r requirements.txt
```

### Jupyter

```bash
uv add --dev ipykernel jupyterlab
uv run jupyter lab
```

## conda

### Install and setup

Install **Miniforge** (free, uses the community `conda-forge` channel): <https://github.com/conda-forge/miniforge>. Or use [micromamba](https://mamba.readthedocs.io/en/latest/user_guide/micromamba.html) for a single fast binary.

> Note: Anaconda's default channels have licensing terms that may require a paid license for larger organizations. Using conda-forge via Miniforge avoids this.

### Usage

Describe the environment in `environment.yml` and commit it:

```yaml
name: my-analysis
channels:
  - conda-forge
dependencies:
  - python=3.12
  - numpy
  - pandas
  - matplotlib
  - pip
  - pip:
      - some-pypi-only-package
```

```bash
conda env create -f environment.yml
conda activate my-analysis
conda env update -f environment.yml --prune   # after editing the file
```

Prefer `mamba` (a drop-in replacement for `conda`) if solving is slow; recent conda versions use the same fast solver by default.

## Best practices

- **One environment per project.** Don't reuse a big "everything" environment.
- **Declare dependencies in a file** (`pyproject.toml` or `environment.yml`), not by remembering what you typed. Add packages with `uv add` rather than `uv pip install` so the file stays in sync.
- **Commit the lock file** (`uv.lock`) and the dependency file; **don't commit** `.venv/` or the conda env directory.
- **Pin loosely, lock exactly.** In `pyproject.toml` give lower bounds (`pandas>=2.0`); the lock file holds exact versions.
- **Record the Python version** (`requires-python = ">=3.11"` in `pyproject.toml`, or `.python-version`).
- **Don't mix** `pip install` and `conda install` casually in one conda environment. Install everything possible from conda first, then pip last.
- **Separate dev tools** (pytest, ruff, mypy) from runtime dependencies using dependency groups (`uv add --dev`).
- **Update deliberately**: `uv lock --upgrade` (or `uv lock --upgrade-package pandas`), then re-run your tests and commit the new lock.
- **Rebuild from scratch periodically** (delete `.venv`, `uv sync`) to prove that it works.
- **Archive for publication.** Keep the lock file with the paper's code; for long-term preservation also consider a container (see Advanced).

## Advanced

- **`pip` and `venv`** (built in): `python -m venv .venv`, `pip install -r requirements.txt`, `pip freeze > requirements.txt`. Works, but no lock file or dependency resolution across the whole project; uv is a better default.
- **Other tools:** [pixi](https://pixi.sh/) (conda packages with a uv-like workflow and lock file), [Poetry](https://python-poetry.org/), [PDM](https://pdm-project.org/), [Hatch](https://hatch.pypa.io/).
- **Containers:** [Docker](https://docs.docker.com/get-started/) or [Apptainer](https://apptainer.org/docs/) (common on HPC clusters) capture the whole system, not just Python packages.
- **Run tools without installing them:** `uvx ruff check .` (shortcut for `uv tool run`); install permanently with `uv tool install ruff`.
- **HPC clusters** often provide their own module system; check your site documentation before installing a large stack in your home directory.

## Resources

- [uv documentation](https://docs.astral.sh/uv/)
- [conda documentation](https://docs.conda.io/)
- [conda-forge](https://conda-forge.org/)
- [Python Packaging User Guide: Managing dependencies](https://packaging.python.org/en/latest/tutorials/managing-dependencies/)
- [`pyproject.toml` specification](https://packaging.python.org/en/latest/specifications/pyproject-toml/)
