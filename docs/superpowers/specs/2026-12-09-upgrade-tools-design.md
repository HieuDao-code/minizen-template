# Upgrade tooling (ty 1.x) — short design

**Intent:** Bring all project tooling up to date, in particular move ty from 0.0.99 to >= 1.0.0.

**Constraint:** Respect the repo's 7-day supply-chain cooldown (`exclude-newer = "1 week"` in
`pyproject.toml`, `cooldown_days = 7` in `prek.toml`). Cutoff at time of writing: 2026-12-02T08:05Z.

**Non-goals:** Changing the cooldown policy, adding/removing tools, unrelated refactors.

## Approaches

1. **Within cooldown (chosen):** newest release of each tool published before the cutoff. ty lands on 1.0.0.
2. **Latest, bypass cooldown once:** ty 1.3.0 etc. Rejected: defeats the cooldown protection the repo adopted deliberately.

## Target versions

| Tool | From | To |
|---|---|---|
| ty (dep + prek hook) | 0.0.99 | 1.0.0 |
| ruff (dep + prek hook) | 0.17.4 | 0.17.6 |
| commitizen (dep + prek hook) | 4.19.3 | 4.20.1 |
| zizmor (dep + prek hook) | 1.32.0 | 1.33.1 |
| prek | 0.5.10 | 0.6.0 |
| zensical | 0.1.0 | 0.1.4 |
| uv prek hook / uv_build | 0.13.7 | 0.13.12 (`uv_build>=0.13.12,<0.14`) |
| gh-actions-lock (flake.nix) | v0.4.1 | v0.5.1 |
| pytest, pytest-cov, pytest-mock, freezegun | — | unchanged (already latest) |

## How

- Edit exact pins in `pyproject.toml` (`uv lock --upgrade` does not move `==` pins) and the `uv_build` range.
- Bump gh-actions-lock pin in `flake.nix` shellHook.
- Run the `just update` steps: `uv lock --upgrade`, `prek update --freeze` (honours cooldown), `gh actions-lock`, `nix flake update`.
- Verify prek froze hooks to the versions above; fix up by hand if not.
- Run `tox` (tests, lint, security, typing). Fix any new ty 1.x diagnostics in code rather than suppressing them.

**Left to the builder:** handling of ty 1.x config/rule changes if any; GitHub Actions versions resolved by `gh actions-lock`.
