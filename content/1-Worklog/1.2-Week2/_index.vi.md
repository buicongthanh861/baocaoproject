
---
title: "Nhật ký tuần 2"
date: 2026-08-10
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Thời gian:** 16/08/2026 - 21/08/2026

**Chương trình:** First Cloud AI Journey (FCAJ)

### Mục tiêu tuần 2:

- Tách hạ tầng khỏi mã nguồn, triển khai lên EKS bằng Argo CD.

### Công việc trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| CN | Chạy thử CI/CD với Argo CD; sửa lỗi kết nối MySQL và StorageClass | 16/08/2026 | 16/08/2026 | [Kubernetes](https://kubernetes.io/docs/) |
| 2 | Tách Terraform và manifest Kubernetes sang repo IaC | 17/08/2026 | 17/08/2026 | [Terraform](https://developer.hashicorp.com/terraform/docs) |
| 3 | Sửa lỗi EBS cho database; sửa cổng trong Dockerfile | 18/08/2026 | 18/08/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/) |
| 4 | Chuyển từ ALB sang NGINX Ingress; tạo Argo CD Application, script vận hành, quét IaC | 19/08/2026 | 19/08/2026 | [Argo CD](https://argo-cd.readthedocs.io/) |
| 5 | Kiểm thử toàn bộ luồng CI/CD; gỡ cấu hình ALB | 20/08/2026 | 20/08/2026 | [GitHub Actions](https://docs.github.com/actions) |
| 6 | Thêm luật cảnh báo Prometheus, cấu hình Alertmanager; cập nhật README | 21/08/2026 | 21/08/2026 | [Prometheus](https://prometheus.io/docs/) |

### Công cụ sử dụng:

Terraform, Amazon EKS, Helm, Argo CD, NGINX Ingress, EBS CSI Driver.

### Chi tiết thực hiện:

- Tổ chức Terraform theo lớp: mạng, EKS, IAM/IRSA, add-on.
- Ba Helm chart: frontend, backend, database (StatefulSet).
- Ba Argo CD Application theo dõi nhánh `master`, bật auto sync, prune, self-heal.
- Job `update-gitops-manifest` cập nhật `image.tag` bằng `yq`.
- Thêm `prometheus-rules.yaml` và `alertmanager-config.yaml` (21/08).

### Khó khăn và cách xử lý:

| Khó khăn | Cách xử lý |
|---|---|
| Database gặp lỗi lưu trữ EBS | Bổ sung IAM role cho EBS CSI driver và StorageClass `gp2` |
| Backend chạy sai file và cổng trong Dockerfile | Chạy `server.js`, khai báo cổng 5000 |
| Cấu hình ALB Ingress chưa phù hợp | Chuyển sang NGINX Ingress và gỡ phần ALB |

### Dịch vụ AWS liên quan:

| Dịch vụ | Vai trò trong dự án | Tài liệu |
|---|---|---|
| Amazon VPC | Mạng public/private trên 2 AZ | [AWS Docs](https://docs.aws.amazon.com/vpc/) |
| Amazon EKS | Chạy ứng dụng trên Kubernetes | [AWS Docs](https://docs.aws.amazon.com/eks/) |
| Amazon EBS | Lưu dữ liệu MySQL | [AWS Docs](https://docs.aws.amazon.com/ebs/) |

### Kết quả đạt được:

- Hoàn thành luồng CI/CD đến Argo CD với hai repository.

### Kế hoạch tuần tiếp theo:

- Theo dõi tài nguyên cluster bằng Prometheus và Grafana.

## Hình ảnh minh chứng (21/08)

![Ứng dụng đồng bộ trên Argo CD](/images/project/argocd-apps.png)

*Ứng dụng đồng bộ trên Argo CD.*

![Email cảnh báo thử từ Alertmanager](/images/project/alert-email.png)

*Email cảnh báo thử từ Alertmanager.*
