# Troubleshooting - evidence-copilot

**CrashLoopBackOff**
`kubectl logs deploy/evidence-copilot -n evidence-copilot --previous`
Usually missing env var or bad config.

**ImagePullBackOff**
GHCR auth secret expired. `kubectl create secret docker-registry ...`

**500s spiking**
Check `/metrics`, then Prometheus alerts. Usually downstream timeout.

**Latency p95 high**
`kubectl get hpa -n evidence-copilot` - is it scaling? Check metrics-server.

**OOMKilled**
Bump memory limit in `helm/evidence-copilot/values.yaml`. Then find the leak.

**Flux won't sync**
`flux get kustomizations` - usually git repo URL rotated.
