---
date created: 2026-09-03 13:08:24
date modified: 2026-09-04 10:28:18
date-created: 2026-11-02 21:28:16
date-modified: 2026-11-08 16:36:16
description: Writing documentation for projects, systems or logging work, including README files, plans, specs, skills and technical docs.
metadata: '{"author":"Gustavo Campos","version":"1.0.0"}'
name: guhcampos-writing-documentation
tags:
  [
    tech/ai/agent-skill,
    tech/practices/technical-documentation,
    tech/practices/technical-writing,
  ]
---

# WRITING DOCUMENTATION

## Guiding Principles

These apply to writing **all** technical documents:

- Documentation describes how things **are**, don't use it to log transient facts or events.
- **Always** write documentation in `ASD-STE100` English, unless instructed otherwise.
- **Always** stick to each project's standards, patterns and guidelines.
- **Never** create new documentation files in the root of a project, such as `README.md`,
  `AGENTS.md` or `DESIGN.md` without human consent.

## README.md

The root `README.md` of a project _should_ describe:

- the purpose of the project: _what_ the project _is_.
- how to use the project: obtain, install, deploy or execute it, as required.
- how to contribute to the project: required tools, technology, permissions - or a link to a
  `CONTRIBUTING.md` file if there is one.

`README.md` files in deeper directories of a project _should_ describe:

- the purpose of that directory: _why_ it exists and what it's supposed to contain.
- how to use the contents of that directory, when it can't be inferred from the overall project context.
- instructions on how to contribute content to that directory - including what **not** to contribute
  there, when applicable.

### THINGS TO AVOID

- **Do not** add `README.md` files to every directory within a project, they _should_ only be
  created when that directory's purpose is not obvious or well-known.

A `README.md` file **is not** the place for:

- live state recording and fact collection: this information does not belong in technical documentation.
- change recording or justification: these belong into `CHANGELOG.md` or Issue Tracking.
- Decision logs: these belong into `DESIGN.md`, `SPECS.md` or specialized documentation, or Issue Tracking.
- Lists of files and directories: these can be easily discovered by users and agents and don't need
  to be documented.

## AGENTS.md

The `AGENTS.md` _should_ not be modified by agents, unless explicitly instructed otherwise.

If tasked to edit an `AGENTS.md` file, follow these guidelines:

- Use imperative language. Keep your sentences short and objective.
- **Do not**

## CHANGELOG.md

Changelogs are generally standardized per-project. You **must** follow the project guidelines when available.

## CODE COMMENTS

Comments in code _should_ be kept to a minimum. They _should_ only exist to explain **why** a
particular piece of code deviates from a known standard or breaks the reader expectation.

## SPECS

Specifications

## AGENT SKILLS
