---
date-created: 2026-11-02 21:28:16
date-modified: 2026-11-16 11:07:00
description: Generic Istio upgrade procedure designed as a general guideline for service mesh upgrades.
linter-yaml-title-alias: Istio Upgrade Procedure
metadata:
    author: "Gustavo Campos <guhcampos@users.noreply.github.com>"
    version: "1.1.0"
name: common-istio-upgrade
tags: [tech/ai/agent-skill]
status: GOOD
---

# ISTIO UPGRADE PROCEDURE

 Generic Istio Upgrade procedure designed as a general guideline. Workspaces might complement or even override this procedure with their own specific guidelines and workflows.

This process is based on the **Canary Upgrade** method of upgrading Istio recommended by Tetrate.

## RULES

- **always** verify you have access to the required tools and environments first
- **always** ensure no traffic interruptions are caused by this procedure
- **always** keep track of each step so the process can be stopped and resumed later
- **never** continue the process without verifying the success of the previous steps
- **never** continue the process if abnormal or unhealthy traffic patterns arise during it
- **never** combine, in one change/apply, both (a) creation of new routing infrastructure (target groups, listener slots, backend pools) for a routing destination that carries **no live traffic yet**, and (b) any change that repoints live traffic weight onto that destination. Always split these into separate, independently-applied and independently-verified changes.
- **always** gate any change that repoints live traffic weight onto a routing destination on **verified, live health of that destination** (registered count > 0, healthy count > 0)—checked against the real infrastructure, not only against the plan/config. Never trust that a destination is populated just because a prior step was _intended_ to populate it.
- **never** hardcode a value in shared/multi-tenant configuration on the assumption that "some other consumer already covers this" without (1) a comment recording the invariant being relied on, and (2) where possible, a check that **fails the change** (not merely warns) if that invariant breaks. A silent, advisory-only check does not satisfy this rule.

## INSTRUCTIONS

### REQUIRED INPUTS

- Kubernetes cluster name where Istio will be upgraded
- Desired version of Istio we'll upgrade to

### CHECKLIST

1. [ ] Pre-flight Checks
2. [ ] New version deployed to cluster
3. [ ] Canary / Test applications moved to new Istio Mesh
4. [ ] Ingress Traffic switched to new Istio Mesh
5. [ ] Platform / System applications moved to new Istio Mesh
6. [ ] Business applications moved to new Istio Mesh
7. [ ] Confirm no pods are running on the old Istio Mesh
8. [ ] Uninstall old version of Istio from cluster

### PRE-FLIGHT CHECKS

- Ensure Istio version compatibility with the Kubernetes Control Plane. This information can be obtained from the [Support status of Istio releases](https://istio.io/latest/docs/releases/supported-releases/#support-status-of-istio-releases) table.
- Collect cluster facts about the current state of Istio Mesh, including:
  - the current version or versions of Istio deployed
  - the number of pods currently running on each version of Istio
- Ensure all existing applications are running on either the current or the desired version of Istio - avoid running concurrent upgrades.

### DEPLOY NEW ISTIO VERSION

- Deploy the new version of Istio to the cluster using the standard procedure for the current workspace. Ask the user for clarification if a standard method is not defined.
- Make sure to not override any resources for the current Istio version, except `CustomResourceDefinitions` when these overrides can't be prevented.
- When done, verify that all Istio components for the new version are present and healthy.

### SWITCH CANARY APPLICATIONS TO NEW ISTIO MESH

- If the workspace provides a set of Canary applications, switch those to the new Istio Mesh using the standard workspace procedure. Ask the user for clarification is a standard method is not defined.
- Ensure the Canary applications are healthy, and run any workspace-provided tests to verify their connectivity is also healthy.

### SWITCH INGRESS TRAFFIC TO NEW ISTIO MESH

- Use the workspace standard procedure to gradually switch Ingress traffic to the new Istio Mesh. Ask the user for clarification if a method is not defined.
- **Before** any change that assigns nonzero live-traffic weight to a routing destination, confirm that destination already has healthy, registered members in the live infrastructure (not merely in git/Terraform state). Do not proceed on the assumption that a prior, separate step "should have" populated it—verify it directly.
- Ensure there is no service interruption during the process.
- **After every wave/step** that changes live traffic weighting, run a post-apply verification (traffic health probe, per-destination target/member health, error-rate check) and **confirm it passes before starting the next wave**. This is a hard gate, not an optional checklist item—do not queue up or start the next wave while verification is pending or failing.
- Verify that no degradation has been caused by the migration after 100% of the traffic has been moved. Use workspace provided methods of verification.

### SWITCH SYSTEM APPLICATIONS TO NEW ISTIO MESH

- Switch system-level applications to the new Istio Mesh using the workspace standard procedure. Ask the user for clarification if a method is not defined.
- At each step, ensure no traffic disruption has been caused.
- Verify that no degradation has been caused by the migration after 100% of the traffic has been moved. Use workspace provided methods of verification.

### SWITCH BUSINESS APPLICATIONS TO NEW ISTIO MESH

- Gradually switch existing business applications to the new Istio Mesh using the workspace standard procedure. Ask the user for clarification if a method is not defined.
- At each step, ensure no traffic disruption has been caused.
- Verify that no degradation has been caused by the migration after 100% of the traffic has been moved. Use workspace provided methods of verification.

### POST-FLIGHT CHECKS

- Ensure 100% of Ingress traffic is being routed through the new Istio Mesh
- Ensure all Istio-enabled pods in the cluster are running on the new Istio Mesh

### UNINSTALL OLD VERSION OF ISTIO

- Use the workspace standard procedure to uninstall the old version of Istio from the cluster.
- Take care not to remove resources belonging to the new version of Istio we just deployed.

## REFERENCES

- [Istio Upgrade and Rollback Instructions: Canary Upgrade](https://docs.tetrate.io/istio-subscription/installation/upgrade-instructions#canary-upgrade-recommended)
