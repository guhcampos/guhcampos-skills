---
date created: 2026-04-22 12:59:42
date modified: 2026-09-04 09:28:35
description: Using the `helm` tool.
metadata:
    author: "Gustavo Campos"
    version: "1.0.0"
name: tool-use-helm
tags: [tech/ai/agent-skill, tech/software/helm, tech/software/kubernetes]
---

# TOOL USE: `helm`

## RULES

- **Never** rely on the global `$HOME/.kube/config` configuration: **all** workspaces **must** have their own `.kubeconfig`, and the `KUBECONFIG` environment variable **must** point to it.
- **Never** rely on the `current-context` from `kubectl` when executing `helm`: **always** explicitly define the `context` in the command invocation using `--kube-context`.
- **Always** explicitly define the `KUBECONFIG` environment variable in the command line when calling `helm`.

## RESOURCE MODIFICATION GUIDELINES

Run the desired `helm` command passing the relevant context and `KUBECONFIG`, you are allowed to execute any read-only commands such as `helm get` without human intervention.

Example:

```bash
KUBECONFIG=/home/username/workspace/.kubeconfig helm --kube-context some-cluster-context -n kube-system get some-chart
```

If you decide to make changes to a cluster by running commands such as `helm deploy`, `helm delete` and others, **always** ask for human confirmation first. Echo the full command you mean to execute in the prompt.
