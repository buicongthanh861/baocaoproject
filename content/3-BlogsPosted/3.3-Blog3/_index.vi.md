---
title: "Blog 3 - Tạo Amazon EKS bằng Terraform và IRSA"
date: 2026-10-08
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

> ⚠️ Bản nháp, chưa đăng. Đăng bài xong thì bổ sung liên kết, ngày đăng và xóa dòng này.

## Bài toán
Tạo hạ tầng bằng tay khó lặp lại.

## Giải pháp
Terraform chia theo lớp: mạng, EKS, IAM/IRSA, add-on. IRSA cấp IAM role cho đúng service account, ví dụ EBS CSI driver.

## Sự cố đáng chú ý
PVC ở trạng thái Pending do cấu hình IRSA của EBS CSI driver sai.

## Bài học
* Kiểm tra OIDC provider và điều kiện `sub` của IAM role.
* Khai báo `depends_on` cho add-on phụ thuộc node group.
* Luôn xem `terraform plan` trước khi apply.
