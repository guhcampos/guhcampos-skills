---
date created: 2026-04-22 12:59:42
date modified: 2026-09-04 09:25:20
description: Using the Github CLI `gh`. Use to manage github PRs, Reviews, and any other interactions with Github not supported by raw `git` commands.
metadata:
    author: "Gustavo Campos"
    version: "1.0.0"
name: common-tool-use-github-cli
tags: [tech/ai/agent-skill, tech/software/github]
---

# TOOL USE: GITHUB CLI (`gh`)

## RULES

- local repository clones are not always named exactly as the repository itself, verify the repository name from `git config --get remote.origin.url` when required
- **always** use SSH to clone private repositories, ask before falling back to HTTPS

## INSTRUCTIONS

### OPENING PULL REQUESTS

When opening a Pull Request, **always** open it as a _Draft_, the user will mark it as ready after human verification.
