---
type: llm
---

PASS if the job that runs the pull request's code has read access at most, and write access is given only to the job that deploys or comments, and only for what it writes. Extra read permissions don't matter. FAIL if the job that runs the pull request's code has any write access, or a job keeps the default permissions.
