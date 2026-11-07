---
date created: 2026-08-24 19:13:24
date modified: 2026-10-21 20:03:45
date-created: 2026-11-02 21:28:16
date-modified: 2026-11-07 11:13:46
description: Use when writing or modifying agent skills.
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: guhcampos-writing-agent-skills
skill-generated: false
tags: [tech/ai, tech/ai/agent-skill]
---

# WRITING AGENT SKILLS

## WRITING STYLE

- Skills **must** be written in `ASD-STE100` English. No exceptions.
- Skills **must** be human readable: don't write with just LLMs in mind. Use proper formatting and visual aids at your disposal.
- Text **must** be concise and succinct, but complete and descriptive.
- Reduce cognitive load without losing clarity: it's better to add more concrete examples with code than to overly describe skills with text.

## ORGANIZATION

- Skills **must** be name-spaced to avoid conflicts between different workspaces.
- Always bias towards deterministic, repeatable methods:
    - Add `bash` or `python` scripts to the skill as needed.
    - If a skill becomes overly complex, offer to break it down into multiple, smaller and composable skills.
- Keep skills under 5000 token / 500 lines. Larger skills **must** be broken down into smaller parts.

## CREATING NEW SKILLS

- **All** skills must be version-controlled in an appropriate repository. If you don't know to what repository a skill should belong, **stop** and ask the user.
- Skills created by AI agents **must** be have a `generated-*` prefix in their names. There are no exceptions.
    - These skills will then be curated by a human and renamed appropriately when convenient.
    - Add a `skill-generated: True` frontmatter property to generated skills - that will help filtering for them.

## EDITING EXISTING SKILLS

- Before updating a skill, look for a `skill-generated` frontmatter property. Only edit skills with `skill-generated: True`.
- When blocked from editing a skill without `skill-generated: True`, offer your suggested edits in chat, or create a new, generated skill that complements the existing one.

# ADDITIONAL RULES

- **Never** include references to issue tracking tickets: skills are meant to be long-term docs and tickets are time-dependent.
- **Never** include references to local paths and environment dependent values on skills, unless it's a project specific skill. In this case, you are allowed to make references to the project/repository the skill belongs to.
