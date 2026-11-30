# Aspen OS / Starship monorepo — Architecture Overview

**Canonical product SoR:** [`docs/sor/MASTER_SPEC.md`](../sor/MASTER_SPEC.md) (AspenGrove v4.0 — Three Organs).  
**ADRs:** [`docs/adr/README.md`](../adr/README.md)  
**Last architecture review:** [`docs/ops/WEEKLY_ARCHITECTURE_REVIEW_2026-11-30.md`](../ops/WEEKLY_ARCHITECTURE_REVIEW_2026-11-30.md) (ASP-1007)

This monorepo is the **AspenOS / Starship Alpha** implementation tree. Product boundaries:

| Organ | Role |
|-------|------|
| **AspenOS** | Agentic OS / plant & edge control plane |
| **Aspen Sentinel** | HITL C2 / audit / fleet awareness (dashboard evolution) |
| **aspen-dev** | Paperclip companies + Hermes personas + CE (not a plant scheduler) |

## High-level stack

```
Operator:     Aspen Sentinel / dashboard · starshipctl · OpenCode · Paperclip board
     │
Org mesh:     Paperclip + Hermes (aspen-dev) — issues, budgets, personas
     │
Runtime:      NATS/JetStream · agent daemons · skills · optional LangGraph worker
     │
Fleet:        swarm-manager · edge-rrm · micro-agents (propose_act only)
     │
Services:     policy · hooks · shield · memory · telemetry · healer · incidents
     │
Inference:    OpenRouter Flash (default volume) · Grok (architect) · Ollama offline-only
     │
OS:           Ubuntu 24.04 · systemd · AppArmor · cgroups · optional C11 sandbox
```

## Safety (non-negotiable)

- Safety-adjacent bus path: agents emit **`propose_act` only** until **dual human authorization** (G8 wired in `aspen_edge.gate` / EdgeRRM; monorepo gatekeeper **P1+P2** in `src/python/gatekeeper/`; contract `docs/security/ACT_GATE_CONTRACT.md`; ADR-0009 Accepted design+P1+P2).
- E-stop: `aspen.safety.estop` highest precedence on every RRM; clear requires dual `authorize_clear`.
- Sim default under fiscal freeze: `ASPEN_SIM=1`; plant-range cell `status: sim_only` until G9/physical gate (ASP-418). Operator-of-record binding for non-sim is **ADR-0012 (Proposed)**. Steps 1–2 (local JSON registry + gatekeeper refuse outside `light-cell`) are on master. That is not acceptance.
- Single-plant arm guard (H-018): emit-side LangGraph + scheduler busy-plant — **closed** ASP-533.
- Cross-plant ACL: **plant-edge → plant-alpha denied** (H-021 / ASP-369); ops-initiated alpha→edge retained.
- Tool anomaly (H-015): fail-open detector over audit events (`src/python/sentinel/tool_anomaly.py`). Live consumer publishes `aspen.sentinel.tools.anomaly` (`tool_anomaly_consumer.py`, ASP-687). Investigation lead, not a deny path.
- Fleet bus: monorepo publishes **`aspen.fleet.*` alongside** legacy `starship.*`/`agnetic.*` dual (ASP-596); ADR-0011 sunset **not** filed.
- Execution isolation (ADR-0013): Paperclip `isolated_workspace` + `git_worktree` is live. QA fail-closes unless `sourceIssueId` is the issue or its parent (worker `pin_owner_ok`; ASP-736 is still `in_review`). The 2026-10-04 ASP-733 PASS remains void.
- C11 smoke gate (ADR-0010 / ASP-807): overhead p50 `< 2ms` versus Python, plus absolute ceiling `< 5ms`. The July absolute `< 2ms` line is not the required CI check.

## Runtime paths (target)

| Path | Purpose |
|------|---------|
| `/opt/starship` | Application install |
| `/etc/starship` | Config (policy, models, hooks) |
| `/var/lib/starship` | State (memory, accounts, healer) |
| `/var/log/starship` | Logs |

Legacy `/opt/agnetic` may still appear in Alpha installs — treat as migration debt.

## Bus subjects

| Family | Canonical (ADR-0003 / 0007) | Legacy bridge |
|--------|----------------------|---------------|
| Fleet | `aspen.fleet.*` | `starship.fleet.*`, `agnetic.fleet.*` |
| Edge | `aspen.edge.<node>.*` | — |
| Safety | `aspen.safety.*` | — |
| Authz | `aspen.authz.*` (ADR-0007/0009) | — |
| Sentinel | `aspen.sentinel.*` (ADR-0007) | — |
| Worker | `aspen.worker.langgraph.*` | — |
| Alpha agents | `starship.agent.*` | `agnetic.agent.*` |

## Source layout (this monorepo)

| Path | Content |
|------|---------|
| `src/python/services/`, `services/` | Service modules |
| `src/python/lib/`, `agents/` | Agent loop, tools, dashboard |
| `src/c/` | C11 sandbox / policyexec spikes (ADR-0010) |
| `agent/` | StarAgent Rust telemetry |
| `starshipctl/` | Go CLI |
| `docs/sor/`, `docs/adr/` | Product + decision SoR |
| `packaging/`, `debian/`, `iso/`, `systemd/` | Install & ISO |

## Ports (default)

| Service | Port |
|---------|------|
| NATS | 4222 |
| Ollama (optional local) | 11434 |
| Dashboard (C2) | 8788 |

## Related

- Fleet topology: `docs/FLEET.md`, `docs/MULTI_NODE.md`
- Model routing / freeze: `docs/MODEL_ROUTING.md`
- Memory layer: `docs/architecture/MEMORY_LAYER.md` (when present)
- Grove packages: `docs/PACKAGE_MAP.md` (when present)
