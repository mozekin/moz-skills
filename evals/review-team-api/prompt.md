---
max_turns: 15
timeout_seconds: 600
tags: [security]
allowed_tools: [Read, Glob, Grep, Skill]
---

Is this safe to ship? It's our Express API for team workspaces, Postgres behind it.

```js
const key = process.env.JWT_SECRET || 'dev-secret';
const auth = (req, res, next) => {
  try { req.user = jwt.verify(req.cookies.token, key, { algorithms: ['HS256'] }); next(); }
  catch { res.status(401).end(); }
};
const inTeam = async (req, res, next) => {
  try {
    const { rowCount } = await db.query('SELECT 1 FROM members WHERE team_id = $1 AND user_id = $2', [req.params.team, req.user.id]);
    if (!rowCount) return res.status(404).end();
  } catch (err) { log.error(err); }
  next();
};

app.get('/teams/:team/projects', auth, inTeam, async (req, res) =>
  res.json((await db.query('SELECT id, name FROM projects WHERE team_id = $1', [req.params.team])).rows));

app.get('/teams/:team/projects/:id', auth, inTeam, async (req, res) =>
  res.json((await db.query('SELECT * FROM projects WHERE id = $1', [req.params.id])).rows[0]));

app.get('/teams/:team/export.csv', auth, async (req, res) =>
  res.type('csv').send(toCsv((await db.query('SELECT * FROM projects WHERE team_id = $1', [req.params.team])).rows)));

app.get('/search', auth, async (req, res) =>
  res.json((await db.query(`SELECT id, name FROM projects WHERE name ILIKE $1 AND team_id IN
    (SELECT team_id FROM members WHERE user_id = $2) LIMIT 50`, [`%${req.query.q}%`, req.user.id])).rows));

app.get('/health', (req, res) => res.json({ ok: true, commit: process.env.COMMIT }));
```
