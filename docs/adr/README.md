# Architecture Decision Records (ADRs)

Aspen OS / AspenGrove architecture decisions. Prefer short, statused markdown in this directory.

**Naming**

| Pattern | Use |
|---------|-----|
| `ADR-NNNN-kebab-title.md` | Canonical grove / product ADRs (preferred) |
| `NNNN-kebab-title.md` | Legacy Starship-era ADRs (retained) |

**Statuses:** Proposed · Accepted · Superseded · Deprecated

## Index

| ID | Title | Status | Notes |
|----|-------|--------|-------|
| [ADR-0001](./ADR-0001-aspen-grove-packaging.md) | Aspen Grove GitHub packaging | Accepted | Package mesh / licenses |
| [ADR-0002](./ADR-0002-swarm-rrm-boundaries.md) | Swarm manager vs Edge RRM vs micro-agents | Accepted | Fleet layering |
| [ADR-0003](./ADR-0003-fleet-edge-safety-contracts.md) | Fleet / edge safety contracts | Accepted | Bus + arm/e-stop + G8 authz |
| [ADR-0004](./ADR-0004-light-core-plugins.md) | Light core + plugins | Accepted | Optional deps |
| [ADR-0005](./ADR-0005-langgraph-execution-plugin.md) | LangGraph as execution plugin | Accepted | Paperclip remains org SoR |
| [ADR-0006](./ADR-0006-memory-store-tiering.md) | Tiered memory store (LanceDB vs PG+AGE) | **Accepted** | BEL-154 + Master Spec §3.1 — accepted ASP-426 |
| [ADR-0007](./ADR-0007-nats-subject-contracts-sentinel-c2.md) | NATS subject contracts for Sentinel + C2 | **Accepted** | BEL-196 — ASP-530/563; ASP-627: contracts mirror + overview producer closed |
| [ADR-0008](./ADR-0008-package-classification-core-plugin-devonly.md) | AspenGrove package classification (core/plugin/dev-only) | **Accepted** | BEL-195 — ASP-530/563; H-019 CI gate done (ASP-567/574) |
| [ADR-0009](./ADR-0009-capability-based-gatekeepers.md) | Capability-based gatekeepers (no broad API keys) | **Accepted (design + P1 + P2)** | BEL-215 — ASP-540 P1; ASP-564 P2; ASP-627 accept; packaging placement residual |
| [ADR-0010](./0001-c11-agent-runtime.md) | C11 agent runtime (legacy file `0001-…`) | Accepted | Logical **0010**; file keeps historic name. CI smoke gate retuned ASP-807: overhead `< 2ms` and absolute ceiling `< 5ms`. Do not retune again from a nightly |
| [ADR-0012](./ADR-0012-operator-of-record-binding.md) | Authenticated operator-of-record binding for DualHumanGate | **Proposed** | ASP-534 / ASP-530 — NATS `human_id` SoR; before G9+ non-sim arm; **not** accepted ASP-627, ASP-739, ASP-773, or ASP-1007. Steps 1–2 landed (`7403cca`). TLS templates and the registry do not Accept this ADR |
| [ADR-0013](./ADR-0013-execution-workspace-isolation.md) | Per-issue git worktree execution workspaces | **Accepted** | ASP-661 / BEL-316 — policy live (PR 45). Worker fail-closes a cross-issue pin (ASP-736, 2026-10-11). Checkout still does not refresh a stale pin |

### Open candidates (not yet filed)

| ID | Topic | Trigger |
|----|-------|---------|
| ADR-0011 | Sunset dual-publish (`starship.*`/`agnetic.*` → `aspen.*` only) | >50% consumers on `aspen.*` or first external plant pilot |

## Related docs

- Product SoR: `docs/sor/MASTER_SPEC.md` (§3.1 Data & Memory)
- Act gate contract (H-016/G8): `docs/security/ACT_GATE_CONTRACT.md`
- Fleet subject inventory: `docs/ops/FLEET_SUBJECT_PUBLISHERS.md`
- Memory design: `docs/architecture/MEMORY_LAYER.md` (BEL-154)
- ABS path ownership: `docs/ops/ABS_MIRROR_ROUTING.md`
- Weekly reviews: `docs/ops/WEEKLY_ARCHITECTURE_REVIEW_*.md` (latest on this branch: 2026-11-30 / ASP-1007)

## How to add an ADR

1. Copy the shape of `ADR-0006-memory-store-tiering.md` (Context → Decision → Consequences → Alternatives).
2. Use the next free `ADR-NNNN` number.
3. Add a row to this index in the same PR.
4. Link parent Paperclip / Linear IDs in the Status block.
5. Do not mark **Accepted** without architecture review (ASP Weekly Architecture Review or explicit human accept).
6. After acceptance, **merge the status flip to `origin/master` in the same cycle** — orphan hermes commits caused 0007–0009 to reappear as Proposed (ASP-563 finding).
