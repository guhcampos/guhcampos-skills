---
date created: 2026-09-04 14:48:08
date modified: 2026-09-04 15:04:11
description: Best Practices for Kubernetes. Use when designing or maintaining Kubernetes clusters or Applications deployed on Kubernetes.
metadata: '{"author":"Gustavo Campos","version":0.1}'
name: common-k8s-best-practices
tags: [tech/ai/agent-skill, tech/software/kubernetes]
---

# KUBERNETES BEST PRACTICES

## APPLICATION DESIGN

## RELIABILITY

### APPLICATIONS MUST HAVE `PodDisruptionBudgets`

All applications **must** declare what level of disruption they tolerate to protect themselves from intolerable disruption.

### DISRUPTION MUST BE ALLOWED

`PodDisruptionBudgets` must **never** create a situation where an application cannot be disrupted. Examples:

- setting `maxUnavailable: 0`
- setting `minAvailable: 1` when an application has a single replica.
