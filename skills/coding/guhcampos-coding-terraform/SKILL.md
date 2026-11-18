---
compatibility: Terraform Projects, Hashicorp Terraform 1.15+
date created: 2026-06-16 11:29:14
date modified: 2026-08-24 19:04:19
date-created: 2026-11-02 21:28:16
date-modified: 2026-11-07 11:15:39
description: Work on Terraform workspaces. Create and Modify Infrastructure using Terraform. Test, Commit and Push code on Terraform based repositories.
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: guhcampos-coding-terraform
tags: ["tech/discipline/site-reliability-engineering", tech/infrastructure/cloud-infrastructure, tech/coding, tech/discipline/infrastructure-as-code, tech/ai/agent-skill, tech/software/devops, tech/software/terraform]
---

# COMMON CODING: TERRAFORM

## RULES

These rules are **enforced** and **non-negotiable**:

- **Always** ensure `terraform plan` executes correctly before pushing code for review.
- **Always** ensure the results of `terraform plan` match the expectations from the change.
- **Always** report unexpected changes in a `terraform plan` to the user and ask for a course of action.
- **Never** rely on `terraform apply -target` - all changes **must** be atomic.
  - Leverage Terraform refactoring modules such as `moved` and `removed` blocks to achieve this.
- **Never** rely on or suggest manual state editing (`terraform state <cmd>`).
  - Leverage Terraform refactoring modules such as `moved` and `removed` blocks to achieve this.
- **Always** ensure changes are formatted according to `terraform fmt` before committing code.
- **Always** split applies when a plan combines resource destruction with a live dependency that must be repointed first. For example, update dependent listener rules in a destroy-free apply, verify the dependency is gone, and remove the legacy resources in a follow-up apply.

## INSTRUCTIONS

### DEVELOPMENT LOOP

When making modifications to Terraform code, **never** assume they are correct just by interpreting the code. Instead, iterate over your changes using `terraform validate` and `terraform plan` until you have a valid plan, and ensure the output of `terraform plan` matches the intent of the changes made, as there might be infrastructure drift that can't be detected by looking only to the code.

The loop should look like:

- Make the code changes you intend for achieving the task objective.
- Run `terraform plan` and ensure it executes successfully.
- Inspect the output of `terraform plan` and ensure it matches your expectations.
- If problems surface, repeat the loop until you have a valid plan.

Make sure there are no unexpected changes or changes outside the scope of your task - **always** report to the user anything unexpected or suspicious.

### CODE STYLING

- **All** terraform code **must** be formatted with `terraform fmt` before being committed.
- If the repository contains a `pre-commit` config, it **must** be installed and executed.
- `local` blocks **should** be concentrated on a `locals.tf` file instead of spread around multiple files.
- Module version restrictions **should** favor the `~>` syntax to allow for limited dynamic upgrades.
- **All** non-local variables on a module or workspace **must** live in a `variables.tf` file.

### DOCUMENTATION

### CREATING TERRAFORM PRS

Terraform PR descriptions **must** contain the intent of the change and what modifications should be expected from the plan, so the reviewer can match the actual output of `terraform plan` with the reported intent. There's no need to add the output of `terraform plan` to the PR itself unless explicitly told to - you can assume repositories will have a CI system that provides that.

If there are any unexpected changes in the `terraform plan`, typically caused by infrastructure drift, mention these in the PR description alongside of a justification on why they are present, so a reviewer can understand the discrepancies.

When a plan includes destruction of an AWS resource that may still be referenced

by a listener, binding, or other live dependency, the PR description must state

the expected destroy count and the verification required before that phase is

applied. Do not combine that cleanup with unrelated traffic-weight changes.
