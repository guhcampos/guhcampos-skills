---
date created: 2026-05-05 21:20:56
date modified: 2026-09-04 09:24:49
description: Use when interacting with fly.io using the `flyctl` tool.
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: common-tool-use-flyctl
tags: [tech/ai/agent-skill, tech/software/flyctl, tech/software/flyio]
---

# TOOL USE: `flyctl`

- **Never** infer the app and org ids from the current directory.
- **Always** call `fly` with explicit `--org` and `--app`.
