# Arkham Control Plane

Arkham is the governed control plane for authenticated agentic requests, deterministic planning, policy enforcement, bounded execution, auditable evidence, and admitted operational history.

The repository is in **pre-liftoff cleanup**. Existing code and documentation are unverified until classified, tested, and reconciled with the canonical control-plane contracts.

## Canonical branches

- `main` — the only active and releasable source of truth.
- `archived` — the permanent preservation branch for retired code, documents, migrations, experiments, and prior product work.

All other remote branches are temporary. Each must be merged, selectively carried forward, or preserved on `archived`, then retired after verification.

## Active scope

The active repository scope is the control plane only:

- **Layer8 Gateway** — authentication, tenant resolution, request admission, idempotency, rate limits, persistence, and status delivery.
- **SALTI** — intent extraction and server-bounded plan proposals.
- **Arkham** — deterministic policy gates, advisory review, signed verdicts, and review holds.
- **Coral** — authenticated team formation, task routing, leases, and result collection.
- **Beehive** — admitted episodes, snapshots, history capsules, and reconstructable operational memory.
- **Yard** — controlled verification scenarios and adversarial evaluation inputs.
- **Audit and Tool Broker** — immutable reconstruction, authorized tool execution, quotas, deadlines, and side-effect controls.

Vertical products are clients of the control plane. Vertical implementation is intentionally excluded from the current cleanup and build prompt.

## Start here

1. Read [AGENTS.md](AGENTS.md).
2. Read [CLEANUP_PLAN.md](CLEANUP_PLAN.md).
3. Read [ARCHITECTURE.md](ARCHITECTURE.md).
4. Follow [CONTRIBUTING.md](CONTRIBUTING.md).
5. Use [HERMES_CONTROL_PLANE_PROMPT.md](HERMES_CONTROL_PLANE_PROMPT.md) for the first code-agent session.

## Quintessential notes rule

Committed comments and field notes may explain only:

- a non-obvious invariant;
- a security or tenant boundary;
- a failure mode that cannot be made obvious in code;
- a compatibility constraint;
- a deliberate design decision whose removal would create risk.

Do not commit narration, restatements of code, speculative essays, stale TODOs, debugging transcripts, or generated commentary. Temporary investigation notes belong in issues, pull requests, or local scratch files and must be distilled into a test, an ADR, a concise code comment, or removed before merge.

## Current operating rule

No deployment, production migration, branch deletion, or broad refactor is permitted until the inventory and preservation gates in `CLEANUP_PLAN.md` are complete.
