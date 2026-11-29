---
title: "Nhật ký tuần 6"
date: 2026-08-10
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Thời gian:** 09/09/2026 - 14/09/2026

> ⚠️ Bản nháp, cần xác nhận lại nội dung và ngày.

**Chương trình:** First Cloud AI Journey (FCAJ)

### Mục tiêu tuần 6:
* Kiểm tra khả năng tạo lại hạ tầng và phát hành

### Công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| 4 | Chạy lại terraform apply và đồng bộ Argo CD | 09/09/2026 | 11/09/2026 | [Terraform](https://developer.hashicorp.com/terraform/docs) |
| 7 | Kiểm tra pipeline từ push code đến triển khai | 12/09/2026 | 14/09/2026 | [GitHub Actions](https://docs.github.com/actions) |

### Công cụ sử dụng:
Terraform, GitHub Actions, Argo CD

### Chi tiết thực hiện:
* Chạy lại `terraform init`, `validate`, `plan`, `apply`
* Theo dõi luồng: push code, build image, cập nhật tag, Argo CD đồng bộ
* Kiểm tra resource trong namespace `frontend`, `backend`, `database`

### Dịch vụ AWS liên quan:
| Dịch vụ | Vai trò trong dự án | Tài liệu |
|---|---|---|
| Amazon VPC | Kiểm tra hạ tầng mạng sau khi tạo lại | [AWS Docs](https://docs.aws.amazon.com/vpc/) |
| Amazon EKS | Kiểm tra triển khai | [AWS Docs](https://docs.aws.amazon.com/eks/) |

### Kết quả đạt được:
* Ghi nhận thời gian triển khai và các lỗi còn lại

### Kế hoạch tuần tiếp theo:
* Viết tài liệu hướng dẫn
