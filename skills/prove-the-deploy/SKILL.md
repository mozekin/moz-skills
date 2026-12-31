---
name: prove-the-deploy
description: Deploys, CI/CD, rollbacks. Open this first, even if the task looks routine, before writing or changing a CI/CD pipeline, GitHub Actions deploy job, release script, Kubernetes rollout or rollback, and before deploying. Proves that migrations applied and the new version is really live, instead of trusting a green tick. Also use when a deploy passed but the change isn't live. For setting up the pipeline or its Terraform use terraform-and-pipelines as well; for launching a public website use site-launch as well; for cloud permissions, containers and network rules use secure-platform.
---

# Prove the deploy

A green pipeline means the commands finished. It doesn't mean users have the new version.

## Before release

### Check with the same build production uses
- **Seen:** a change worked in development and failed the release, because only the production build checked types.

### Build once and promote it
Test and release the same artifact, labelled with its commit. Rebuilding per environment ships something you never tested.
- **Exception:** values compiled into browser code, such as `NEXT_PUBLIC_*`, are fixed at build time. Serve them at runtime, or build per environment and test that exact build.
- **Check:** search the production bundle for the staging address.

### Lock what goes in
Keep the lockfile in version control and install only what it lists. Pin base images by digest. Pin each third-party pipeline action to its full commit hash, or use GitHub's workflow lockfile, which leaves out reusable workflows and container images.

### Handle secrets and settings carefully
- Pass secrets through standard input, a file or a secret store, not on the command line, where logs and other processes can see them. A variable doesn't hide it: `psql "$DATABASE_URL"` puts the password on the command line. Let the app's own database client read the variable instead.
- Stop before changing anything if a required value is missing or empty.
- Limit each token to the one step that needs it.
- Release only from the main branch, in a protected environment. To set that up with reviews and separate roles, use `terraform-and-pipelines`.

### Know the way back
Note the exact command, who can run it, and what happens to data written in the meantime. Go back by redeploying the previous build. Re-running an old pipeline can also re-run its migrations and settings.

## Release

1. Apply schema changes that suit both the old and new code (see data-and-migrations).
2. Start with a few users or one server, or ship the feature switched off.
3. Before widening, compare new with old over the same hour. Yesterday's numbers mislead, because traffic changes through the day.

Pick your stop signs in advance, from your own normal range: a failure rate, a response time and one business number such as completed orders. Wrong data is always a stop, however small. Deciding in the moment usually means deciding to wait and see.

Remove a feature switch once everyone has the feature. Each one left behind is a second version of the app nobody tests.

## After release: prove it

Put these checks in the pipeline as steps that can fail. Describing them in a comment or a note doesn't count.

### Prove the migration applied
A migrate command can finish successfully without applying anything.
- **Seen:** a tool stopped at a question it couldn't ask in CI and still reported success. In another release, a migration file was never registered, so it was skipped.

```ts
// Runs straight after the migrate command. Drizzle shown; most tools keep a similar table.
const files = readdirSync('migrations').filter((f) => f.endsWith('.sql')).length;
const { entries } = JSON.parse(readFileSync('migrations/meta/_journal.json', 'utf8'));
const rows = await sql`select created_at from drizzle.__drizzle_migrations`;
const applied = new Set(rows.map((row) => Number(row.created_at)));
const skipped = entries.filter((entry) => !applied.has(entry.when)).map((entry) => entry.tag);
if (files !== entries.length) throw new Error('A migration file is not registered');
if (skipped.length) throw new Error(`Not applied: ${skipped.join(', ')}`);
```

### Prove the new version is live
Have the app report its commit, then wait for it. `rollout status` and a green tick only say the platform is content.

```bash
: "${APP_URL:?not set}" "${GITHUB_SHA:?not set}"
ok=0
for i in $(seq 60); do
  live=$(curl -fsS --max-time 5 "$APP_URL/api/health" | jq -r .commit) || live=none
  if [ "$live" = "$GITHUB_SHA" ]; then ok=$((ok + 1)); else ok=0; fi
  [ "$ok" -ge 10 ] && exit 0
  sleep 3
done
echo "Still serving $live, expected $GITHUB_SHA"; exit 1
```

Behind a load balancer each request reaches one instance, so repeated matches are a strong sign, not proof. With several instances or regions, list them through the platform and check each one.

### Check settings, not only code
- **Seen:** a platform restarted servers on the new version with the settings they were first started with. Two regions stayed wrong until they went idle.
- **Do:** have the app report a fingerprint of its settings, and replace any server that doesn't match.

### Check what the browser gets
Every server can be up to date while visitors still see the old site from a cache.
- Page HTML should be revalidated on each visit. Files with a hash in their name can be cached for good.
- **Check:** compare the script names in the HTML served from outside your network with those in the new build. Look for a service worker serving old files.

### Use it as a user would
Complete one real task from outside your network, once signed in and once signed out. Stay with it until normal traffic has used the change.

## By architecture

**3-tier:** migrate, then application, then web. For a while, open tabs will run old web code against the new application tier, so keep both working.

**Microservices:** release each service alone. Before release, check its contracts against the versions now live, not only the newest ones. If services must go out together, fix the contract instead of coordinating the release.

## Finish

Report the commit now live, where you confirmed it, the user task you tried and the rollback command. If anything is unconfirmed, say so and don't call the release done. Deploy only when the person has asked you to. If a pipeline deploys this project, don't go round it, even in a hurry. Write the command, say what it changes, and let a person run it. If the project's rules say not to run builds or checks, list the commands for the person to run instead.
