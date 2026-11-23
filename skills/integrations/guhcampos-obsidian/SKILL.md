---
author:
  - '{"author":"Gustavo Campos","version":"1.2.0"}'
date-created: 2026-11-07 11:31:18
date-modified: 2026-11-16 15:42:37
descri: Use to access any Obsidian Vaults or when requested to interact with Obsidian.
name: guhcampos-obsidian
tags: [organization/second-brain, tech/ai/agent-memory, tech/software/obsidian]
status: NEEDS-WORK
---

# GUHCAMPOS: OBSIDIAN VAULT INTEGRATION

## ACCESSING OBSIDIAN DATA

It's important to **avoid** reading and writing Obsidian data directly through the file system, because this method has serious caveats:

Reading Obsidian files directly will miss any dynamic rendering injected by Obsidian, such as the results of embedded [bases](https://obsidian.md/help/bases), and [dataview](https://github.com/blacksmithgu/obsidian-dataview) queries.

Writing files directly to an Obsidian vault folders will skip Obsidian's indexing and linking process, making the added data invisible to the rest of the Obsidian machinery.

For the reasons above: **always** prefer to use the bundled `obsidian` [CLI](https://obsidian.md/cli) to interact with a vault when it is available.

If the CLI is not available for some reason, you can request the user to setup an alternative, such as the [Local REST API](https://github.com/coddingtonbear/obsidian-local-rest-api) plugin, which includes an MCP server.

## USING AN OBSIDIAN VAULT AS LONG TERM MEMORY

You can, and _should_ use a provided Obsidian Vault as a long-term memory option and knowledge-base:

1. If user prompt and project documentation lack context for a task or decision you **need** to complete, search the Obsidian Vault **before** searching the Internet.
2. If you find valuable information resources on the Internet when working on a task, suggest the user could save a copy of that resource into the Obsidian Vault using Obsidian Clipping.
3. If you are allowed to write to sections of an Obsidian Vault, consider adding relevant information to that section when you learn anything related to such section.
