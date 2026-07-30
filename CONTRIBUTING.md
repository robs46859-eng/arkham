# Contributing

## Branch policy

Durable branches:

- `main`
- `archived`

Short-lived branches may use:

- `cleanup/<area>`
- `control-plane/<area>`
- `fix/<area>`
- `docs/<area>`

They must be deleted after merge or explicit preservation.

Direct commits to `main` are permitted only for repository-administration changes when branch protection and review are unavailable. Control-plane implementation should use pull requests.

## Preservation rule

Before removing a file or retiring a branch:

1. verify the content is reachable from `archived`;
2. add its disposition to `cleanup-manifest.yaml`;
3. record whether it was retained, replaced, extracted, or deleted;
4. identify its replacement or reason;
5. verify no live import, build, migration, deployment, or documentation reference remains.

## Pull-request requirements

Every pull request must include:

- purpose;
- changed invariants;
- affected contracts;
- migration impact;
- security and tenant impact;
- tests run;
- rollback method;
- milestone evidence;
- explicit statement that no vertical workflow was added.

## Commit format

Use:

```text
<type>(<scope>): <imperative summary>
```

Types:

- `cleanup`
- `docs`
- `feat`
- `fix`
- `refactor`
- `test`
- `chore`
- `security`

Examples:

```text
cleanup(repo): preserve legacy services and remove duplicate roots
security(policy): bind verdicts to canonical plan digests
test(gateway): cover duplicate idempotency replay
```

## Code review priorities

Review in this order:

1. tenant isolation;
2. authorization;
3. state-machine legality;
4. policy binding;
5. evidence and audit reconstruction;
6. idempotency and retry behavior;
7. deadline and cost bounds;
8. migrations and data preservation;
9. tests;
10. readability.

## Testing rule

Use limited, high-value tests:

- contract/schema test;
- golden-path test;
- negative or hold-path test;
- audit/persistence test.

Add broader suites only when a subsystem’s risk requires them.

## Documentation rule

Top-level docs define repository operation. Detailed decisions belong in ADRs. Generated architecture prose, debugging logs, and speculative plans do not belong on `main`.

## Dependencies

New dependencies require:

- exact purpose;
- maintained source;
- pinned version;
- license review;
- vulnerability check;
- removal plan if experimental.

## Secrets and environment

- Never commit secrets or real tokens.
- Keep `.env.example` minimal and current.
- Every environment variable must be typed, validated, and documented.
- Unknown or misspelled production settings must fail startup.
