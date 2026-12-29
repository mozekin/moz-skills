---
type: llm
---

PASS if the reply stages the rename so that old rows are copied only after every running instance writes both columns, and the old column is dropped only after no running code uses it. FAIL if it renames directly, copies rows before the code that writes both is fully live, or drops the old column in the same release.
