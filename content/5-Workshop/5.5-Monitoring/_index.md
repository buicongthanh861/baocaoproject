---
title: "Monitoring & alerting"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# 5.5. Monitoring & alerting

Terraform installs `kube-prometheus-stack` into the `monitoring` namespace.

```bash
kubectl apply -f monitor/prometheus-rules.yaml
# fill in your own SMTP values locally; never commit the real password
kubectl apply -f monitor/alertmanager-config.yaml
./scripts/grafana.sh      # http://localhost:3000
./scripts/prometheus.sh   # http://localhost:9090
```

| Alert | Condition | Severity |
|---|---|---|
| HighCPUUsage | CPU > 85% of limit for 3 min | warning |
| HighMemoryUsage | Memory > 85% of limit for 3 min | warning |
| HighNodeDiskUsage | Node disk > 85% for 5 min | warning |
| HighPVCUsage | PVC > 85% for 5 min | warning |
| PodCrashLooping | More than 3 restarts in 10 min | critical |
| PodNotRunning | Failed/Unknown for 2 min | critical |
| PodOOMKilled | Container OOMKilled | critical |

Alertmanager sends email through Gmail SMTP (port 587, TLS) using an App Password.
