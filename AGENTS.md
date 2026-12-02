# AGENTS.md — AspenOS (Starship OS)

Instructions for any coding agent or human working in this repo. Keep it short; details live in `README.md` and `docs/`.

## Before you claim done

1. Run `make verify` (ruff lint + format check + pytest `tests/` + `make smoke`).
   Quick loop without go/gcc/nats: `make verify-fast`.
2. Paste the actual result. If you could not run it, say so; do not say "should pass".
3. Add or update a test for any behavior change.

Local setup: `pip install ruff pytest pytest-asyncio pyyaml pre-commit && pre-commit install`.
`make smoke` also needs go 1.22, gcc, libseccomp-dev, pkg-config, nats-server.

## Layout

- `agents/` agent daemons and fleet policy (Python)
- `dashboard/` web C2 dashboard (Python + vanilla JS)
- `services/` fleet and supporting services (Python)
- `starshipctl/` CLI (Go/Cobra)
- `agent/` StarAgent telemetry (Rust)
- `src/c/` C11 sandbox, policyexec, starshipd, heald
- `nats/`, `config/`, `systemd/` bus, profiles, units
- `scripts/` smoke and security gates (`check-*.sh`, `smoke-test.sh`)
- `tests/` pytest suite; `docs/`, `runbooks/` documentation
- `archive/`, `third_party/`, `runs/` not live code: do not edit

## Hard rules

- No secrets in the repo, logs, PRs or comments: no tokens, keys, creds, `.env` contents. Use env vars.
- Merge is Jo-only and squash-only. Never merge, enable auto-merge, approve your own PR or use admin bypass.
- Never touch branch protection, required checks or their names. Never weaken a gate (no `|| true`, `continue-on-error`, skipped or deleted tests to get green).
- Never push to `master`. Work on a branch and open a PR (draft unless told otherwise).
- Keep diffs small and scoped to one issue. No drive-by refactors.
- Licensing, partner and legal text is Absolution-owned: do not change it without Jo's yes. Nothing goes upstream without Jo's yes.
- Do not name Ashcatek clients in code, docs or PRs.

## CI

`.github/workflows/ci.yml` jobs are required checks (lint, python-test-suite, smoke, security-*, verify-package-signature, build-*). Do not rename them. `lint` and `python-test-suite` call the same `make` targets as `make verify`.

## Notes

`CLAUDE.md` is superseded by this file (it describes v2.2.0). Prefer the code and `README.md` over it.
