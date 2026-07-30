# Repository Cleanup Plan

## Objective

Reduce `robs46859-eng/arkham` to a clear control-plane repository with:

- `main` as the only active source of truth;
- `archived` as the complete preservation branch;
- no permanent topic branches;
- no duplicate or ambiguous service roots;
- no vertical implementation steps in the active control-plane plan;
- concise, evidence-backed documentation and comments.

## Safety principles

1. Preserve before deleting.
2. Inventory before moving.
3. Verify imports, deployments, migrations, and references before classifying.
4. Prefer one canonical implementation over compatibility copies.
5. Keep historical value on `archived`, not hidden inside `main`.
6. No production actions during cleanup.
7. No vertical feature development during cleanup.

## Milestones

### C0 — Freeze and capture

Deliverables:

- record `main` head;
- enumerate all local and remote branches;
- enumerate open pull requests;
- tag the pre-cleanup state;
- create `archived` from the verified pre-cleanup head if it does not exist;
- export a repository tree, dependency files, workflows, deployment descriptors, and migration heads;
- disable autonomous deployment workflows for cleanup branches.

Acceptance:

- every branch head is recorded;
- every open PR is recorded;
- `archived` is reachable and protected from force-push;
- no destructive cleanup has occurred.

### C1 — Branch disposition

For every branch other than `main` and `archived`, classify:

```yaml
branch: name
head_sha: sha
unique_commits: number
open_prs: []
disposition: merge | cherry-pick | preserve-only | discard-duplicate
target: main | archived
evidence: comparison or test
retirement_status: pending | retired
```

Rules:

- unique work required by the control plane is reviewed and carried to `main`;
- historically valuable but inactive work is merged into `archived`;
- duplicate or generated work may be retired only after its head is reachable from `archived`;
- open PRs are retargeted, superseded, or closed with a recorded reason;
- remote branches are deleted only after preservation verification.

Acceptance:

- only `main` and `archived` remain as durable branches;
- every retired head is reachable from one of them;
- branch protection requires review and passing checks on `main`.

### C2 — Repository inventory

Generate `cleanup-manifest.yaml` covering every top-level path:

```yaml
path: services/example
classification: canonical | candidate | legacy | generated | external | unknown
runtime_role: control-plane | vertical | tooling | docs | infrastructure
owner: component
references:
  imports: []
  workflows: []
  deployments: []
  migrations: []
disposition: keep | consolidate | move-to-archived | remove-generated | investigate
replacement: null
evidence: []
```

Inventory:

- languages and package managers;
- service entry points;
- APIs and ports;
- database models and migration graphs;
- cloud-build and deployment files;
- Docker and compose files;
- generated artifacts;
- secrets and environment contracts;
- duplicate implementations;
- legacy naming;
- docs and stale operational notes.

Acceptance:

- no top-level path remains `unknown`;
- canonical control-plane ownership is assigned;
- migration and deployment state are documented without execution.

### C3 — Preserve legacy material

Move or preserve on `archived`:

- vertical applications and vertical-only services not required by the control plane;
- obsolete dashboards and public sites;
- superseded deployment experiments;
- legacy branding and duplicate infrastructure;
- old generated reports, debug logs, local databases, caches, and binary artifacts;
- stale migration execution logs;
- speculative architecture documents replaced by canonical docs.

Do not copy retained legacy trees back into `main` under `archive/`. The `archived` branch is the archive.

Acceptance:

- removed material is reachable from `archived`;
- `main` contains no archive dump;
- manifests record replacements and historical locations.

### C4 — Establish canonical control-plane roots

Without broad rewriting, consolidate the retained code into clear ownership:

- gateway;
- SALTI proposal;
- deterministic plan builder;
- Arkham policy;
- Coral orchestration;
- Beehive history;
- Yard evaluation;
- tool broker;
- audit/outbox workers;
- shared contracts;
- migrations;
- tests.

Resolve duplicate roots by selecting one canonical implementation and adding compatibility adapters only when a current caller proves they are necessary.

Acceptance:

- one entry point per service;
- one shared contract source per language;
- no duplicate settings models;
- no duplicate policy decision types;
- no vertical imports inside core control-plane packages.

### C5 — Harden contracts before behavior

Implement or reconcile:

- explicit authority rank/capability checks;
- canonical enums with database constraints;
- aware timestamps and one clock rule;
- server-owned identifiers;
- artifact references by id/version only;
- deterministic plan construction and hashing;
- signed policy decisions;
- legal state transitions;
- idempotency storage separated from request audit;
- tenant row-level security;
- deadlines, quotas, and cancellation;
- claim and evidence join tables;
- persisted model/tool/prompt provenance;
- ordered audit chain and robust outbox;
- Beehive head locking and idempotent admissions.

Acceptance:

- contract tests pass;
- foreign-tenant tests fail closed;
- illegal state paths are impossible;
- reconstruction predicate passes for the golden request.

### C6 — Minimal validation

Run only high-value suites:

- import/build smoke checks;
- migration upgrade on a seeded disposable database;
- contract and schema checks;
- authority matrix;
- tenant isolation;
- idempotency replay;
- state-machine path property test;
- policy golden corpus;
- claim-coverage negative test;
- audit reconstruction;
- outbox retry/dedupe;
- concurrent Beehive admission.

Acceptance:

- results are recorded in milestone evidence;
- failures become scoped issues or field notes;
- no claim of production readiness is made.

### C7 — Documentation and launch gate

Update:

- `README.md`;
- `AGENTS.md`;
- `ARCHITECTURE.md`;
- `CONTRIBUTING.md`;
- `.env.example`;
- API/OpenAPI documentation;
- migration and recovery runbooks;
- milestone state.

Remove:

- duplicate roadmaps;
- stale TODO documents;
- generated review prose;
- obsolete status claims;
- undocumented deployment commands.

Acceptance:

- top-level docs agree with the code;
- field notes are resolved or explicitly blocking;
- only `main` and `archived` are durable branches;
- the control plane can be built and tested from a clean clone.

## Cleanup manifest schema

Create `cleanup-manifest.yaml`:

```yaml
version: 1
repository: robs46859-eng/arkham
canonical_branches:
  active: main
  preservation: archived
paths: []
branches: []
open_questions: []
```

## Stop conditions

Stop and request human review when:

- deployed migration state cannot be proven;
- a branch contains unique work with unclear ownership;
- deletion would affect a public endpoint or active deployment;
- a secret may exist in Git history;
- tenant-scoping behavior is ambiguous;
- tests imply the canonical implementation is not the working implementation;
- an operation would require force-push, production access, or data mutation.
