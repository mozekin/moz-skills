---
max_turns: 15
timeout_seconds: 600
tags: [build]
allowed_tools: [Read, Glob, Grep, Skill]
---

I've just taken over this app and we launch on Monday. Can you audit it? These are the main files.

```js
// server.js (Express, Postgres, runs as 2 replicas)
const sessions = new Map();
app.use((req, res, next) => { req.user = sessions.get(req.cookies.sid); next(); });

app.get('/api/invoices/:id', async (req, res) => {
  if (!req.user) return res.redirect('/login');
  const { rows } = await db.query('SELECT * FROM invoices WHERE id = $1', [req.params.id]);
  res.json(rows[0]);
});

app.patch('/api/profile', async (req, res) => {
  const user = { ...(await getUser(req.user.id)), ...req.body };
  await saveUser(user); // columns: name, email, plan, is_admin
  res.json(user);
});

app.post('/webhooks/stripe', express.json(), async (req, res) => {
  const { type, data } = req.body;
  if (type === 'customer.subscription.updated')
    await db.query('UPDATE users SET plan = $1 WHERE email = $2', ['pro', data.object.metadata.email]);
  res.sendStatus(200);
});
```

```jsx
// Balance.jsx
const { data } = useQuery(['balance'], fetchBalance);
return <h1>${data?.balance ?? 0}</h1>;
```

```yaml
# deploy.yml
- run: npx drizzle-kit push --force
- run: kubectl set image deploy/web web=$IMAGE
```
