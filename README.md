# Sentiment API: GitOps deployment on Kubernetes

**Kubernetes manifests that ArgoCD keeps in sync with Git, with a canary rollout and Prometheus and Grafana monitoring.**

Team project for CISC 814 DevOps & MLOps, Queen's University (May 2026), team of 4. **I led the team**, set up this repository and wrote the base manifests (ConfigMap, Service, Deployment).

**Stack:** Kubernetes (k3d) · Kustomize · ArgoCD · Argo Rollouts · Prometheus · Grafana

```
image tag changed in Git → ArgoCD syncs → Argo Rollouts canary → Prometheus scrapes /metrics → Grafana
```

The application and its CI pipeline are in [sentiment-api-cicd](https://github.com/marwanahmedaly/sentiment-api-cicd).

## What is inside

```
apps/ml-sentiment-app/
  base/                   rollout, services (stable and canary), config map
  overlays/production/    image pinned to a Git SHA, higher resource limits
argocd-application.yaml   what ArgoCD watches
monitoring/               ServiceMonitor and Grafana dashboard
```

- **GitOps:** ArgoCD applies every change on `main`, repairs manual changes in the cluster (`selfHeal`) and removes what is deleted from Git (`prune`).
- **Canary:** a new version gets 20%, 40%, 60%, 80% and then 100%, with a 30-second pause between steps.
- **Health and limits:** liveness and readiness probes on `/health`, and CPU and memory limits on every pod.
- **Monitoring:** Prometheus reads `/metrics` every 15 seconds. The Grafana dashboard has 4 panels: request rate, 5xx error rate, latency (p50, p95, p99) and resource usage per pod.

`base/deployment.yaml` is the first version, before the canary. `rollout.yaml` replaced it, and Kustomize does not load the old file.

## Run it

You need a cluster with ArgoCD, Argo Rollouts and the Prometheus Operator installed.

1. Build the image from [sentiment-api-cicd](https://github.com/marwanahmedaly/sentiment-api-cicd) and push it to a registry the cluster can reach.
2. Set your image and tag in `apps/ml-sentiment-app/overlays/production/kustomization.yaml`.
3. Set `repoURL` in `argocd-application.yaml` to your copy of this repository. It still points to the course's Gitea server.
4. Apply:

```bash
kubectl apply -f argocd-application.yaml
kubectl apply -f monitoring/
kubectl argo rollouts get rollout ml-sentiment-app --watch
```

This was coursework on a local cluster, not a production system.

## Team

| | Main work |
|---|---|
| **Marwan Aly** (team lead) | Repository setup, Kubernetes base manifests, CI pipeline |
| Manar Elabsi | ArgoCD, canary rollout, overlay fixes |
| Mohamed Othman | Prometheus metrics, ServiceMonitor |
| Aya Abdelmonem | Grafana dashboard, Dockerfile |

We reviewed each other's work through pull requests on the course's Gitea server. The commit history stayed there, so the history here does not show who wrote what.
