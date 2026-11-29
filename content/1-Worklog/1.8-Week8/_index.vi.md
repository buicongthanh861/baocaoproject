---
title: "Nhật ký tuần 8"
date: 2026-08-10
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Thời gian:** 21/09/2026 - 26/09/2026

> ⚠️ Bản nháp, cần xác nhận lại nội dung và ngày.

**Chương trình:** First Cloud AI Journey (FCAJ)

### Mục tiêu tuần 8:
* Đánh giá kết quả quét và hướng cải thiện

### Công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| 2 | Rà soát báo cáo GitLeaks, Checkov, Trivy | 21/09/2026 | 24/09/2026 | [Trivy](https://trivy.dev/) |
| 6 | Kiểm tra quyền IAM và cách quản lý secret | 25/09/2026 | 26/09/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/) |

### Công cụ sử dụng:
GitLeaks, Checkov, Trivy, AWS IAM

### Chi tiết thực hiện:
* Đọc báo cáo artifact của từng công cụ quét
* Ghi nhận các bước quét đang dùng `--exit-code 0` nên chưa chặn pipeline
* Kiểm tra cách lưu mật khẩu trong Helm values và Secret

### Dịch vụ AWS liên quan:
| Dịch vụ | Vai trò trong dự án | Tài liệu |
|---|---|---|
| AWS IAM | Rà soát quyền truy cập | [AWS Docs](https://docs.aws.amazon.com/iam/) |
| Amazon ECR | Rà soát bảo mật image | [AWS Docs](https://docs.aws.amazon.com/ecr/) |

### Kết quả đạt được:
* Có danh sách hạng mục cần cải thiện

### Kế hoạch tuần tiếp theo:
* Tổng hợp hạn chế và hướng phát triển
