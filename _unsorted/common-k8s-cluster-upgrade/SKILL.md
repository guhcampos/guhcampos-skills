---
date created: 2026-05-15 12:39:46
date modified: 2026-10-20 12:50:39
date-created: 2026-11-02 21:28:16
date-modified: 2026-11-05 18:27:40
description: Generic Kubernetes and EKS cluster upgrade procedure for platform engineering workflows.
metadata:
    author: "Gustavo Campos"
    version: "1.0.0"
name: common-k8s-cluster-upgrade
tags: [tech/ai/agent-skill]
---

# K8S CLUSTER UPGRADE

## INSTRUCTIONS

### REQUIRED INPUTS

- cluster name to be upgraded, along with any disambiguation information required like region or cloud platform, when not determined by the workspace context
- the version of Kubernetes to upgrade to

### PRE-FLIGHT CHECKS

#### ENSURE COMPONENT COMPATIBILITY

You **must** make sure all system components are compatible with the new version **before** upgrading the Kubernetes control plane.

- EKS add-ons when applicable
- Calico, Cilium and other Network Components
- Ingress Controllers

##### ISTIO

Compatibility can be verified in the [Istio Support Status Table](https://istio.io/latest/docs/releases/supported-releases/#support-status-of-istio-releases).

##### KARPENTER

Compatibility can be verified in the [Karpenter Compatibility Matrix](https://karpenter.sh/docs/upgrading/compatibility/#compatibility-matrix).
