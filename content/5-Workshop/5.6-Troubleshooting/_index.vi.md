---
title: "Xử lý sự cố"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# 5.6. Xử lý sự cố

| Sự cố | Nguyên nhân | Cách xử lý |
|---|---|---|
| PVC ở trạng thái Pending | EBS CSI driver cấu hình IRSA sai, Terraform state drift | `resolve_conflicts_on_update = "OVERWRITE"`, khai báo `depends_on`, xóa state thủ công |
| Alertmanager không gửi mail | Sai tên Secret | Đặt đúng tên Secret mà chart sử dụng |
| Gmail từ chối đăng nhập | App Password có khoảng trắng | Bỏ khoảng trắng |
