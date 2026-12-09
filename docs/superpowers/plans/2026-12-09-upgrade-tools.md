# Upgrade Tooling (ty 1.x) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bump all project tooling to the newest versions inside the 7-day cooldown, with ty moving to 1.0.0.

**Architecture:** Config-only changes: exact pins in `pyproject.toml`, frozen prek hooks, nix flake and GitHub Actions lock. Use `tox` to check the result.

**Tech Stack:** uv, prek, tox (tox-uv), nix, gh-actions-lock.

**Spec:** `docs/superpowers/specs/2026-12-09-upgrade-tools-design.md`

## Global Constraints

- Cooldown cutoff: 2026-12-02T08:05Z. Don't take any release published after it.
- Target versions: ty 1.0.0, ruff 0.17.6, commitizen 4.20.1, zizmor 1.33.1, prek 0.6.0, zensical 0.1.4, uv / uv_build 0.13.12 (`uv_build>=0.13.12,<0.14`), gh-actions-lock v0.5.1.
- pytest, pytest-cov, pytest-mock and freezegun stay as they are.
- Use `uv`, never `pip`.
- Fix new ty diagnostics in code. Don't silence them with ignores.

## Review Focus

- `prek update --freeze` may pick a hook tag that doesn't match the pinned dep version. Check that each `# frozen:` comment matches the table.
- `uv lock --upgrade` must not pull anything after the cutoff (`exclude-newer`). Check the `uv.lock` diff for unexpected major bumps.
- ty 1.x may rename or remove config/rule names. Running `ty check` with no warnings about unknown rules is the check.
- `nix flake update` must keep `uv` in nixpkgs at 0.13.x, the same series as `uv_build`.

---

### Task 1: Python deps and prek hooks

**Files:**
- Modify: `pyproject.toml` (build-system `requires`, dependency-group pins)
- Modify: `prek.toml` (hook revs, via `prek update --freeze`)
- Modify: `uv.lock`
- Modify: `src/`, `tests/`, only if ty 1.0.0 reports new diagnostics

- [ ] **Step 1:** Set the pins in `pyproject.toml`: `uv_build>=0.13.12,<0.14`, `zensical==0.1.4`, `ruff==0.17.6`, `prek==0.6.0`, `commitizen==4.20.1`, `zizmor==1.33.1`, `ty==1.0.0`.
- [ ] **Step 2:** Run `uv lock --upgrade`. Expected: resolves with no errors, and `ty 1.0.0` appears in `uv.lock`.
- [ ] **Step 3:** Run `uv run prek update --freeze`. Expected `prek.toml` frozen comments: ruff v0.17.6, uv 0.13.12, zizmor v1.33.1, commitizen v4.20.1, ty v1.0.0. If any differ, set that rev by hand to the commit SHA of the target tag (`git ls-remote <repo> refs/tags/<tag>`).
- [ ] **Step 4:** Run `uv run ty check`. Expected: `All checks passed!`. Otherwise fix the reported issues in code and run it again.
- [ ] **Step 5:** Run `tox`. Expected: all envs pass (py314 with 100% coverage, lint, security, typing). commit-msg may fail only because of local `origin/main` state, so look into it before assuming that.
- [ ] **Step 6:** Run `uv run prek run --all-files`. Expected: all hooks pass.
- [ ] **Step 7:** Commit: `git add pyproject.toml prek.toml uv.lock src tests && git commit -m "chore(deps): upgrade python tooling, ty 1.0.0"`

### Task 2: Nix flake and GitHub Actions lock

**Files:**
- Modify: `flake.nix` (gh-actions-lock pin, in two places in the shellHook: `grep` pattern and `--pin`)
- Modify: `flake.lock`
- Modify: `.github/workflows/actions.lock`, `.github/workflows/*.yml`, if `gh actions-lock` changes them

- [ ] **Step 1:** In `flake.nix`, change `v0.4.1` to `v0.5.1` in both places.
- [ ] **Step 2:** Run `nix flake update`. Expected: `flake.lock` nixpkgs rev updated.
- [ ] **Step 3:** Run `nix develop --command bash -c 'uv --version && gh extension list | grep actions-lock'`. Expected: uv 0.13.x and gh-actions-lock v0.5.1.
- [ ] **Step 4:** Run `gh actions-lock`. Expected: completes, and the lock or workflow diff is limited to action versions.
- [ ] **Step 5:** Run `uv run zizmor . --persona auditor`. Expected: no findings.
- [ ] **Step 6:** Commit: `git add flake.nix flake.lock .github && git commit -m "chore(deps): update nix flake and actions lock"`
