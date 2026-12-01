# Nightly latest

- Timestamp (UTC): 2026-12-01T21:00:26Z
- Git SHA: 103ca5b41a30796f0622c043b3126b42cbf57d0d
- Verdict: PASS
- check-nightly: 160/160
- Deviations: none failing. Script counter is 160 passed / 0 failed; the baseline table still says 159 checks (ASP-807 retired the C11 absolute-2ms miss). Python suite 576 passed, 0 failed, 0 skipped versus baseline 500 passed / 4 skipped — benign growth, same optional-deps present on this host so the four historical skips did not fire. A first invocation under the heartbeat PATH (Hermes venv `python3`, no pytest/PyYAML) and `TMPDIR` under `~/.hermes` false-failed 11 then 1; official re-run used `/usr/bin/python3` 3.14.4 and `TMPDIR=/tmp`.
- Issue: ASP-553

Run from the ASP-553 execution worktree at `origin/master` (103ca5b, `fix(ci): retune C11 p50 smoke gate from runner measurements (ASP-807) (#100)`). Worktree clean at checkout. Toolchain: go1.26.8, rustc 1.93.1, gcc 15.2.0 + libseccomp, system Python 3.14.4, pytest 9.1.1, nats-server v2.14.5. Per-suite: `make iso-smoke` 32 passed / 0 failed; smoke section inside check-nightly exit 0 (isolated recount on the same SHA: 62 passed, 0 failed, C11 overhead 0.410 ms, absolute p50 3.188 ms, both under the ASP-807 gates). Static inventory matched baseline: 16 systemd unit files (8+8), 8 cgroup drop-in dirs per tree, `debian/DEBIAN/` control/postinst/postrm/prerm, VERSION 2.2.0 == control 2.2.0, `scripts/update.sh` executable, 6 Windows packaging artifacts. Lock was free. Official exit code 0 is a real pass, not exit-75 contention. Full ISO image build remains SKIP (Option B, `ISO_BUILDER.md`); the script's deb package check passed. Overwritten in place — do not add `docs/ops/nightly-results-*.md`.
