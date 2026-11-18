---
date created: 2026-04-22 12:59:42
date modified: 2026-09-04 09:50:03
date-created: 2026-11-02 21:28:16
date-modified: 2026-11-18 16:50:50
description: | 
    Manage kubernetes resources using `kubectl`.
    Manage `kubectl` configuration and context.
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: common-tool-use-kubectl
tags: [tech/ai/agent-skill, tech/software/kubectl, tech/software/kubernetes]
---

# TOOL USE: `kubectl`

## MANAGE `kubectl` CONFIGURATION AND CONTEXTS

**Never** add contexts to the root `$HOME/.kube/config`:

- **All** workspaces **must** have their own `.kubeconfig`, and
- the `KUBECONFIG` environment variable **must** point to it when working in that workspace.

**Always** collect from the user which `.kubeconfig` (or which workspace) a new cluster context should go into. Create a new `.kubeconfig` file in the root of the workspace if one does not exist.

### FOR AWS EKS CLUSTERS

If the workspace uses [Granted](https://docs.granted.dev/getting-started/) to obtain AWS credentials, override the `exec` field of the user entry added by `aws` to the `.kubeconfig`, replacing the call to `aws` with a call to `assume`:

```yaml
- name: arn:aws:eks:...:cluster/<CLUSTER_NAME>
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1beta1
      args:
        [
          "<PROFILE_NAME>",
          "--exec",
          "aws --region <CLUSTER_REGION> eks get-token --cluster-name <CLUSTER_NAME>",
        ]
      command: assume
      env:
        - name: GRANTED_QUIET
          value: "true"
        - name: FORCE_NO_ALIAS
          value: "true"
      interactiveMode: IfAvailable
      provideClusterInfo: false
```

reference: <https://docs.granted.dev/recipes/eks/>

## EXECUTING `kubectl` COMMANDS

Build the desired `kubectl` command prepending the appropriate `KUBECONFIG` environment variable and explicitly set the context for each command with `--context`.

Example:

```bash
KUBECONFIG=/home/<username>/<workspace>/.kubeconfig kubectl --context some-cluster-context -n kube-system get pods
```

You are allowed to execute **any read-only** commands such as `kubectl get`, `kubectl logs` and `kubectl describe` without human intervention.

You **must** ask for a human confirmation prompt **before** executing commands with side-effects, such as `kubectl apply`, `kubectl delete` and others.

## IMORTANT

- **Always** prepend the appropriate `KUBECONFIG` environment variable.
- **Never** rely on the `current-context` for executing `kubectl`.
- **Never** set the `current-context` when executing `kubectl`.
- **Always** call `kubectl --context <cluster-context>` explicitly.
