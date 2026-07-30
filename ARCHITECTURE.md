# Control-Plane Architecture

## Scope

This document describes only the shared control plane. It intentionally excludes vertical product workflows.

## Trust boundaries

```text
Public client
  -> Layer8 Gateway
  -> SALTI proposal
  -> server-owned plan construction
  -> Arkham deterministic preflight
  -> Coral bounded execution
  -> Tool Broker / model boundary
  -> candidate response
  -> deterministic claim coverage
  -> Arkham postflight
  -> final response
  -> Beehive admission
```

## Components

### Layer8 Gateway

Owns:

- correlation identifiers;
- authentication and token validation;
- tenant derivation from verified identity;
- route authorization;
- request size and content-type checks;
- deadlines, quotas, concurrency limits, and rate limits;
- idempotency;
- durable request creation;
- status retrieval and event streaming;
- cancellation.

Must not trust tenant ids, object locations, hashes, policy values, or authority from request content.

### SALTI

Produces a bounded `PlanProposal` containing:

- intent;
- confidence;
- requested control-plane capability;
- extracted parameters;
- history-query hints.

SALTI does not author:

- identifiers;
- tenant or agent scope;
- executable steps;
- tool permissions;
- evidence thresholds;
- retry limits;
- policy decisions.

### Plan Builder

A deterministic server component that turns an accepted proposal into a canonical execution plan using registered control-plane manifests. It validates bounds, dependencies, tool access, schemas, and side-effect declarations, then computes a canonical digest.

### Arkham

Contains two separate mechanisms:

1. deterministic gates, enforced from the first implementation milestone;
2. advisory model review, which may escalate but never downgrade a deterministic verdict.

Every decision is signed and bound to the exact subject digest, policy version, enforcement mode, expiry, and signing-key id.

### Coral

Owns authenticated execution teams, leases, task readiness, retries, result collection, and team dissolution. Every result is bound to an agent version and fingerprint.

### Tool Broker

The only component permitted to invoke external tools or side effects. It validates request authority, plan authorization, tool schema, deadline, quota, and side-effect approval before execution.

### Beehive

Stores only Arkham-admitted history:

- immutable episodes;
- event sequences;
- memory candidates;
- snapshots;
- history heads;
- generated history capsules.

Writes use transaction-level concurrency control so history cannot fork silently.

### Yard

Provides controlled, versioned scenarios for policy and agent verification. Yard output is untrusted until admitted through Arkham.

### Audit and Outbox

Every material state change is reconstructable through ordered, append-only records. Outbox events use idempotent event ids, retry metadata, backoff, worker claims, and dead-letter handling.

## Canonical request states

```text
received
  -> planning
  -> preflight
  -> executing
  -> synthesizing
  -> postflight
  -> completed
```

Alternative legal states:

```text
preflight -> held | rejected | failed | cancelling
executing -> held | failed | cancelling
synthesizing -> failed | cancelling
postflight -> held | rejected | quarantined | failed
held -> preflight | rejected | cancelling
failed -> planning | cancelling
cancelling -> cancelled
```

There is no legal path from `failed` directly to execution and no legal path from `held` directly to completion.

## Completion invariant

A completed response must have:

- a persisted request;
- a canonical plan and digest;
- a valid signed preflight allow bound to that digest;
- persisted task/model/tool provenance;
- a candidate-response digest;
- deterministic claim coverage;
- a valid signed postflight allow bound to the response digest;
- an ordered state-transition history;
- a reconstructable audit chain.

## Repository layout target

```text
arkham/
├── AGENTS.md
├── ARCHITECTURE.md
├── CLEANUP_PLAN.md
├── CONTRIBUTING.md
├── HERMES_CONTROL_PLANE_PROMPT.md
├── README.md
├── cleanup-manifest.yaml
├── milestones.yaml
├── apps/
│   ├── api/
│   └── web/
├── packages/
│   ├── contracts-python/
│   ├── contracts-typescript/
│   ├── policy/
│   └── observability/
├── services/
│   ├── gateway/
│   ├── salti/
│   ├── arkham/
│   ├── coral/
│   ├── beehive/
│   ├── yard/
│   ├── tool-broker/
│   └── workers/
├── migrations/
├── tests/
│   ├── contracts/
│   ├── control-plane/
│   ├── security/
│   └── reconstruction/
├── docs/
│   ├── adr/
│   ├── field-notes/
│   └── operations/
└── infrastructure/
```

This is a target layout, not permission to move files before inventory and dependency analysis.
