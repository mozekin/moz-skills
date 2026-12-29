---
name: prove-the-deploy
description: Sets up or reviews build and release pipelines, and proves a release is really live and working rather than trusting a green tick. Use when creating CI/CD, deploying, rolling out or rolling back, handling release secrets and settings, or when a deploy passed but the change isn't live. For launching a public website use site-launch as well.
---

# Prove the deploy

A green pipeline means the commands finished. It doesn't mean users have the new version.

## Before release

### Check with the same build production uses
- **Seen:** a change worked in development and failed the release, because only the production build checked types.

### Build once and promote it
Test and release the same artifact, labelled with its commit. Rebuilding per environment ships something you never tested.

### Lock what goes in
Keep the lockfile in version control and install only what it lists. Pin base images by digest and third-party pipeline actions by commit.

### Handle secrets and settings carefully
- Pass secrets through standard input or a secret store, not on the command line, where they end up in logs.
- Stop before changing anything if a required value is missing or empty.
- Limit each token to the one step that needs it.
- Release only from the main branch, in a protected environment.

### Know the way back
Note the exact command, who can run it, and what happens to data written in the meantime. Go back by redeploying the previous build. Re-running an old pipeline can also re-run its migrations and settings.

## Release

1. Apply schema changes that suit both the old and new code (see data-and-migrations).
2. Start with a few users or one server, or ship the feature switched off.
3. Before widening, compare new with old over the same hour. Yesterday's numbers mislead, because traffic changes through the day.

Pick your stop signs in advance, from your own normal range: a failure rate, a response time and one business number such as completed orders. Wrong data is always a stop, however small. Deciding in the moment usually means deciding to wait and see.

Remove a feature switch once everyone has the feature. Each one left behind is a second version of the app nobody tests.

## After release: prove it

### Ask the running system which version it is
Expose the commit on a health endpoint, and wait until **every** instance and region reports the new one.

### Check settings, not only code
- **Seen:** a platform restarted servers on the new version with the settings they were first started with. Two regions stayed wrong until they went idle.
- **Fix that worked:** the app reports a fingerprint of its settings, and any server that doesn't match is replaced.

### Check the result, not the exit code
Read back what should have changed: the column exists, the file is served, the job is scheduled.

### Use it as a user would
Complete one real task from outside your network, once signed in and once signed out. Stay with it until normal traffic has used the change.

## By architecture

**3-tier:** migrate, then application, then web. For a while, open tabs will run old web code against the new application tier, so keep both working.

**Microservices:** release each service alone. Before release, check its contracts against the versions now live, not only the newest ones. If services must go out together, fix the contract instead of coordinating the release.

## Finish

Report the commit now live, where you confirmed it, the user task you tried and the rollback command. If anything is unconfirmed, say so and don't call the release done. Deploy only when the person has asked you to. If the project's rules say not to run builds or checks, list the commands for the person to run instead.
