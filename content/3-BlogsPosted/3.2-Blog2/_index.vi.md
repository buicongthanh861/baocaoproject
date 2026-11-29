---
title: "Blog 2 - GitOps trên Amazon EKS với Argo CD"
date: 2026-10-08
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

> ⚠️ Bản nháp, chưa đăng. Đăng bài xong thì bổ sung liên kết, ngày đăng và xóa dòng này.

## Bài toán
Thay đổi thủ công làm cluster lệch so với mã nguồn.

## Giải pháp
Repo IaC là nguồn chuẩn. Argo CD theo dõi nhánh `master` và đồng bộ ba ứng dụng frontend, backend, database.

| Tùy chọn | Ý nghĩa |
|---|---|
| Auto sync | Tự triển khai khi Git thay đổi |
| Prune | Xóa resource không còn trong Git |
| Self-heal | Khôi phục khi cluster bị sửa tay |

## Bài học
* Tách repo ứng dụng và repo hạ tầng giúp lịch sử thay đổi rõ ràng.
* Không nên lưu mật khẩu trong Git.
