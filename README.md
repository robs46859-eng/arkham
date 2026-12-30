# Arkham · AI governance and service architecture

When a workflow changes state, how can an operator see which policy judgment it received and whether that judgment was enforced? Arkham models that distinction with persona records, checkpoints, scorecards and verdicts.

## What I worked on

I separated policy history from the request path. The [Arkham service](services/arkham/app/main.py) manages checkpoint state. The [gateway](services/gateway/app) exposes administrative views for inspecting verdicts by tenant and mode. [Database models](packages/models/sidecar.py) define the records those views share.

This repository is the reference for governance design. [Layer8 Adaptive](https://github.com/robs46859-eng/layer8) is the current gateway project. [Cthulhu Daemon](https://github.com/robs46859-eng/arkham-creeper) handles repository event review.

## Reproduce a focused check

Use Python 3.11 from the repository root.

```sh
python3.11 -m venv .venv
.venv/bin/python -m pip install -e '.[dev]'
.venv/bin/python -m pytest tests/test_arkham_checkpoint.py tests/test_governance_admin_router.py
```

Three focused tests passed locally. [Two checkpoint tests](tests/test_arkham_checkpoint.py) create and reuse a persona without duplicating it. The [admin route test](tests/test_governance_admin_router.py) supplies two verdicts, checks the shadow and enforced totals, then filters to one tenant and inspects its scorecard.

## Limits and reference material

The tests use an in-memory session. Counting an enforced verdict does not prove a downstream service blocked a request. The [architecture](ARCHITECTURE.md) and [system contracts](abquick%20-%20system_contracts.md) describe design goals. Production enforcement, deployment status and compliance require independent verification.

The workflow-memory dry run uses [fictional records](tests/fixtures/synthetic_leads.csv) by default on a fresh checkout. Keep local inputs and generated review batches out of Git. Older package and migration names retain the Robco identifier for compatibility.
