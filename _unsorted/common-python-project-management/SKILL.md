---
compatibility: Python projects on POSIX platforms.
date created: 2026-04-22 10:49:27
date modified: 2026-06-16 12:05:46
description: "Work on Python based projects: bootstrap, manage dependencies, refactor, general python development."
metadata:
    author: "Gustavo Campos"
    version: "1.0.0"
name: common-python-project-management
tags: [tech/ai/agent-skill]
---

# Common Python Project Management

## Usage

Use this skill when:

- Bootstrapping a new Python project.
- Modifying dependencies on an existing Python project.
- Refactoring an existing Python project.
- Adding tests to an existing Python project.

## Rules

- **Always** use `ruff` for linting, unless working on a pre-existing project that does not use it.
- **Always** use `uv` for project management, unless working on a pre-existing project that does not use it.

## Instructions

### Bootstraping New Projects

- Use Python **3.14**.
- Maintain `pyenv` compatibility by creating a `.python-version` file, even when using `uv`
- If `uv` is not available, install it using `pipx`
- Use `pytest` for testing. Ask the user if they prefer a dedicated `tests` folder or not.
- Use `src` based project layouts unless explicitly instructed not to.

### Managing Existing Projects

- Offer upgrading projects still on Python versions below **3.10**.
- Keep dependencies **sorted** in `pyproject.toml`.
- Offer to add `ruff` for linting and formatting if it's not being used
- Offer converting projects from **Poetry** to **uv** when relevant.

### Code Style

- Code Style is enforced with `ruff`.
- Lines **must** be under 120 characters in length.
- Docstrings must be in the Pandas style: `"""\nText\n"""`

### Dependency Management

- **Never** add new dependencies without explicit human confirmation.
- **Always** check for security vulnerabilities before adding or upgrading dependencies.
- **Prefer** [polars](https://pola.rs/) over [pandas](https://pandas.pydata.org/) when either library fits the task.
