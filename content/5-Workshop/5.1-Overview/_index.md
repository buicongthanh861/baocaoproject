---
title: "Overview & prerequisites"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# 5.1. Overview & prerequisites

| Requirement | Notes |
|---|---|
| AWS account | Permission to create VPC, EKS, IAM, EC2, EBS, ECR |
| AWS CLI | Credentials configured |
| Terraform | >= 1.0 |
| kubectl, Helm | Cluster management |
| Bash | Linux, WSL or Git Bash |
| ECR | `3-tier-user-platform-backend`, `3-tier-user-platform-frontend` |

Region: `ap-southeast-1`.

```bash
git clone https://github.com/buicongthanh861/3-tier-user-platform-iac.git
cd 3-tier-user-platform-iac
```

> EKS, NAT Gateway, EC2 and EBS cost money. Run the clean-up step when done.
