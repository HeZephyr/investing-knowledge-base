# Ruff CI Compatibility Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Restore deterministic CI lint behavior after Ruff 0.16.0 introduced diagnostics that the unchanged repository does not yet satisfy.

**Architecture:** Keep application and test code unchanged. Bound the development-only Ruff dependency to the verified 0.15 series, prove the version boundary with red/green lint runs, then validate every protected-branch contract before merging through Issue #50.

**Tech Stack:** Python 3.11/3.12, Ruff, pytest, MkDocs, GitHub Actions

---

### Task 1: Prove the dependency-version regression

**Files:**
- Inspect: `pyproject.toml`
- Inspect: `.github/workflows/ci.yml`

- [ ] **Step 1: Run Ruff 0.16.0 against the unchanged tree**

Run:

```bash
python -m pip install --quiet "ruff==0.16.0"
ruff check src tests
```

Expected: FAIL with 81 diagnostics, including `UP035` and `I001`.

- [ ] **Step 2: Run Ruff 0.15.22 against the unchanged tree**

Run:

```bash
python -m pip install --quiet "ruff==0.15.22"
ruff check src tests
```

Expected: PASS.

### Task 2: Bound the verified Ruff minor series

**Files:**
- Modify: `pyproject.toml`

- [ ] **Step 1: Replace the unbounded dependency**

Change:

```toml
dev = ["pytest>=8", "pytest-cov>=5", "ruff>=0.6"]
```

to:

```toml
dev = ["pytest>=8", "pytest-cov>=5", "ruff>=0.15.22,<0.16"]
```

- [ ] **Step 2: Install the project development dependencies**

Run:

```bash
python -m pip install -e ".[dev]"
ruff --version
```

Expected: Ruff resolves to a version greater than or equal to 0.15.22 and less
than 0.16.

- [ ] **Step 3: Verify the lint contract**

Run:

```bash
ruff check src tests
ruff format --check src tests
```

Expected: both commands PASS.

### Task 3: Validate protected-branch contracts

**Files:**
- Verify: `src/`
- Verify: `tests/`
- Verify: `raw/`
- Verify: `wiki/`
- Verify: `site/`

- [ ] **Step 1: Run tests**

Run:

```bash
pytest -q
```

Expected: PASS.

- [ ] **Step 2: Run knowledge and publication audits**

Run:

```bash
python -m investkb.cli sources audit raw
python -m investkb.cli wiki lint
python -m investkb.cli coverage validate
python -m investkb.publication
```

Expected: all commands PASS.

- [ ] **Step 3: Run derived-output and site checks**

Run:

```bash
python -m investkb.cli demo backtest --offline
test -s output/reports/demo/report.md
test -s output/reports/demo/equity.png
python -m investkb.site
mkdocs build --strict
```

Expected: all commands PASS and both offline report artifacts are non-empty.

### Task 4: Publish and merge the fix

**Files:**
- Commit: `pyproject.toml`
- Commit: `docs/superpowers/specs/2026-07-25-ruff-ci-compatibility-design.md`
- Commit: `docs/superpowers/plans/2026-07-25-ruff-ci-compatibility.md`

- [ ] **Step 1: Commit the scoped change**

Run:

```bash
git add pyproject.toml docs/superpowers/specs/2026-07-25-ruff-ci-compatibility-design.md docs/superpowers/plans/2026-07-25-ruff-ci-compatibility.md
git commit -m "fix: stabilize Ruff CI compatibility"
```

Expected: one commit authored by `HeZephyr <unique.hzf@gmail.com>`.

- [ ] **Step 2: Push and open the pull request**

Run:

```bash
git push -u origin codex/ci-ruff-compat
gh pr create --base main --head codex/ci-ruff-compat --title "fix: stabilize Ruff CI compatibility" --body "Closes #50"
```

Expected: a pull request linked to Issue #50.

- [ ] **Step 3: Merge only after every required check passes**

Run:

```bash
gh pr checks --watch
gh pr merge --squash --delete-branch
```

Expected: the pull request merges and the remote temporary branch is deleted.

- [ ] **Step 4: Remove the local worktree and branch**

Run from the primary worktree:

```bash
git worktree remove /Users/zephyr/mycode/investing-knowledge-base-ci-ruff
git branch -D codex/ci-ruff-compat
git pull --ff-only
```

Expected: local and remote repositories retain only `main`.
