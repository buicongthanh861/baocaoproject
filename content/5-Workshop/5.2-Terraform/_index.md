---
title: "Provision AWS with Terraform"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# 5.2. Provision AWS with Terraform

| Layer | Files | Resources |
|---|---|---|
| Networking | `vpc.tf`, `subnets.tf`, `igw.tf`, `nat.tf`, `routes.tf` | VPC `10.0.0.0/16`, 2 public + 2 private subnets across 2 AZs |
| EKS | `eks.tf`, `nodes.tf` | `staging-demo-eks` (1.36), `t3.medium` node group, min 2 / max 5 |
| IAM / IRSA | `oidc.tf`, `ebs-csi.tf` | OIDC provider, IAM role for the EBS CSI driver |
| Add-ons | `addons.tf`, `storage.tf` | Argo CD, NGINX Ingress (NodePort 30080/30443), kube-prometheus-stack, `gp2` StorageClass |

```bash
cd terraform
terraform init
terraform validate
terraform plan
terraform apply
```

Subnets are tagged `kubernetes.io/role/elb` and `kubernetes.io/role/internal-elb`.
