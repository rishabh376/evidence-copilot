# evidence-copilot

> Helps devsecops teams reduce toil around supply chain with a guided workflow and measurable guardrails.

**Domain:** devsecops | **Complexity:** expert | **Stack:** Go, Kyverno, Vault, Falco, Sigstore, In-Toto, SLSA L3

| | |
|---|---|
| Use case | Helps devsecops teams reduce toil around supply chain with a guided workflow and measurable guardrails. |
| Pain point | Teams still fight slow manual work, unclear ownership, and brittle handoffs when supply chain is under pressure. |
| Success metric | Cut review time by 70% and reduce recovery effort for supply chain by half. |
| Cost | $0/mo on Azure Free Tier |

## Why this exists

Teams still fight slow manual work, unclear ownership, and brittle handoffs when supply chain is under pressure.. Helps devsecops teams reduce toil around supply chain with a guided workflow and measurable guardrails.

> This service shifts security left with scans, signatures, and admission controls so teams can ship safely. For this implementation, the service is designed to remove the operational friction behind Helps devsecops teams reduce toil around supply chain with a guided workflow and measurable guardrails..

## What this product does

This project ships a production-oriented service that exposes health, readiness, observability, and domain-specific endpoints for Helps devsecops teams reduce toil around supply chain with a guided workflow and measurable guardrails.. The implementation is intended to be deployed behind Kubernetes with secure defaults, CI validation, and rollback-ready manifests.

## Quick start

```bash
docker build -t evidence-copilot:local .
docker run -p 8080:8080 evidence-copilot:local
curl http://localhost:8080/healthz
```

## Architecture

```
GitHub CI -> Container Registry -> Kubernetes -> Go -> Operators / SRE
```

See `docs/ARCHITECTURE.md`

## Infrastructure

Full spec: `terraform/INFRA_REQUIREMENTS.md`

TL;DR: K8s cluster, 2-10 pods HPA, $0 on Azure Free Tier

## Docs

- `docs/ARCHITECTURE.md` - components, tradeoffs
- `docs/DESIGN_DISCUSSION.md` - how we decided to build this
- `docs/DEPLOYMENT.md` - GitOps, rollback
- `docs/SECURITY.md` - threat model
- `docs/TROUBLESHOOTING.md` - 3am runbook
- `terraform/INFRA_REQUIREMENTS.md` - **infra: CPU/RAM/storage/cost**

Interview prep: `interview/`
