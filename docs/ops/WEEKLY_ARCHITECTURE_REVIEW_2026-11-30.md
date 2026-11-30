# Weekly Architecture Review — 2026-11-30

**Issue:** ASP-1007
**Reviewer:** aspen (Architect)
**Routine fire:** 2026-11-30T16:14Z (local 2026-11-30 09:14 MST)
**Period:** 2026-10-12 → 2026-11-30 (delta vs the last review **on `origin/master`**, ASP-773)
**Tree reviewed:** `origin/master` `103ca5b` (`git ls-remote https://github.com/AbsolutionAI/AspenOS.git HEAD` matched local `HEAD`)
**SoR:** `docs/sor/MASTER_SPEC.md` (AspenGrove v4.0 — Three Organs)
**Fiscal posture:** unchanged. ASP $50 + BTH $50. Sim-only fleet. Wake-on-demand. Grok for architecture gates only. Grok Build stays terminated.

The weeklies between ASP-773 and this one did not land a review. ASP-800, ASP-818, ASP-841, ASP-872, and ASP-916 are `cancelled`. ASP-951 is `blocked` on `adapter_failed` with a workspace-ready comment and no verdict. This file covers that gap. Do not revive those issues.

---

## 1. Executive verdict

| Area | Health | Delta vs 2026-10-12 |
|------|--------|---------------------|
| Product triad (OS / Sentinel / aspen-dev) | **Green (locked)** | Unchanged |
| Platform ADRs 0001–0006 | **Green** | Hold |
| ADR-0007 / 0008 / 0009 | **Green (Accepted)** | Hold. No redesign |
| ADR-0010 C11 | **Green (retuned gate)** | CI smoke no longer uses an absolute 2ms wall. Overhead budget stays 2ms. Absolute ceiling is 5ms (ASP-807, PR 100). Not a rewrite |
| ADR-0011 sunset candidate | **Amber** | Still not filed. No consumer-share measurement |
| ADR-0012 operator-of-record | **Amber (Proposed)** | Steps 1–2 are on master (`7403cca`). Status stays Proposed. Binding check skips `light-cell` only. Do not Accept |
| ADR-0013 worktree isolation | **Green record / Green fail-closed** | Policy unchanged this wake. Worker `pin_owner_ok` still fail-closes. Paperclip ASP-736 is still `in_review`, not a reversal |
| Agent mesh | **Amber** | CHG-0029 encoding still matches the CE doc. Jo-only merge (2026-11-25) was not in the repo. Branch protection has no required review. That is not permission to merge |
| Fleet / swarm / RRM | **Green (sim)** | Hold |
| Act gate | **Green (sim)** | Unchanged. H-022 is not an authenticated principal |
| Sentinel anomaly (H-015) | **Green (fail-open)** | No new subject. ASP-780 hardening is backlog, PR 81 open. Not a deny path |
| LangGraph (ADR-0005) | **Green/Amber** | Hold |
| Memory (ADR-0006) | **Green** | T1 only. ASP-782 catalog loader is on master (PR 79). Not a new organ. No PG |
| Update integrity (F-014) | **Green (CI dep)** | Unchanged this period |
| Branch protection | **Green, narrower than memory** | Re-read this wake. HTTP 200. 10 contexts, `strict: true`, `enforce_admins: true`. `required_pull_request_reviews` is absent |
| H-024 assessment | **Green (on master)** | `docs/security/H-024-iec-62443-4-2-cell-assessment.md` is in `git ls-tree HEAD`. ASP-774 done. Not ADR-0012 acceptance |
| Packaging / physical cell | **Deferred** | ASP-418 / 435 / 383 stay blocked. ASP-650 done as a captain hold, not a bring-up |
| Nightly record | **Amber (stale citation)** | `NIGHTLY_LATEST.md` is still ASP-764 at `f179faf` and still says the ADR threshold is 2ms. `3674823` added a dated file, against the rolling-file rule. The smoke script on this SHA uses the ASP-807 gate |
| Register hygiene | **Amber** | Two open D1 sim-only PRs (83, 97). PR 59 still open after ASP-672 was cancelled. Do not merge them from here |

**Overall:** Decisions from 10-12 still hold, with two landed facts that are not new organs. The operator registry and the non-sim binding check implement Proposed ADR-0012 steps 1–2. They do not Accept it. The C11 smoke gate moved off an unstable absolute 2ms wall; the overhead budget did not. The open hole is the register: the rolling nightly still cites the old wall, and a handful of open PRs would put older text back.

---

## 2. ADR register

| ADR | Decision | Still valid? | Action |
|-----|----------|--------------|--------|
| ADR-0001 Packaging | Grove layers, MIT/Apache | Yes | Keep |
| ADR-0002 Swarm/RRM | propose_act only; no joint stream from C2 | Yes — hard | Keep sim-only |
| ADR-0003 Bus + G8 | Prefer `aspen.*`; dual-human authorize | Yes | Keep |
| ADR-0004 Light core | Kernel vs plugins | Yes | Gatekeeper stays monorepo shim until extract |
| ADR-0005 LangGraph | Cognitive plugin; Paperclip stays SoR | Yes | Hold |
| ADR-0006 Memory | T1 default; T2 optional | Yes | No PG under freeze |
| ADR-0007 Sentinel/C2 subjects | Additive `aspen.sentinel.*` / `aspen.authz.*` | Accepted | No new subject this period |
| ADR-0008 Classification | core / plugin / dev-only | Accepted | PR 59 is still the stalled rule-4 gate. ASP-672 is cancelled. Not a status flip |
| ADR-0009 Gatekeepers | No broad keys; P1+P2 accepted | Accepted | Packaging target remains plugin `aspen-gatekeeper` |
| ADR-0010 C11 | Spike sandbox | Yes | Smoke gate is overhead `< 2ms` plus absolute ceiling `< 5ms`. Do not retune again from a nightly |
| ADR-0011 (candidate) | Sunset dual-publish | **Not filed** | Still wait for consumer share or an external pilot |
| ADR-0012 OoR binding | NATS `human_id` is SoR; auth binding required before non-sim arm | **Proposed** | **Do not Accept.** Steps 1–2 landed. No physical path |
| ADR-0013 Worktree isolation | Per-issue `git_worktree`; Hermes `.worktrees/hermes-*` does not count | **Accepted, on master** | Do not re-accept |

### ADR-0012 evidence (this review)

Status line on this SHA still says Proposed. `17db1bc` (ASP-774) added the IEC assessment file only. It did not flip the status. The commit message overclaims an "ADR-0012 update."

On master at `7403cca`:

- `src/python/services/operator_registry.py` — local JSON registry. Default path `/var/lib/aspen/operator-registry.json`. Enrollment CLI `scripts/operator-registry.py`.
- `src/python/gatekeeper/minimal_shim.py` `_check_operator_binding` — `profile == "light-cell"` returns valid (free strings). Any other profile fail-closes if the id is missing, inactive, or the registry cannot load.
- `authorize_gate_request` defaults a missing proposal profile to `light-cell`.

That is step 1 and step 2 of the ADR's own out-of-scope list. It is not acceptance. Acceptance still requires this review or an explicit human accept, and the trigger is still a non-sim arm. This review does not accept it.

The skip is the string `light-cell`, not "any sim profile." A differently named sim profile would fail closed. That is the safe direction. Do not widen the skip this week.

Steps 3–6 (authorize-subject ACLs, HMI session resolve, Matrix bot, G9 checklist row) stay unbuilt. Do not file them while the cell is sim-only.

### ADR-0010 evidence (this review)

ASP-807 is `done`. PR 100 is `103ca5b`, which is `origin/master`. `scripts/bench-sandbox.sh` fails the smoke gate unless both hold:

1. `c11_internal p50 - py_exec p50 < 2ms` (the ADR overhead budget; measured ~0.35ms on the cited runners)
2. `c11_internal p50 < 5ms` absolute ceiling

The July absolute `< 2ms` line remains the spike success criterion in the ADR body. It is not the required CI check. Host nightly numbers were not the source of the ceiling. Do not retune the ceiling from `NIGHTLY_LATEST.md`.

### ADR-0013 evidence (this review)

Live `GET /api/projects/2f2b9b10-cfc4-423a-8d6f-ea8e54303b7f` `executionWorkspacePolicy` is unchanged from ASP-773:

- `enabled: true`
- `defaultMode: isolated_workspace`
- `allowIssueOverride: false`
- `workspaceStrategy.type: git_worktree`
- `baseRef: master`
- `branchTemplate: {{issue.identifier}}-{{slug}}`
- `worktreeParentDir: .paperclip/worktrees`

Not re-applied.

`/home/tech/aspen-dev/scripts/paperclip-aider-worker.py` still has `pin_owner_ok` and `QA_ABORT` on a missing pin, a foreign `sourceIssueId`, and a named SHA that is not an ancestor of `HEAD`. That file is outside this repo. This review did not edit it.

ASP-736 is `in_review`, unassigned, `blockedBy` empty. The 2026-10-11 comment records the worker tests. Paperclip status lag is not a false PASS. Do not close ASP-736 from this review. Do not file a second isolation ADR.

---

## 3. Module boundaries

```
aspen-dev (Paperclip/Hermes)     org, budgets, CE, personas
        │ issues / heartbeats only
        ▼
AspenOS product surface
  ├── core: agent loop, policy, envelopes, health, bus interfaces
  ├── safety: src/python/safety/estop_watchdog.py   ← outside the agent loop
  ├── plugins: swarm-manager, edge-rrm, langgraph-worker, memory,
  │            dashboard/Sentinel, gatekeeper shim (+ vault_gate), tool-anomaly
  └── drivers: MQTT / OPC-UA / ROS2 (last mile)
        ▼
Hardware / sim (ASPEN_SIM=1 · plant-range sim_only until G9)
```

**Boundary violations this period:** none that change the grove.

**Placement, reconfirmed:**

- Operator registry is a service module under `src/python/services/`. It is not a fourth organ and not a Paperclip identity. Default state path `/var/lib/aspen/operator-registry.json` sits beside the overview's `/var/lib/starship` root. That is an install-path inconsistency, owned in spirit by ASP-733, not a new product. Do not unify paths from this review.
- Binding check sits in the gatekeeper shim, on authorize, and only refuses non-`light-cell` profiles. It does not sit on estop. It does not issue authorize caps to agents.
- Tool-anomaly consumer stays fail-open. `action_required` is investigate. ASP-780 / PR 81 is hardening before service enablement. Do not enable it from here.
- H-022 vault gate stays on physical cell acts only. Estop stays on the plain dual-human path.
- H-023 watchdog stays outside the agent loop.
- Gatekeeper packaging target remains plugin `aspen-gatekeeper`. Not a second core binary.
- ASP-782 catalog MemoryStore loader is a read-back for holographic. T1. Not a new organ.
- ASP-954 sweep edits (`agent_daemon`, dashboard server, tools, tests) are hygiene. Not a boundary move.
- H-024 assessment is a document on master. Not a live cell approval.

**Sticky risk (unchanged):** `src/python/services` can shadow root `services/`. Do not "fix" that inside a safety ticket.

---

## 4. Agent-mesh and bus contracts

| Contract | Canonical | Status |
|----------|-----------|--------|
| Execution workspace | Paperclip `isolated_workspace` + `git_worktree` | **Live.** Unchanged this wake. Hermes session worktrees do not satisfy ADR-0013 |
| QA evidence | Pin `sourceIssueId` is the issue or its parent; named SHA is an ancestor of `HEAD` | **Live in the worker.** ASP-736 Paperclip status is `in_review`. The guard is not gone |
| QA handoff | One QA-gate child, parent `blocked` on that child | **Live in `docs/COMPOUND_ENGINEERING.md` (CHG-0029).** Auditor does not set the gate `done` |
| Merge | Only Jo squash-merges | **Standing rule 2026-11-25.** Not previously in the CE doc. This review mirrors it. An agent does not merge |
| Control-plane URL | Bound listen address | **Live this run.** `PAPERCLIP_API_URL` = `http://100.78.55.13:3100`. Do not reorder the allowlist. Do not set `server.bind=lan` |
| Branch protection | 10 required checks, `strict`, `enforce_admins` | **Live this wake.** Contexts: lint, security-devonly-isolation, verify-package-signature, security-model-digests, python-test-suite, security-nats-tls, smoke, build-go, build-rust, build-c11. No required approving review. That absence is not a merge grant |
| Fleet register/HB/ops | `aspen.fleet.*` | Monorepo still dual-publishes legacy. Sunset not ready |
| Missions | `aspen.fleet.mission.*` | Unchanged |
| Edge propose / authorize / command | `aspen.edge.<node>.*` | Unchanged |
| Safety estop / clear | `aspen.safety.*` | Dual clear. Watchdog is a second latch |
| Authz | `aspen.authz.*` | Gatekeeper P1+P2. Vault row is additional for physical acts only. OoR binding is an extra refuse on non-`light-cell` profiles |
| Sentinel | `aspen.sentinel.*` | Additive finding subject stays fail-open |
| LangGraph | `aspen.worker.langgraph.*` | propose_act out only |
| Cross-plant ACL | edge → alpha denied | Hold |
| NATS transport | TLS in cell firstboot templates | Templates on master. Live rotate on bt-asp-srv stays frozen |

**Mesh roster (this wake):** Grok Build absent. Auditor, Runtime, and Compliance are `paused` (`pauseReason=manual`). Do not resume them. Aider idle. OpenCode `running` — do not invoke. This run is the aspen heartbeat for ASP-1007. Summarizer / Reflection Coach stay unapproved.

Parallel routines are allowed. Same-issue double-invoke is still a checkout bug. Do not remove the ASP-659 flock.

---

## 5. Pending design decisions

| # | Decision | Recommendation | Urgency |
|---|----------|----------------|---------|
| D1 | Accept ADR-0012? | **No.** Steps 1–2 are software. No non-sim arm. No human accept | High only before G9 |
| D2 | File ADR-0011? | **No.** No new consumer-share data | Low |
| D3 | Re-accept ADR-0013? | **No.** Record, policy, and worker guard already match | Closed as a design question |
| D4 | Retune C11 again? | **No.** ASP-807 already moved the CI gate. Do not chase host nightly p50 | Closed as a design question |
| D5 | Live GPIO / physical arm / NATS rotate? | **No.** ASP-418 and siblings stay blocked | Deferred |
| D6 | Treat ASP-736 `in_review` as an open pin hole? | **No.** The worker still fail-closes. Do not close the issue from this review either | Hold |
| D7 | Treat the 2026-10-04 ASP-733 PASS as evidence? | **No.** Still void. ASP-733 is `blocked`. ASP-769 owns the re-QA and is `blocked` | Hold |
| D8 | Touch branch protection? | **No.** It is live. Missing review requirement is not an edit request | Closed as a design question |
| D9 | Merge PR 83 or 97 from this review? | **No.** Both are D1 sim-only profiles. ASP-796 already owns that path | Hold |
| D10 | New ADR for the operator registry? | **No.** It is ADR-0012 step 1, still Proposed | Closed |
| D11 | Agent-merge because reviews are absent? | **No.** Jo-only merge is the rule. Branch protection is not permission | Closed as a design question |

---

## 6. Open issue map (architecture-relevant)

| Cluster | Issues | Disposition |
|---------|--------|-------------|
| This review | **ASP-1007** | Docs this heartbeat. Not done until the file is on `origin/master` |
| Prior landed review | ASP-773 | Done. File is on master (PR 78, `edbc440`). Verdict holds, with the two facts above |
| Failed gap | ASP-951 `blocked`; ASP-800/818/841/872/916 `cancelled` | Superseded by this review. Cancel ASP-951. Do not revive |
| H-024 land | ASP-774 done | File is on master. Do not re-open |
| C11 gate | ASP-807 done, PR 100 on master | Recorded. Do not retune again |
| Host paths | **ASP-733** blocked on **ASP-769** | PR 61 still open. Not a new architecture ticket |
| Empty-blocker resolver | ASP-725 todo | Server change. Do not start from this review |
| QA pin status | ASP-736 `in_review`, unassigned | Worker guard holds. Do not close from here |
| Rule-4 classification gate | ASP-672 `cancelled`; PR 59 open | Stalled execution of an accepted ADR. Do not merge. Do not GitHub-close from here |
| D1 sim-only software | ASP-796 `todo`; PRs 83 and 97 open | Already owned. Do not file a third |
| Anomaly hardening | ASP-780 backlog; PR 81 open | Not a deny path. Do not enable |
| Physical / host | ASP-418/435/383 blocked | Not this review |
| Nightly record | ASP-958 landed a dated file; rolling `NIGHTLY_LATEST.md` is still 2026-10-11 | Next nightly owns the rolling file. Do not forge a nightly result here |

---

## 7. Doc hygiene this heartbeat

1. This file.
2. `docs/plans/ASP-1007.md`.
3. `docs/architecture/overview.md` last-review pointer, OoR bullet, C11 note.
4. ADR index: 0012 stays Proposed and names steps 1–2; 0010 notes the smoke-gate retune; weekly pointer moves.
5. ADR-0012 reconfirmation line and follow-up marks for steps 1–2. No status flip.
6. `docs/COMPOUND_ENGINEERING.md` — Jo-only merge mirror. Not a new policy.
7. Do not Accept ADR-0012. Do not file ADR-0011. Do not PATCH execution workspace policy. Do not edit branch protection. Do not edit the worker script. Do not rewrite `NIGHTLY_LATEST.md`.

### PRs left open on purpose

| PR | Why it must not merge from this review |
|----|----------------------------------------|
| 83, 97 | Duplicate D1 sim-only profiles. ASP-796 owns the path |
| 96, 85 | Biweekly threat-model refreshes on their own blocked/in_review issues |
| 88 | F-017 fingerprint. ASP-804 is `in_review`. Not this review |
| 81 | Anomaly hardening before enablement |
| 61 | ASP-733 host paths. ASP-769 owns re-QA |
| 59 | Rule-4 gate. Parent sweep cancelled. Stale until rebased and QA'd |
| 51, 36, 29, 18, 82 | Learning doc or older security/packaging branches. Not line-reviewed. Do not merge |

PRs 40, 50, 64, and 66 are not in the open list. The 10-12 "do not merge" hold on those four is spent. Do not reopen them.

This review does not GitHub-close any PR. Jo did not authorize that write.

---

## 8. Follow-ups

1. No new architecture ticket.
2. Cancel ASP-951 as superseded by ASP-1007. Point the comment at this review's PR. Do not land ASP-951's empty branch.
3. Existing owners stay: ASP-796 (D1 sim-only), ASP-769 (ASP-733 re-QA), ASP-725 (empty-blocker resolver), ASP-780 (anomaly hardening), ASP-418 (physical cell). Do not wake them from this review.
4. The next nightly updates `NIGHTLY_LATEST.md`. It must cite the ASP-807 gate, not the absolute 2ms wall. That is the nightly's job. This review does not forge that file.

---

## 9. Freeze-aware next week

**Do**

- Land this review on `origin/master` by Jo squash-merge. Not by an agent.
- Keep dual-human, vault-on-physical-only, H-018, fleet ACL, the nightly flock, and the QA pin fail-closed.
- Treat ADR-0012 as Proposed until a non-sim arm and an explicit accept.
- Treat a QA PASS as void when `sourceIssueId` is neither the issue nor its parent.
- Treat Auditor `done` on a QA gate as a contract break (CHG-0029).
- Treat an agent merge as a contract break even when branch protection does not require a review.

**Don't**

- Physical arm, live `aa-enforce`, SSH/UFW apply, NATS rotate, or a new credential domain.
- Accept ADR-0012 or file ADR-0011.
- Retune the C11 ceiling again.
- Delete dual-publish.
- Approve Summarizer. Revive Reflection Coach. Wake Grok Build. Resume paused Auditor. Unarchive ABSA or Content. Wake ABS.
- Merge PR 59, 61, 81, 83, or 97 from an architecture heartbeat.
- Set GitHub branch protection from an agent heartbeat.
- Invoke OpenCode, Aider, or Auditor from this review.
- GitHub-close superseded PRs without an explicit Jo write.

---

## 10. Sign-off

Architecture is coherent. The 10-12 decisions hold. Two implementations landed inside existing ADRs: a Proposed operator registry, and a CI gate that measures overhead instead of an unstable absolute wall. Neither is a new organ. Neither is an accept.

The register is behind the tree in two places: the rolling nightly still quotes a 2ms absolute wall, and Jo-only merge was a standing rule the CE doc did not state. This review fixes the second. The first belongs to the next nightly.

**Next weekly:** ~2026-12-07. Confirm this file is on `origin/master`. Confirm ADR-0012 is still Proposed. Confirm no agent merged a PR. Confirm `NIGHTLY_LATEST.md` no longer cites the absolute 2ms wall as the live smoke gate.
