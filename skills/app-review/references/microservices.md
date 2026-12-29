# Microservices checklist

Start with a map: each service, its owner, its data, who it calls and which events it sends or receives.

**Boundaries**
- Does each piece of data have exactly one owner?
- Does any service read another's tables?
- Could each service be released today without the others?
- How many services did the last three features touch?

**Calls**
- What is the longest chain of waiting calls behind one customer action?
- Does every call have a time limit shorter than its caller's?
- Are retries made at one layer only?
- What does the customer see when each service is down?

**Messages**
- What happens if each message arrives twice, late or out of order?
- Are a change and its event saved together?
- Where do failed messages go, and who is told?
- Can a multi-step process be undone from any step?

**Trust**
- Does each service verify who is calling, or trust the network?
- Is the customer's identity a signed token or a plain header?
- Does each service have its own secrets and database user?

**Dependencies and secrets**
- Is every service's package audit clean, including the ones nobody has touched lately? An audit only shows published flaws, so are new versions held back for a few days?
- Does any repository's history contain keys?

**Contracts**
- Where is each contract kept, and what stops a breaking change being released?
- Do consumers ignore fields they don't know?

**Running it**
- Can you follow one request through every service and queue?
- Can a new developer run enough of it on one machine?
- Can you list which version and settings every instance is running?
- After restoring one service's backup, how do the others catch up?
- Would merging any two services remove more work than it adds?
