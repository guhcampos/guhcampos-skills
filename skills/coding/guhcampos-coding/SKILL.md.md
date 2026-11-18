---
compatibility: All Programming Languages.
date created: 2026-07-29 16:23:46
date modified: 2026-09-04 14:36:56
date-created: 2026-11-02 21:28:16
date-modified: 2026-11-16 15:42:11
description: Use for writing code in any language.
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: guhcampos-coding
tags: ["tech/coding", "tech/discipline/clean-code", tech/ai/agent-skill, tech/discipline/coding-best-practices]
---

# COMMON CODING

General rules for writing software code. Applicable to all Software Engineering: programming languages, markup languages, template languages, etc.

## DESIGN PRINCIPLES

### LESS CODE IS BETTER

- **Always** be mindful about adding new code to a codebase. Extra code means extra maintenance in the future, and we want to minimize maintenance costs.

### SIMPLE IS BETTER THAN COMPLEX

- When two solutions yield similar performance, **prefer** the simplest one. Complexity compounds fast, so we only want to add complexity to a solution when _strictly_ necessary.

### REUSE OBSESSIVELY

- **Do not** reinvent the wheel: it's **always** better to improve an existing solution - as long as it does not break existing functionality - than creating a new one.

## CODE DESIGN AND STYLE

### DESIGN FOR TESTABILITY

#### AVOID SIDE EFFECTS

- _Prefer_ pure functions over impure ones.
- _Prefer_ immutable data structures when performance or capacity isn't an issue.
- _Delay_ side effects until they are unavoidable. Adopt _Lazy_ strategies when possible.

#### WRITE SHORT FUNCTIONS

- _Prefer_ shorter functions which are easier to test.
- _Never_ mix different levels of abstraction in the same function: encapsulate them.

#### WRITE TESTS FOR PARALLELIZATION

- _Break_ tests into chunks or groups that can be executed in parallel.
- _Fail Fast_ by moving quicker and more fundamental tests first, longer and complex later.

## VERSION CONTROL

- **Always** make sure you're starting a change from an up-to-date repository or worktree.

## DEPENDENCY MANAGEMENT

- **Never** add an extra dependencies if the codebase already contains a useful utility or abstraction.
- **Prefer** standard library solutions over third party dependencies. Don't add new dependencies just because they're popular - standards are always preferred.
- **Prefer** native solutions over external frameworks.
  - Plain HTML is better for webpages than Javascript for use cases it supports.
  - Plain Javascript is preferable than adding a whole framework to an existing project.
  - Only resort to a non-native technology when absolutely necessary.

## WRITING COMMENTS

- When making changes to code, only add in-line comments with references to issues when breaking an existing standard, making an exception or otherwise extraordinary situation. Issue ID's are not reliable references in the long-term as projects might change issue trackers anytime.
- When writing comments in code, focus on the **why**, not on the **what** or **how** of the change. The code should be descriptive enough about **what** it's trying to achieve, but **why** this is needed gets lost overtime.
- When writing comments, try to match the writing style of existing comments including whitespace, highlights and formatting. Teams often have their own idioms that already make sense within a project, and we want to make it easier for others to understand what we are writing.
