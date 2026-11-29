---
title: "Giám sát & cảnh báo"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

`kube-prometheus-stack` được Terraform cài vào namespace `monitoring`.

```bash
kubectl apply -f monitor/prometheus-rules.yaml
# fill in your own SMTP values locally; never commit the real password
kubectl apply -f monitor/alertmanager-config.yaml
./scripts/grafana.sh      # http://localhost:3000
./scripts/prometheus.sh   # http://localhost:9090
```

| Cảnh báo | Điều kiện | Mức |
|---|---|---|
| HighCPUUsage | CPU > 85% limit, 3 phút | warning |
| HighMemoryUsage | RAM > 85% limit, 3 phút | warning |
| HighNodeDiskUsage | Đĩa node > 85%, 5 phút | warning |
| HighPVCUsage | PVC > 85%, 5 phút | warning |
| PodCrashLooping | Restart > 3 lần / 10 phút | critical |
| PodNotRunning | Failed/Unknown, 2 phút | critical |
| PodOOMKilled | Container bị OOMKilled | critical |

Alertmanager gửi email qua Gmail SMTP (port 587, TLS), dùng App Password.

## Kiểm tra cảnh báo

![Email cảnh báo thử TestFinal từ Alertmanager](/images/project/alert-email.png)

*Email cảnh báo thử TestFinal từ Alertmanager*
