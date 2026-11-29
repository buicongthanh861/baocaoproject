---
title: "Worklog Tuần 2"
date: 2026-08-10
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Thời gian:** 16/08/2026 - 21/08/2026

### Mục tiêu tuần 2:
* Tách hạ tầng khỏi mã nguồn, triển khai lên EKS bằng Argo CD

### Công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| CN | Chạy thử CI/CD với Argo CD; sửa lỗi kết nối MySQL và StorageClass | 16/08/2026 | 16/08/2026 | [Kubernetes](https://kubernetes.io/docs/) |
| 2 | Tách Terraform và manifest Kubernetes sang repo IaC | 17/08/2026 | 17/08/2026 | [Terraform](https://developer.hashicorp.com/terraform/docs) |
| 3 | Sửa lỗi EBS cho database; sửa cổng trong Dockerfile | 18/08/2026 | 18/08/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/) |
| 4 | Chuyển từ ALB sang NGINX Ingress; tạo Argo CD Application, script vận hành, quét IaC | 19/08/2026 | 19/08/2026 | [Argo CD](https://argo-cd.readthedocs.io/) |
| 5 | Kiểm thử toàn bộ luồng CI/CD; viết README | 20/08/2026 | 21/08/2026 | [GitHub Actions](https://docs.github.com/actions) |

### Kết quả đạt được:
* Hoàn thành luồng CI/CD đến Argo CD với hai repository
