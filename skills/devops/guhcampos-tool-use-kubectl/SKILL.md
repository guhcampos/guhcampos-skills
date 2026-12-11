---
description: Manage kubernetes resources using `kubectl`
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: guhcampos-tool-use-kubectl
---

# TOOL USE: `kubectl`

## CONFIGURATION AND CONTEXT MANAGEMENT

**Never** set the `current-context` - **always** pass an explicit `--context` to **all** `kubectl` commands.

**Never** add contexts to the root `$HOME/.kube/config`: **all** workspaces **must** have their own
`.kubeconfig`, and the `KUBECONFIG` environment variable **must always** point to the
workspace-specific config.

**Always** collect from the user which `.kubeconfig` (or which workspace) a new cluster context
should go into. Create a new `.kubeconfig` file in the root of the workspace if one does not exist.

### AWS EKS CLUSTERS USING `granted`

If the workspace uses [Granted](https://docs.granted.dev/getting-started/) to obtain AWS credentials,
override the `exec` field of the user entry added by `aws` to the `.kubeconfig`, replacing the call
to `aws` with a call to `assume`:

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

Build the desired `kubectl` command by:

- prepending the appropriate `KUBECONFIG` environment variable
- explicitly setting the context for each command with `--context`

**Example**:

```bash
KUBECONFIG=/home/<username>/<workspace>/.kubeconfig kubectl --context some-cluster-context -n kube-system get pods
```

You are **only** allowed to execute **read-only** commands such as `kubectl get`, `kubectl logs`
and `kubectl describe` without human intervention.

You **must** ask for a human confirmation prompt **before** executing commands with side-effects,
such as `kubectl apply`, `kubectl delete` and others - even if your credentials allow you them.

## IMPORTANT

- **Always** prepend the appropriate `KUBECONFIG` environment variable.
- **Never** rely on the `current-context` for executing `kubectl`.
- **Always** call `kubectl --context <cluster-context>` explicitly.
