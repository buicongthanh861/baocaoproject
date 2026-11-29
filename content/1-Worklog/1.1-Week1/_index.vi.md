
---
title: "Nhật ký tuần 1"
date: 2026-08-10
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Thời gian:** 10/08/2026 - 15/08/2026

**Chương trình:** First Cloud AI Journey (FCAJ)

### Mục tiêu tuần 1:

- Hoàn thiện bước build, quét và đẩy Docker image trong pipeline.

### Công việc trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| 5 | Bổ sung Trivy và bước push Docker image | 13/08/2026 | 13/08/2026 | [Trivy](https://trivy.dev/) |
| 6 | Đẩy image lên ECR; gỡ lỗi OIDC, chuyển sang access key; sửa Dockerfile | 14/08/2026 | 14/08/2026 | [GitHub Actions](https://docs.github.com/actions) |

### Công cụ sử dụng:

GitHub Actions, Docker, Trivy, Amazon ECR, MySQL.

### Chi tiết thực hiện:

- Pipeline `qa-cicd.yaml` chạy khi push vào nhánh `qa`.
- Hai job build image riêng cho backend và frontend, gắn tag theo commit SHA và `latest`.
- Trivy quét image ở mức HIGH, CRITICAL và lưu báo cáo thành artifact.
- Frontend dùng Dockerfile nhiều giai đoạn: build bằng Node 18, chạy bằng Nginx.

### Khó khăn và cách xử lý:

| Khó khăn | Cách xử lý |
|---|---|
| Cấu hình OIDC với AWS lỗi (provider, trust relationship) | Tạm chuyển sang dùng access key lưu trong GitHub Secrets; ghi nhận cần quay lại OIDC |
| Dockerfile frontend sai thư mục đầu ra | Sửa từ `dist` sang `public` |

### Dịch vụ AWS liên quan:

| Dịch vụ | Vai trò trong dự án | Tài liệu |
|---|---|---|
| Amazon ECR | Lưu trữ Docker image của frontend và backend | [AWS Docs](https://docs.aws.amazon.com/ecr/) |
| AWS IAM | Cấp quyền cho pipeline; tìm hiểu OIDC | [AWS Docs](https://docs.aws.amazon.com/iam/) |

### Kết quả đạt được:

- Pipeline đẩy được image lên Amazon ECR.

### Kế hoạch tuần tiếp theo:

- Tách hạ tầng sang repository riêng và đồng bộ bằng Argo CD.
