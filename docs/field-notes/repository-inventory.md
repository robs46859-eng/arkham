---
status: open
scope: repository inventory, topic branches, migrations, and deployment references
fact: The repository mixes control-plane and vertical code, two topic branches contain unique commits, and deployed migration and endpoint state cannot be proven from Git history alone.
evidence: cleanup-manifest.yaml; git diff main...origin/codex/openapi-packaging; git diff main...origin/codex/privacy-service-integration; alembic/versions; cloudbuild*.yaml; infra/terraform
impact: Branch retirement, migration rewriting, service removal, and public-interface changes are blocked pending ownership and deployed-state review.
next_action: Review the two unique topic commits and reconcile deployment and migration evidence before approving C1 or destructive C2 dispositions.
---

# Repository inventory blocker

This note records only the unresolved facts that prevent safe cleanup. The
verified path and branch inventory is maintained in `cleanup-manifest.yaml`.
