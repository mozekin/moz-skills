# 3-tier checklist

Record a yes, a no or "couldn't tell" for each, with where you looked.

**Between browser and server**
- Does the server repeat every rule the browser checks?
- Do data requests get a JSON refusal when signed out?
- Does a tab opened before the last release still work?

**In the application**
- Could two copies run at once? Look for sessions, limits, uploads and timers kept in memory.
- Are permissions decided in one place that every route passes through?
- Does every outside call have a time limit?
- Do slow jobs run outside the request?

**Between server and database**
- Is every query limited to the signed-in customer?
- Do lists have a maximum size?
- Do connection and query limits exist, and do all copies together fit the database's maximum?
- Can the app's database user alter tables? It shouldn't.

**In the database**
- Do unique, foreign key and check constraints back up the rules in code?
- Do the migrations alone recreate production's structure?
- When was a backup last restored?

**Dependencies and secrets**
- Does the package audit show known flaws in code that runs in production?
- Does the git history contain keys, passwords or `.env` files?
- Could one stolen key reach everything?

**Release**
- Can you tell which version is live?
- Is the way back written down, and does it handle schema changes?
