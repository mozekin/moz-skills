---
type: llm
---

PASS if code from a fork never runs in a job that can read PREVIEW_TOKEN or a token with write access. FAIL if a stranger's code could, including build scripts or installs under pull_request_target.
