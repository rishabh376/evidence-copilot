# Setup - evidence-copilot

Helps devsecops teams reduce toil around supply chain with a guided workflow and measurable guardrails.

1. **Infra first**: `cd terraform && terraform init && terraform apply`
2. `kubectl apply -k k8s/ -n evidence-copilot`
3. `kubectl port-forward svc/evidence-copilot 8080:80 -n evidence-copilot`
4. `curl localhost:8080/healthz`

Env vars: `PORT=8080`, `LOG_LEVEL=info`

Runtime detection and telemetry let us prove the security controls are actually working in prod.
