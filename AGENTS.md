# Agent Operating Contract

This file applies to every human or code agent operating in this repository.

## Mission

Produce a minimal, hardened, reconstructable control plane on `main` while preserving all discarded or historical work on `archived`.

## Non-negotiable constraints

1. Work from evidence in the repository.
2. Do not invent service behavior, deployment state, schema ownership, or branch history.
3. Do not implement vertical product workflows.
4. Do not delete code until it is preserved on `archived` and recorded in the cleanup manifest.
5. Do not deploy, rotate credentials, run production migrations, or alter cloud infrastructure.
6. Do not bypass Arkham policy gates, tenant scope, evidence integrity, or audit persistence.
7. Do not let model output author server-owned identifiers, tenant scope, permissions, policy thresholds, object locations, or tool authority.
8. Do not add a dependency unless the requirement cannot be satisfied safely with the existing stack.
9. Keep changes small, reviewable, and reversible.
10. Stop on ambiguity that affects data loss, security, tenancy, migration order, or public interfaces.

## Required work pattern

For each change:

1. Inspect the relevant code, tests, migrations, and docs.
2. State the invariant being protected.
3. Make the smallest coherent change.
4. Add or update the narrowest useful test.
5. Run targeted validation.
6. Record only essential findings.
7. Update milestone evidence.
8. Commit with a precise message.

## Comment and field-note rule

A committed comment must answer **why**, not narrate **what**.

Allowed:

```python
# Tenant scope is derived from the verified token; never accept it from a request body.
```

Not allowed:

```python
# Get the tenant id.
tenant_id = context.tenant_id
```

Allowed field notes are limited to:

- `docs/adr/` — accepted decisions;
- `docs/field-notes/` — short-lived, evidence-backed blockers or unresolved facts;
- pull-request descriptions — implementation evidence;
- milestone records — acceptance evidence.

A field note must contain:

```yaml
status: open | resolved | superseded
scope: exact subsystem
fact: verified observation
evidence: file paths, command, or test
impact: concrete build effect
next_action: one action
```

Delete or resolve field notes before milestone acceptance. Never use field notes as a second architecture specification.

## Prohibited cleanup behavior

- bulk deletion based only on file names;
- replacing working code with scaffolding;
- sweeping format changes mixed with behavioral changes;
- rewriting migration history before determining deployed state;
- merging branches without comparing their unique commits;
- retaining duplicate implementations “just in case” on `main`;
- deleting an unmerged branch before its head is reachable from `archived`;
- claiming a test passed without command output.

## Definition of done

A task is done only when:

- scope is satisfied;
- behavior is covered by a targeted test or a documented static check;
- no prohibited vertical work was introduced;
- docs match code;
- milestone evidence is updated;
- no unresolved destructive action remains.
