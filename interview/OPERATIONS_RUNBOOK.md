# Operations Runbook - evidence-copilot

Helps devsecops teams reduce toil around supply chain with a guided workflow and measurable guardrails.

**On-call? Read this first.**

## Deploy
```
kubectl apply -k k8s/ -n evidence-copilot
kubectl rollout status deploy/evidence-copilot -n evidence-copilot
```

## Rollback (when things go red)
```
./scripts/rollback.sh
# usually < 30sec
```

## Scale up NOW
```
kubectl scale deploy/evidence-copilot --replicas=10 -n evidence-copilot
```

## Logs
```
kubectl logs -l app=evidence-copilot -n evidence-copilot -f --tail=200
```

## Crashloop?
```
kubectl describe pod -l app=evidence-copilot -n evidence-copilot
kubectl logs <pod> --previous -n evidence-copilot
```
90% of the time: missing env var in ConfigMap.

## Metrics
`curl localhost:8080/metrics` or Grafana dashboard in `monitoring/`

## DR / Failover
See `docs/DISASTER_RECOVERY.md` - RTO 15m

We actually tested this. 11 min.
