# 1. Version control with Git

Git records snapshots of your project so you can see what changed, go back to any earlier state, and work with others without overwriting each other's work. It replaces folders named `analysis_final_v2_REAL.py`.

Vocabulary: a **repository** (repo) is a project tracked by git; a **commit** is a saved snapshot; a **branch** is an independent line of development; a **remote** is a copy of the repo hosted elsewhere (e.g. GitHub).

## Install and setup

**Install**

- Windows: `winget install --id Git.Git -e` or the installer from <https://git-scm.com/downloads>.
- macOS: `xcode-select --install` or `brew install git`.
- Linux: `sudo apt install git` (Debian/Ubuntu) or your distribution's equivalent.

**One-time configuration**

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.edu"
git config --global init.defaultBranch main
```

**Hosting account.** Create a free account on [GitHub](https://github.com) (or GitLab / Bitbucket). Authenticate by installing the [GitHub CLI](https://cli.github.com/) and running `gh auth login`, which handles credentials for you. Many institutions also run their own GitLab.

**A first repository**

```bash
cd my-analysis
git init
git add analysis.py README.md
git commit -m "Add initial analysis script"
```

To put it on GitHub: `gh repo create my-analysis --private --source . --push`.

## Everyday workflow

```bash
git status              # what has changed?
git diff                # see the changes
git add file.py         # stage specific files
git commit -m "Message" # save a snapshot
git log --oneline       # history
git push                # upload to the remote
git pull                # download others' changes
```

Undoing things safely:

```bash
git restore file.py            # discard uncommitted edits to a file
git revert <commit>            # new commit that undoes an old one (safe for shared history)
git switch -c experiment       # try something on a new branch
```

## Best practices

- **Commit small and often**, one logical change per commit. Commit when something works.
- **Write useful messages.** Short imperative summary (`Fix off-by-one in baseline correction`); say *why* in the body if it isn't obvious.
- **Use branches** for experiments or new features; merge when they work. Keep `main` in a runnable state.
- **Use a `../.gitignore`** so you don't commit junk. At minimum:
  ```gitignore
  .venv/
  __pycache__/
  .ipynb_checkpoints/
  .env
  *.pyc
  ```
  GitHub provides a [Python template](https://github.com/github/gitignore/blob/main/Python.gitignore).
- **Never commit secrets** (passwords, API keys, tokens). If you do, consider them compromised and revoke them; deleting the file later does not remove it from history.
- **Don't commit large or sensitive data.** Git is for text. Keep raw data in a data repository or institutional storage (e.g. Zenodo, OSF, a lab server), and document where it is in the README. Never commit patient or otherwise restricted data.
- **Be careful with notebooks.** Outputs bloat diffs. Consider [`nbstripout`](https://github.com/kynan/nbstripout) to strip outputs on commit.
- **Commit your lock file** (see chapter 2) so others get the same package versions.
- **Tag releases** that correspond to a paper or dataset: `git tag -a v1.0 -m "Version submitted to journal"`. Hosting services such as GitHub integrate with [Zenodo](https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content) to give you a citable DOI.
- **Add a LICENSE** if the code is public. See <https://choosealicense.com/>.

## Contributing to others' projects

The standard workflow on GitHub is **fork → clone → branch → pull request**.

1. **Fork** the project on GitHub (creates your own copy).
2. **Clone** your fork and add the original as `upstream`:
   ```bash
   gh repo fork OWNER/PROJECT --clone     # does both steps below
   # or manually:
   git clone https://github.com/YOU/PROJECT.git
   git remote add upstream https://github.com/OWNER/PROJECT.git
   ```
3. **Branch** from an up-to-date `main`:
   ```bash
   git fetch upstream
   git switch -c fix-typo upstream/main
   ```
4. **Make your change**, run the project's tests, and commit. Read `CONTRIBUTING.md` first; most projects have conventions for style and tests.
5. **Push** to your fork and open a **pull request**: `git push -u origin fix-typo`, then `gh pr create` or use the web page.
6. **Respond to review.** Push more commits to the same branch; the PR updates automatically.

Tips:

- For anything beyond a trivial fix, **open an issue first** to check the maintainers want it.
- Keep PRs small and focused, and describe what and why.
- Be patient and polite; maintainers are often volunteers.

## Advanced

- **Merge conflicts** happen when two changes touch the same lines. Git marks them with `<<<<<<<`; edit the file to the desired result, `git add` it, and `git commit`. Your IDE has a merge tool.
- **Rebase** (`git rebase main`) replays your branch on top of newer commits for a linear history. Never rebase commits that others have pulled.
- **Stash** unfinished work: `git stash` / `git stash pop`.
- **Find the commit that broke something:** `git bisect`.
- **Pre-commit hooks** run checks (formatting, linting) before each commit; see [pre-commit](https://pre-commit.com/) and chapter 4.
- **Large files:** [Git LFS](https://git-lfs.com/) or [DVC](https://dvc.org/) for versioned data.
- **Git worktrees** let you check out several branches side by side (`git worktree add`).

## Resources

- [Pro Git book](https://git-scm.com/book) (free, official)
- [Git reference documentation](https://git-scm.com/docs)
- [GitHub Docs](https://docs.github.com/)
- [Software Carpentry: Version Control with Git](https://swcarpentry.github.io/git-novice/)
- [Open Source Guides: How to Contribute](https://opensource.guide/how-to-contribute/)
