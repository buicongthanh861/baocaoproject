---
title: "Connect the cluster & deploy with Argo CD"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# 5.3. Connect the cluster & deploy with Argo CD

```bash
# from the repository root
./scripts/connect.sh
kubectl apply -f argocd/applications/
kubectl get applications -n argocd
kubectl get pods,svc -n frontend
kubectl get pods,svc -n backend
kubectl get pods,pvc -n database
kubectl get ingress -A
```

| Application | Chart | Namespace |
|---|---|---|
| frontend | `k8s/frontend` (Deployment, Service, Ingress `/`, HPA 1–3) | `frontend` |
| backend | `k8s/backend` (Deployment, Service :5000, Ingress `/api`, HPA 1–3) | `backend` |
| database | `k8s/database` (MySQL 8.0 StatefulSet, headless Service, 5Gi PVC) | `database` |

Argo CD tracks the `master` branch with auto sync, prune and self-heal.

### Open the Argo CD UI
```bash
./scripts/argocd.sh   # http://localhost:8080
```

> CPU-based HPA needs Metrics Server, which the current Terraform code does not declare.
