---

description: Work on Terraform workspaces. Create and Modify Infrastructure using Terraform. Test, Commit and Push code on Terraform based repositories.
metadata:
  author: Gustavo Campos
  version: 1.0.0
name: guhcampos-coding-terraform
---

# COMMON CODING: TERRAFORM

## RULES

These rules are **enforced** and **non-negotiable**:

- **Always** ensure `terraform plan` executes correctly before pushing code for review.
- **Always** ensure the results of `terraform plan` match the expectations from the change.
- **Always** report unexpected changes in a `terraform plan` to the user and ask for a course of action.
- **Always** format code with `terraform fmt` before committing code.
- **Never** rely on `terraform apply -target` - all changes **must** be atomic.
  - Leverage Terraform refactoring modules such as `moved` and `removed` blocks instead.
- **Never** rely on or suggest manual state editing (`terraform state <cmd>`).
  - Leverage Terraform refactoring modules such as `moved` and `removed` blocks instead.


## INSTRUCTIONS

When making modifications to Terraform code, **never** assume they are correct just by reading the
code. Instead, iterate over your changes using `terraform validate` and `terraform plan` until you
have a valid plan, and ensure the output of `terraform plan` matches the intent of the changes
made, as there might be infrastructure drift that can't be detected by looking only to the code.

### GENERAL DEVELOPMENT LOOP

- Make the code changes you intend for achieving the task objective.
- Run `terraform plan` and ensure it executes successfully.
- Inspect the output of `terraform plan` and ensure it matches your expectations.
- If problems surface, repeat the loop until you have a valid plan.
- When finished, execute `terraform fmt` to ensure proper formatting.

**Always** report unexpected or suspicious changes to the user.

### CODE STYLE

- **All** terraform code **must** be formatted with `terraform fmt` before being committed.
- If the repository contains a `pre-commit` config, it **must** be installed and executed.
- `local` blocks **should** be centralized on a `locals.tf` file instead of scattered around.
- Module version restrictions **should** favor the `~>` syntax to allow for limited dynamic upgrades.
- **All** non-local variables on a module or workspace **must** live in a `variables.tf` file.

### CREATING TERRAFORM PRS

Terraform PR descriptions **must** contain the intent of the change and what modifications should be
expected from the plan.

Don't add the output of `terraform plan` to the PR itself unless explicitly told to - you may assume
this is handled by Continuous Integration or Terraform Cloud.

Mention any detected state drift in the PR description. If the drift is expected, ellaborate on
_why_ it is expected and _what_ is the expected impact of the drift in the current plan.
