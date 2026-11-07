---
date created: 2026-04-22 12:59:42
date modified: 2026-09-04 09:33:03
description: Use the aws CLI. Use when interacting with AWS resources using the oficial `aws` CLI.
metadata:
  author: Gustavo Campos
  version: 1.0
name: common-tool-use-awscli
tags: [tech/ai/agent-skill, tech/software/aws]
---

# TOOL USE - `aws`

## AUTHENTICATION METHOD

We prefer using [Granted](https://docs.granted.dev/getting-started/) obtain authorizations for interacting with AWS over terminal and tool use. Always try to obtain credentials through `granted`, and offer to install and setup `granted` if it's not available in your environment before falling back to standard authentication.

## HOW TO START A SESSION

1. **Interactive selector**

   ```bash
   assume
   ```

   Choose the desired AWS profile from the list.

2. **Specific profile**

   ```bash
   assume <PROFILE_NAME>
   ```

3. **Longer session when needed**

   ```bash
   assume <PROFILE_NAME> -d 3h
   ```

## VERIFY THE SESSION

After authentication, verify credentials in the same terminal:

```bash
aws sts get-caller-identity
```

## GUIDELINES

- Credentials are session-scoped to the current terminal.
- Re-run `assume` if credentials expire.
- Authenticate before running:
    - `aws`,
    - `kubectl`,
    - `terraform plan`
    - or any other commands that require AWS credentials
- **Never** log or echo AWS credentials or tokens.
- **Never** create, edit or delete AWS resources without a user confirmation prompt.
- You are free to execute read-only commands on all AWS accounts as needed for your task.
