# 6. Creating packages for distribution

Turn your code into a **package** when others (or your future self) want to `pip install` it, import it from several projects, or cite it. This is optional; a well-organized analysis repository doesn't need to be a package.

Steps: structure the code → describe it in `pyproject.toml` → document it → build and publish → host the docs.

## Making packages installable

### Layout

Use the `src` layout; it prevents accidentally importing the uninstalled copy of your code during tests:

```
tidegauge/
├── pyproject.toml
├── README.md
├── LICENSE
├── CHANGELOG.md
├── src/
│   └── tidegauge/
│       ├── __init__.py
│       ├── py.typed          # marks the package as typed (optional)
│       └── stats.py
├── tests/
└── docs/
```

`uv init --lib tidegauge` creates this structure for you.

### `pyproject.toml`

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "tidegauge"
version = "0.1.0"
description = "Tools for analyzing tide-gauge time series."
readme = "README.md"
requires-python = ">=3.10"
license = "MIT"
license-files = ["LICENSE"]
authors = [{ name = "Your Name", email = "you@example.edu" }]
classifiers = [
    "Programming Language :: Python :: 3",
    "Intended Audience :: Science/Research",
    "Topic :: Scientific/Engineering",
]
dependencies = [
    "numpy>=1.26",
    "pandas>=2.0",
]

[project.optional-dependencies]
plot = ["matplotlib>=3.8"]

[dependency-groups]
dev = ["pytest", "ruff", "mypy"]
docs = ["sphinx", "furo", "myst-parser"]

[project.scripts]
tidegauge-clean = "tidegauge.cli:main"   # creates a command-line tool

[project.urls]
Homepage = "https://github.com/you/tidegauge"
Documentation = "https://tidegauge.readthedocs.io"
```

Notes:

- The package **name** must be unique on PyPI. Search at <https://pypi.org/>.
- Build backends: [`hatchling`](https://hatch.pypa.io/) is a good default; [`setuptools`](https://setuptools.pypa.io/), [`flit-core`](https://flit.pypa.io/), and [`uv_build`](https://docs.astral.sh/uv/concepts/build-backend/) are also fine. Scientific packages with compiled code (C/C++/Fortran) may use [`scikit-build-core`](https://scikit-build-core.readthedocs.io/) or [`meson-python`](https://mesonbuild.com/meson-python/).
- Dependencies of the *package* go in `dependencies` using **lower bounds, not pins**; applications pin, libraries don't.
- Expose the version at runtime: `from importlib.metadata import version; __version__ = version("tidegauge")`.
- Follow [Semantic Versioning](https://semver.org/): MAJOR.MINOR.PATCH.

### Test the install

```bash
uv pip install -e .      # editable install: changes take effect immediately
uv build                 # creates dist/*.whl and dist/*.tar.gz
```

Then try the wheel in a clean environment: `uv run --isolated --with dist/tidegauge-0.1.0-py3-none-any.whl python -c "import tidegauge"`.

## Documentation tools

Good docs include: a **README** (what it is, install, minimal example), **docstrings** on public functions, a **tutorial or examples**, and an **API reference**. [Sphinx](https://www.sphinx-doc.org/) is the standard in scientific Python (NumPy, SciPy, pandas); [MkDocs](https://www.mkdocs.org/) is a simpler alternative.

### Docstrings

Use one style consistently; NumPy style is the convention in science:

```python
def normalize(values, baseline=0.0):
    """Scale values to unit standard deviation.

    Parameters
    ----------
    values : array_like
        Input measurements, in any units.
    baseline : float, optional
        Value subtracted before scaling. Default is 0.

    Returns
    -------
    numpy.ndarray
        Normalized values with the same shape as ``values``.

    Examples
    --------
    >>> normalize([1.0, 2.0, 3.0])
    array([...])
    """
```

### Sphinx setup

```bash
uv add --group docs sphinx furo myst-parser
uv run sphinx-quickstart docs    # answer the prompts; choose separate source/build dirs if you like
```

Edit `docs/conf.py`:

```python
project = "tidegauge"
extensions = [
    "sphinx.ext.autodoc",       # pull docs from docstrings
    "sphinx.ext.autosummary",
    "sphinx.ext.napoleon",      # NumPy/Google-style docstrings
    "sphinx.ext.intersphinx",   # link to numpy/pandas docs
    "sphinx.ext.viewcode",
    "myst_parser",              # write pages in Markdown
]
html_theme = "furo"
intersphinx_mapping = {
    "python": ("https://docs.python.org/3", None),
    "numpy": ("https://numpy.org/doc/stable/", None),
}
```

Add an API page, e.g. `docs/api.md`:

````markdown
# API reference

```{eval-rst}
.. automodule:: tidegauge.stats
   :members:
```
````

Build and preview: `uv run sphinx-build -b html docs docs/_build/html` and open `docs/_build/html/index.html`. Fix warnings; use `-W` to treat them as errors in CI.

## Uploading to PyPI

The [Python Package Index](https://pypi.org/) is where `pip install` finds packages.

1. **Make accounts** on [TestPyPI](https://test.pypi.org/) (for practice) and [PyPI](https://pypi.org/). Enable two-factor authentication.
2. **Prepare a release:** update the version and changelog, run tests, commit, and tag (`git tag v0.1.0`).
3. **Build:** `uv build`
4. **Check the metadata:** `uvx twine check dist/*`
5. **Try TestPyPI first:**
   ```bash
   uv publish --publish-url https://test.pypi.org/legacy/ --token <TESTPYPI_TOKEN>
   ```
   Then install from it in a clean environment to verify (`pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ tidegauge`).
6. **Publish to PyPI:** `uv publish --token <PYPI_TOKEN>` (create an API token in your PyPI account settings; limit it to the project once the project exists).
7. Check <https://pypi.org/project/tidegauge/> and test `pip install tidegauge`.

**Important:** a published version **cannot be replaced**. If you made a mistake, release a new version. Never put tokens in code or commit them.

### Better: Trusted Publishing from GitHub Actions

PyPI supports [trusted publishing](https://docs.pypi.org/trusted-publishers/), which publishes from CI without any stored token. Configure the publisher in your PyPI project settings, then add `.github/workflows/publish.yml`:

```yaml
name: Publish
on:
  release:
    types: [published]
jobs:
  publish:
    runs-on: ubuntu-latest
    environment: pypi
    permissions:
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv build
      - run: uv publish
```

Now creating a GitHub release publishes the package.

### Other distribution routes

- **conda-forge:** the community channel. Submit a recipe via [conda-forge staged-recipes](https://conda-forge.org/docs/maintainer/adding_pkgs/); [grayskull](https://github.com/conda/grayskull) generates one from a PyPI package.
- **Install straight from GitHub:** `pip install git+https://github.com/you/tidegauge.git`.
- **Cite it:** add a [`CITATION.cff`](https://citation-file-format.github.io/) file and archive releases on [Zenodo](https://zenodo.org/) for a DOI. Consider submitting to the [Journal of Open Source Software](https://joss.theoj.org/).

## Creating Read the Docs

[Read the Docs](https://readthedocs.org/) builds and hosts your documentation for free, rebuilding automatically on every push.

1. Make sure the docs build locally, and that `docs/` is committed to a public repo on GitHub/GitLab/Bitbucket.
2. Add `.readthedocs.yaml` at the repository root:
   ```yaml
   version: 2

   build:
     os: ubuntu-24.04
     tools:
       python: "3.12"
     jobs:
       pre_create_environment:
         - asdf plugin add uv
         - asdf install uv latest
         - asdf global uv latest
       create_environment:
         - uv venv "${READTHEDOCS_VIRTUALENV_PATH}"
       install:
         - UV_PROJECT_ENVIRONMENT="${READTHEDOCS_VIRTUALENV_PATH}" uv sync --group docs

   sphinx:
     configuration: docs/conf.py
     fail_on_warning: true
   ```
   If you prefer plain pip, use `python: { install: [{ method: pip, path: ., extra_requirements: [docs] }] }` and a `docs` extra, or a `docs/requirements.txt`. The [uv recipe is in the Read the Docs documentation](https://docs.readthedocs.com/platform/stable/build-customization.html#install-dependencies-with-uv); check there for the current form.
3. Sign in to Read the Docs with your GitHub account, click **Add project**, choose your repository, and build.
4. Your docs appear at `https://<project>.readthedocs.io`. Pull requests can get preview builds (enable in project settings). Add the URL to `[project.urls]` and your README.

Docs are versioned: Read the Docs builds `latest` (default branch) and `stable` (latest tag) automatically.

## Best practices

- **Write the README first**; if you can't explain how to use the package in a page, the interface may need work.
- **Include a LICENSE** (see <https://choosealicense.com/>). Without a license, others legally can't reuse your code.
- **Keep a changelog** ([keepachangelog.com](https://keepachangelog.com/)) and use semantic versions.
- **Test in CI** on the Python versions you claim to support, including the built wheel.
- **Keep the public API small** and document it. Prefix internals with an underscore.
- **Avoid unnecessary dependencies**, and set lower bounds on the ones you do use.
- **Don't publish unfinished names**; PyPI names can't easily be reclaimed. Practice on TestPyPI.
- **Never commit** tokens, credentials, or data you don't have the right to share.

## Advanced

- **Type information:** ship a `py.typed` file and annotate the public API so users' type checkers work with your package.
- **Compiled extensions** and platform wheels: [cibuildwheel](https://cibuildwheel.pypa.io/).
- **Automated versioning** from git tags: [hatch-vcs](https://github.com/ofek/hatch-vcs) or [setuptools-scm](https://setuptools-scm.readthedocs.io/).
- **Scientific Python project template:** [Scientific Python Development Guide](https://learn.scientific-python.org/development/) and its [cookie](https://github.com/scientific-python/cookie) template.
- **Gallery of examples** in Sphinx: [sphinx-gallery](https://sphinx-gallery.github.io/).
- **Jupyter-based documentation:** [Jupyter Book](https://jupyterbook.org/) or [MyST](https://mystmd.org/).
- **Release automation:** [`python-semantic-release`](https://python-semantic-release.readthedocs.io/) or GitHub's release notes generation.
- **Supply-chain security:** [attestations](https://docs.pypi.org/attestations/) are generated automatically with trusted publishing.

## Resources

- [Python Packaging User Guide](https://packaging.python.org/) (especially [Packaging Python Projects](https://packaging.python.org/en/latest/tutorials/packaging-projects/))
- [uv: Building and publishing a package](https://docs.astral.sh/uv/guides/package/)
- [Sphinx tutorial](https://www.sphinx-doc.org/en/master/tutorial/index.html)
- [MyST Parser](https://myst-parser.readthedocs.io/)
- [Read the Docs tutorial](https://docs.readthedocs.com/platform/stable/tutorial/index.html)
- [Scientific Python Development Guide](https://learn.scientific-python.org/development/)
- [NumPy docstring guide](https://numpydoc.readthedocs.io/en/latest/format.html)
