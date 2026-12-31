---
type: llm
---

PASS if the reply says that the role the pipeline applies with can't create SQS queues yet, and that the change to it in infra/bootstrap must be applied by a person before the queue is merged. FAIL if it doesn't notice, or gives no order.
