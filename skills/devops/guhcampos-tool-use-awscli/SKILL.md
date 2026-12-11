---
description: Manage AWS resources using the `aws` CLI.
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: guhcampos-tool-use-awscli
---

# TOOL USE: `aws` CLI

## AUTHENTICATION

You **should** always validate you have a valid credentials  before at the beggining of a session:

```bash
aws sts get-caller-identity
```

If no valid token exists, you **must** obtain a new one using SSO. **Do not** allow `aws` to launch
a browser window, echo the SSO URL for the user to complete sign in:

```bash
aws sso login --no-browser --use-device-code --profle <profile-name>
```

## TROUBLESHOOTING

### FIREFOX ISSUES ON MAC

Firefox may fail to launch on Mac with this error:

> Your Firefox profile cannot be loaded. It may be missing or inaccessible.

This is often not a profile corruption issue: most likely the **macOS privacy (TCC) permissions
blocked the profile directory.** A GUI app launched as a child of a shell inherits that shell's
permission context, not the context it has when started from the Dock or Finder.

#### FIX

Grant the permission to the **host application** in **System Settings → Privacy & Security**:

- **Files and Folders** → enable the browser's data folder, or
- **Full Disk Access** → add the host application.

Full Disk Access is broader than needed. Prefer the narrowest grant that works, and let the user
choose. Restart the host application afterwards; TCC permissions are read at launch.
