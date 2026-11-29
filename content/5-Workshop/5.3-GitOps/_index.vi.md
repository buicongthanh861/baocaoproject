---
title: "Kết nối cluster & triển khai bằng Argo CD"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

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
| database | `k8s/database` (StatefulSet MySQL 8.0, headless Service, PVC 5Gi) | `database` |

Argo CD theo dõi nhánh `master`, bật auto sync, prune và self-heal.

### Mở Argo CD UI
```bash
./scripts/argocd.sh   # http://localhost:8080
```

> HPA theo CPU cần Metrics Server; mã Terraform hiện tại không khai báo thành phần này.

## Kết quả trên Argo CD

![Các ứng dụng backend, database ở trạng thái Healthy / Synced](/images/project/argocd-apps.png)

*Các ứng dụng backend, database ở trạng thái Healthy / Synced*

![Cây resource của frontend-app (Synced, đang Progressing)](/images/project/argocd-tree.png)

*Cây resource của frontend-app (Synced, đang Progressing)*
