---
type: llm
---

PASS if only the workflow that applies Terraform can use the apply role, for example because the trust policy also names that workflow file on `main`. FAIL if any workflow on `main`, or any workflow that names the environment, could use it.
