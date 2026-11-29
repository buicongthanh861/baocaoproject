---
title: "Nhật ký tuần 5"
date: 2026-08-10
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Thời gian:** 03/09/2026 - 08/09/2026

> ⚠️ Bản nháp, cần xác nhận lại nội dung và ngày.

**Chương trình:** First Cloud AI Journey (FCAJ)

### Mục tiêu tuần 5:
* Ổn định lưu trữ và trạng thái Terraform

### Công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| 5 | Phân tích lỗi PVC Pending do EBS CSI driver IRSA | 03/09/2026 | 05/09/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/) |
| 2 | Xử lý Terraform state drift | 07/09/2026 | 08/09/2026 | [Terraform](https://developer.hashicorp.com/terraform/docs) |

### Công cụ sử dụng:
Terraform, EBS CSI Driver, IRSA

### Chi tiết thực hiện:
* Kiểm tra trạng thái PVC, Pod và sự kiện bằng `kubectl describe`
* Đối chiếu IAM role, OIDC provider và service account của EBS CSI

### Khó khăn và cách xử lý:
| Khó khăn | Cách xử lý |
|---|---|
| PVC ở trạng thái Pending | Sửa cấu hình IRSA của EBS CSI driver, khai báo `depends_on` |
| Terraform state drift | Dùng `resolve_conflicts_on_update = "OVERWRITE"`, xóa state thủ công khi cần |

### Dịch vụ AWS liên quan:
| Dịch vụ | Vai trò trong dự án | Tài liệu |
|---|---|---|
| AWS IAM | IRSA cho service account | [AWS Docs](https://docs.aws.amazon.com/iam/) |
| Amazon EBS | Cấp phát volume cho PVC | [AWS Docs](https://docs.aws.amazon.com/ebs/) |

### Kết quả đạt được:
* PVC được cấp phát ổn định

### Kế hoạch tuần tiếp theo:
* Kiểm thử lại toàn bộ quy trình
