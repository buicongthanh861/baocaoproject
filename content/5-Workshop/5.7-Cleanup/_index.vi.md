---
title: "Dọn dẹp tài nguyên"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

# 5.7. Dọn dẹp tài nguyên

```bash
# 1. remove the apps (and the database PVC) first
kubectl delete -f argocd/applications/
kubectl delete namespace frontend backend database
# 2. destroy infrastructure
cd terraform
terraform destroy
```

Xóa Application không tự xóa resource đã triển khai nếu không có finalizer, vì vậy cần xóa namespace. Sau đó kiểm tra trên AWS Console: EBS volume, NAT Gateway, Elastic IP, ECR image.
