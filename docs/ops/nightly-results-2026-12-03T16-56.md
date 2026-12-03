# Nightly Check Results — 2026-12-03T16:56 UTC

**Run ID:** ASP-1018
**Runbook:** `docs/ops/NIGHTLY_PACKAGING_DEPLOY_CHECK.md`
**Workspace:** `/home/tech/projects/aspen-dev/repos/aspen-os` @ `103ca5b` (origin/master)

## Verdict: PASS (160/160, no failures)

## Suite Results

| Check | Result | vs Baseline |
|---|---|---|
| `scripts/check-nightly.sh` | **160 passed, 0 failed** (23 sections) | +2 vs 2026-11-24 |
| Python suite (section 13) | **576 passed, 0 failures** | +3 vs 2026-11-24 |

`check-nightly.sh` exit code `0`, elapsed ~238s.

## Notable Changes from Baseline

1. **C11 p50 deviation resolved** — commit `103ca5b` retuned the smoke gate from runner
   measurements. The known hardware-dependent failure no longer appears.
2. **Python test suite** grew from 573 to 576 tests since the last baseline.
3. **Clean sweep** — all 160 checks pass for the first time since the C11 gate was introduced.
   No known failures, no deviations.

## Static Inventory

| Item | Observed | Baseline | Status |
|---|---|---|---|
| systemd unit files | 9 in `systemd/` | 9 | Match |
| Debian metadata | `control`, `postinst`, `postrm`, `prerm` all present | 4/4 | Match |
| `VERSION` vs control | 2.2.0 vs 2.2.0 | consistent | Match |
| Shell syntax coverage | 44 scripts, 0 `bash -n` failures | 44 | Match |
| Windows packaging | 6/6 | 6/6 | Match |
| ISO / deb build | SKIP by design (Option B) | SKIP | Match |

## Duration

- `scripts/check-nightly.sh`: ~238 s
- Full sweep: ~238 s