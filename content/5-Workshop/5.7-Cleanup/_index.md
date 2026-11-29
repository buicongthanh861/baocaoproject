---
title: "Clean up"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

# 5.7. Clean up

```bash
# 1. remove the apps (and the database PVC) first
kubectl delete -f argocd/applications/
kubectl delete namespace frontend backend database
# 2. destroy infrastructure
cd terraform
terraform destroy
```

Without a finalizer, deleting an Application leaves its resources behind, so delete the namespaces too. Then check the AWS Console for EBS volumes, NAT Gateway, Elastic IP and ECR images.
