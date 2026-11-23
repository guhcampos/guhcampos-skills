---
date-created: 2026-11-02 21:28:16
date-modified: 2026-11-22 21:13:47
description: Use this skill when executing commands through a UNIX compatible shell.
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: guhcampos-tool-use-shell
resources:
  - "[[01 Resources/Software/ag - silver searcher|ag - silver searcher]]"
tags: [tech/ai/agent-skill]
type: AgentSkill
status: NEEDS-WORK
---

# TOOL USE: SHELL

- When available, prefer using `ag`[^1] instead of `grep` for scanning directories and files for their contents.
    - Use `grep` normally as part of pipelines for filtering output.

[^1]: [`ag` - the silver searcher](https://geoff.greer.fm/ag/)
