---
title: "Bản đề xuất"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# 3-Tier User Platform
## Quy trình CI/CD và triển khai ứng dụng 3 tầng trên Amazon EKS

### 1. Tóm tắt
Ứng dụng quản lý người dùng 3 tầng (React – Node.js/Express – MySQL), hạ tầng tạo bằng Terraform, CI/CD bằng GitHub Actions, triển khai GitOps bằng Argo CD, giám sát bằng Prometheus/Alertmanager.

### 2. Vấn đề và giải pháp
| Vấn đề | Giải pháp |
|---|---|
| Tạo hạ tầng thủ công, khó lặp lại | Terraform |
| Build, phát hành thủ công | GitHub Actions + Amazon ECR |
| Cấu hình cluster lệch so với mã nguồn | Argo CD (auto sync, prune, self-heal) |
| Phát hiện rủi ro bảo mật muộn | GitLeaks, Checkov, Trivy |
| Phát hiện sự cố chậm | Prometheus + Alertmanager gửi Gmail |

### 3. Kiến trúc
{{<mermaid>}}
graph TB
  Dev[Developer] -->|push qa| GHA[GitHub Actions]
  GHA -->|image tag = commit SHA| ECR[Amazon ECR]
  GHA -->|yq update values.yaml| IaC[IaC repo - master]
  IaC --> Argo[Argo CD]
  subgraph EKS[Amazon EKS - staging-demo-eks]
    Argo --> FE[Frontend]
    Argo --> BE[Backend]
    Argo --> DB[(MySQL StatefulSet)]
    User[User] --> NG[NGINX Ingress]
    NG --> FE
    NG -->|/api| BE
    BE --> DB
    Mon[Prometheus + Alertmanager] -.-> Mail[Gmail]
  end
  ECR -.pull image.-> EKS
{{</mermaid>}}

| Repository | Vai trò |
|---|---|
| [3-tier-user-platform](https://github.com/buicongthanh861/3-tier-user-platform/tree/qa) (nhánh `qa`) | Mã nguồn ứng dụng, pipeline CI/CD |
| [3-tier-user-platform-iac](https://github.com/buicongthanh861/3-tier-user-platform-iac) (nhánh `master`) | Terraform, Helm chart, Argo CD, giám sát |

### 4. Công nghệ
| Nhóm | Thành phần |
|---|---|
| Ứng dụng | React 17, Webpack, Node.js 18, Express 4, MySQL 8.0 |
| AWS | VPC, NAT Gateway, EKS, EC2, ECR, IAM (IRSA), EBS |
| IaC / đóng gói | Terraform, Docker, Helm |
| CI/CD | GitHub Actions, yq, Argo CD |
| Bảo mật | GitLeaks, Checkov (Dockerfile), Trivy |
| Giám sát | kube-prometheus-stack, Alertmanager |

### 5. Kết quả
| Chỉ số | Trước | Sau |
|---|---|---|
| Khởi tạo hạ tầng | Vài giờ | Dưới 15 phút |
| Phát hành phiên bản | Khoảng 30 phút | Khoảng 5 phút |

### 6. Rủi ro, hạn chế và hướng phát triển
| Hạn chế | Hướng cải thiện |
|---|---|
| Bước quét bảo mật chỉ báo cáo, không chặn pipeline | Dừng pipeline khi có lỗi CRITICAL |
| Chưa có script lint/test; SonarCloud đang tắt | Bổ sung test và quality gate |
| Pipeline dùng access key tĩnh | Chuyển sang GitHub OIDC |
| Secret nằm trong Git | AWS Secrets Manager + External Secrets |
| MySQL một replica, chưa backup | Backup định kỳ hoặc Amazon RDS |
