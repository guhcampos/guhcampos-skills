---
date-created: 2026-11-16 14:59:10
date-modified: 2026-11-18 17:14:01
description: Manage AWS resources using the `aws` CLI.
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: guhcampos-tool-use-awscli
tags: [tech/ai/agent-skill, tech/software/aws, tech/software/granted, tech/software/k9s, tech/software/kubernetes, tech/software/os/macos]
status: GOOD
---

# TOOL USE: `aws` CLI

## AUTHENTICATION

I often have to manage resources in multiple AWS accounts. To enable quickly switching between them, we leverage [granted](https://docs.granted.dev/getting-started/), which allows us to manage the authorization context of different profiles using environment variables.

### HOW TO START A SESSION

If you already know what `aws` profile you want, just use `assume`:

```bash
    assume <PROFILE_NAME>
```

If there's no valid authentication token for that profile, an SSO browser window will open, make sure the user authenticates correctly before proceeding.

> [!hint]
> Print the authentication URL to the chat as a clickable link if possible, so the user can re-open a missed window.

If you _don't_ know what profile you should use, `assume` provides an interactive selector when called without arguments.

### VALIDATING SESSION

You **should** always validate you have a valid session before executing any commands:

```bash
   aws sts get-caller-identity
```

### TROUBLESHOOTING

#### AUTHENTICATION / AUTHORIZATION ISSUES

Run these in order. Stop at the first failure.

```bash
# 1. Does the profile resolve at all?
assume <PROFILE-NAME> --pass-through 2>&1 | head -20

# 2. Is an SSO session cached for the start URL?
granted sso-tokens

# 3. What browser will Granted launch, and from what path?
granted browser
grep -E "DefaultBrowser|CustomBrowserPath|CustomSSOBrowserPath" ~/.granted/config

# 4. Read the failure in Granted's own log. It prints the device-authorisation URL.
tail -40 ~/.granted/log | python3 -c 'import sys,json
for line in sys.stdin:
    try: print(json.loads(line).get("ts",""), json.loads(line).get("msg",""))
    except Exception: print(line.rstrip())'
```

#### FIREFOX ISSUES ON MAC

Firefox may fail to launch on Mac with this error:

> Your Firefox profile cannot be loaded. It may be missing or inaccessible.

This is often not a profile corruption issue: most likely the **macOS privacy (TCC) permissions blocked the profile directory.** A GUI app launched as a child of a shell inherits that shell's permission context, not the context it has when started from the Dock or Finder.

##### FIX

Grant the permission to the **host application** in **System Settings → Privacy & Security**:

- **Files and Folders** → enable the browser's data folder, or
- **Full Disk Access** → add the host application.

Full Disk Access is broader than needed. Prefer the narrowest grant that works, and let the user choose. Restart the host application afterwards; TCC permissions are read at launch.
