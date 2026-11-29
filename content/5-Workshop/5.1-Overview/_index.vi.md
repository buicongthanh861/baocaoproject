---
title: "Tổng quan & chuẩn bị"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# 5.1. Tổng quan & chuẩn bị

| Yêu cầu | Ghi chú |
|---|---|
| Tài khoản AWS | Quyền tạo VPC, EKS, IAM, EC2, EBS, ECR |
| AWS CLI | Đã cấu hình credentials |
| Terraform | >= 1.0 |
| kubectl, Helm | Quản lý cluster |
| Bash | Linux, WSL hoặc Git Bash |
| ECR | `3-tier-user-platform-backend`, `3-tier-user-platform-frontend` |

Region: `ap-southeast-1`.

```bash
git clone https://github.com/buicongthanh861/3-tier-user-platform-iac.git
cd 3-tier-user-platform-iac
```

> EKS, NAT Gateway, EC2 và EBS phát sinh chi phí. Làm xong hãy thực hiện bước dọn dẹp.
