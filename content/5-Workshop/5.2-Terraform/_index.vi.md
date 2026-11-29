---
title: "Tạo hạ tầng AWS bằng Terraform"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# 5.2. Tạo hạ tầng AWS bằng Terraform

| Lớp | File | Tài nguyên |
|---|---|---|
| Networking | `vpc.tf`, `subnets.tf`, `igw.tf`, `nat.tf`, `routes.tf` | VPC `10.0.0.0/16`, 2 public + 2 private subnet trên 2 AZ |
| EKS | `eks.tf`, `nodes.tf` | `staging-demo-eks` (1.36), node group `t3.medium`, min 2 / max 5 |
| IAM / IRSA | `oidc.tf`, `ebs-csi.tf` | OIDC provider, IAM role cho EBS CSI driver |
| Add-on | `addons.tf`, `storage.tf` | Argo CD, NGINX Ingress (NodePort 30080/30443), kube-prometheus-stack, StorageClass `gp2` |

```bash
cd terraform
terraform init
terraform validate
terraform plan
terraform apply
```

Subnet được gắn tag `kubernetes.io/role/elb` và `kubernetes.io/role/internal-elb`.
