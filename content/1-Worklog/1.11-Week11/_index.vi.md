
---
title: "Nhật ký tuần 11"
date: 2026-10-05
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Thời gian:** 05/10/2026 - 10/10/2026

**Chương trình:** First Cloud AI Journey (FCAJ)

### Mục tiêu tuần 11:

- Rà soát và hoàn thiện kiến trúc dự án 3-Tier Platform trên AWS EKS.
- Kiểm tra quy trình CI/CD sử dụng GitHub Actions và Argo CD.
- Kiểm thử hoạt động của Frontend, Backend và MySQL trên Kubernetes.
- Đánh giá bảo mật và khả năng giám sát hệ thống.

### Công việc trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| 2 | Rà soát cấu hình Terraform, VPC, EKS và các tài nguyên AWS | 05/10/2026 | 05/10/2026 | [Terraform](https://developer.hashicorp.com/terraform/docs) |
| 3 | Kiểm tra pipeline CI/CD và quá trình build, push Docker image lên Amazon ECR | 06/10/2026 | 06/10/2026 | [GitHub Actions](https://docs.github.com/actions) |
| 4 | Kiểm tra Argo CD đồng bộ Kubernetes manifests và triển khai ứng dụng | 07/10/2026 | 07/10/2026 | [Argo CD](https://argo-cd.readthedocs.io/) |
| 5 | Kiểm thử Frontend, Backend, MySQL và khả năng kết nối giữa các thành phần | 08/10/2026 | 09/10/2026 | [Kubernetes](https://kubernetes.io/docs/) |
| 6 | Rà soát bảo mật và kiểm tra hệ thống giám sát Prometheus, Grafana | 10/10/2026 | 10/10/2026 | [Prometheus](https://prometheus.io/docs/) |

### Công cụ sử dụng:

Terraform, Amazon EKS, Amazon ECR, GitHub Actions, Argo CD, Kubernetes, Helm, Trivy, Checkov, SonarCloud, Gitleaks, Prometheus và Grafana.

### Chi tiết thực hiện:

- Rà soát cấu trúc Terraform và các thành phần hạ tầng AWS.
- Kiểm tra quy trình build Docker image và đẩy image lên Amazon ECR.
- Kiểm tra Argo CD theo dõi repository và đồng bộ cấu hình Kubernetes.
- Rà soát các Helm chart triển khai Frontend, Backend và Database.
- Kiểm tra các công cụ quét bảo mật mã nguồn, Docker image và Infrastructure as Code.
- Rà soát cấu hình Prometheus và Grafana phục vụ theo dõi hệ thống.

### Kết quả đạt được:

- Hệ thống hóa được kiến trúc tổng thể của dự án AWS EKS.
- Hiểu rõ hơn luồng triển khai tự động từ GitHub Actions đến Argo CD.
- Nắm được cách kiểm tra trạng thái ứng dụng và tài nguyên Kubernetes.
- Củng cố kiến thức về bảo mật và giám sát hệ thống Cloud.

### Kế hoạch tuần tiếp theo:

- Hoàn thiện tài liệu dự án và tổng kết quá trình thực tập FCAJ.
