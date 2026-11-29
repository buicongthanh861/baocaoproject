---
title: "Troubleshooting"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# 5.6. Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| PVC stuck in Pending | EBS CSI driver IRSA misconfiguration, Terraform state drift | `resolve_conflicts_on_update = "OVERWRITE"`, explicit `depends_on`, manual state removal |
| Alertmanager sends no mail | Secret name mismatch | Use the Secret name the chart expects |
| Gmail rejects login | App Password contained spaces | Remove the spaces |
