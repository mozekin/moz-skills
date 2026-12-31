---
name: secure-platform
description: Docker, cloud, CI, leaked keys. Open this first, even if the task looks routine, before writing or reviewing Dockerfiles, Docker Compose, Kubernetes manifests, Terraform, cloud permissions (IAM, OIDC), firewalls, storage buckets, DNS, or a GitHub Actions workflow that uses secrets or runs pull requests, before hosting an app on a server, and at once when a key or token has leaked. Secures servers, containers, networks, cloud accounts, build pipelines, packages and secrets, and prepares you to detect and recover from a break-in. For writing Terraform or a whole deploy pipeline use terraform-and-pipelines as well; for weaknesses in the app's own code use secure-code; for proving a release went live use prove-the-deploy.
---

# Secure the platform

Good code doesn't help if the database answers strangers or the build pipeline runs their commands.

## Start with three lists

- **Reachable from the internet:** every address, port, bucket, dashboard and DNS name
- **Able to change production:** people, pipelines, keys and other companies' apps
- **Holding secrets:** hosts, pipelines, images, state files, laptops

Anything you didn't expect on a list is the first thing to fix.

## The network

### Nothing is public by accident
Only the web entry point faces the internet. Databases, caches, queues, metrics and admin dashboards don't.
- **Breaks when:** a Compose file says `"5432:5432"` on a server whose firewall is `ufw`. Docker's published ports go around it, so the database is open to everyone. Leave `ports` out, because containers on the same network don't need it, or use `"127.0.0.1:5432:5432"` (Docker 28 or later; before that, machines on the same local network could still reach it).
- **Seen:** a cluster dashboard with an admin account could be reached from the internet.
- **Check:** from a different network, `nc -zv <server> 5432`. It fails.

### Make the CDN the only way in
Otherwise anyone who finds the server's address goes around your filtering and limits. Use a tunnel, or have the server demand a client certificate that belongs to you. Allowing only the CDN's IP addresses isn't enough, because its other customers use them too. Neither is a certificate it shares between customers, which is what Cloudflare's Authenticated Origin Pulls uses until you upload your own.
- **Check:** `curl -k --resolve app.example.com:443:<server-ip> https://app.example.com/`. The connection or request is refused. Keep the `-k`, or a certificate warning can look like a refusal when the server is open.

### Deny by default inside, then prove it
A Kubernetes NetworkPolicy does nothing unless the cluster's network plugin enforces it. Use the policy below in each namespace, plus one that allows each real connection. On a live namespace it cuts traffic as soon as it's applied, so write the allow rules first, try them on a test copy, then apply everything together:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: app }
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  egress:                          # DNS only; match your cluster's own DNS setup
    - to:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } }
          podSelector: { matchLabels: { k8s-app: kube-dns } }
      ports: [{ protocol: UDP, port: 53 }, { protocol: TCP, port: 53 }]
```

- **Check:** from a pod that shouldn't have access, connect to the database. It times out. Then confirm that the app still works.

### Remove the DNS record before the thing it points to
- **Breaks when:** a deleted app or bucket leaves its DNS record behind. Someone else claims the name and serves their pages from your domain.
- **Check:** compare every record with something you still own. A record that answers may be answering from someone else.

## Containers

Run as an ordinary user, with nothing extra:

```yaml
spec:
  automountServiceAccountToken: false      # unless the app calls the Kubernetes API
  securityContext:
    runAsNonRoot: true                    # the image needs a numeric USER, such as 1000
    seccompProfile: { type: RuntimeDefault }
  containers:
    - name: web
      image: registry.example.com/web@sha256:<digest>
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true       # mount an emptyDir where it must write
        capabilities: { drop: [ALL] }
      resources: { requests: { cpu: 100m, memory: 256Mi }, limits: { memory: 512Mi } }
```

- **Make the cluster insist.** Label the namespace `pod-security.kubernetes.io/enforce: restricted`, or the next manifest can run as root. The label doesn't cover the read-only filesystem, token, limits or digest, so check those in review. It acts on pods, so a Deployment that breaks the rule is accepted and its pods never start. Try `kubectl label --dry-run=server --overwrite ns app pod-security.kubernetes.io/enforce=restricted` first to see what would be refused.
- **Creating pods means reading secrets.** Anyone who can start a pod in a namespace can mount its secrets. Give that right as carefully as the secrets themselves.
- **Ingress NGINX is retired** (`kubernetes/ingress-nginx`, not F5's similarly named controller) and has had no security fixes since March 2026. Move to a maintained controller.

## Access to the cloud

### Let the pipeline sign in without a stored key
Use OIDC, so each run gets access that expires. The trust rule must name one repository and one branch or environment:

```json
"Condition": { "StringEquals": {
  "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
  "token.actions.githubusercontent.com:sub": "repo:acme@123456/shop@456789:environment:production"
} }
```

- **GitHub changed this format.** Repositories created, renamed or transferred after 15 July 2026 include the numeric ids shown. Older ones use `repo:acme/shop:environment:production`. Don't loosen it with `*` when sign-in fails. Check that the job has `permissions: id-token: write`, then print the real value in a step:

  ```bash
  curl -sS -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=sts.amazonaws.com" |
    jq -r '.value | split(".")[1] | gsub("-";"+") | gsub("_";"/") | @base64d | fromjson | .sub'
  ```

- **An environment replaces the branch** in that value. Limit the environment to `main` in the repository's settings (private repositories need a paid plan for this), or a run from any branch can use it. For a branch rule instead, leave `environment` out of the job and end the value with `:ref:refs/heads/main`.
- **Give the role only what the deploy does,** on the resources it touches. No `"Action": "*"`, and no right to create users. If it has to create roles, a permissions boundary limits every one it makes.
- **To set up the whole route,** with separate roles for planning, applying and releasing, use `terraform-and-pipelines`.

### Keep strangers' code away from your secrets
A pull request can change build scripts, tests and dependencies, so running it is running a stranger's program.
- Test pull requests with `on: pull_request`, `permissions: { contents: read }` and no secrets. Don't check out their code under `pull_request_target`.
- Never put text a stranger can write, such as `${{ github.event.pull_request.title }}` or a branch name, inside `run:`. It runs as a command. Pass it through `env:` and quote the variable.
- Don't share a build cache between pull requests and releases. A poisoned cache ends up in the release.
- `terraform plan` runs code as well. Give it a read-only role, and don't run it for forks. Reading still includes the secrets in state, so someone should read the change before the plan runs.
- **Seen:** a build token was available to every step until it was limited to the one that used it.

### Separate production
Use a different account or project for production, with sign-in through a second factor and no shared logins. Set a spending alert, because a stolen key often shows up there first.

## Secrets

- **Not in images.** `ARG` and `ENV` values stay in the image, so use a build secret (`RUN --mount=type=secret`). Put `.env` and `.git` in `.dockerignore`. `docker history --no-trunc <image>` shows the commands but not copied files, so look inside the finished image too.
- **Not in Terraform state by surprise.** `sensitive = true` hides a value on screen, but it's still in the state and plan files. Where the provider offers write-only arguments, use those (they need Terraform 1.11 or later), and lock down who can read state.
- **Not on command lines.** **Seen:** a deploy passed secrets as `sudo` arguments, and its log kept every value.
- **Only where they're used.** **Seen:** an app was given an API key that nothing in it read.
- **Changed means restarted.** **Seen:** a secret was updated, but running copies kept the old one until they were restarted. After a change, restart, then prove that the old value is refused.

## Packages and build tools

- Install from the lockfile with scripts off (`npm ci --ignore-scripts`), then run `npm rebuild <package>` for the few that need theirs, plus any setup script of your own.
- Wait a few days before taking new versions. In recent npm versions, set `min-release-age`. Most hijacked releases are caught quickly. Don't wait for a fix to a serious flaw you're exposed to: read the change, then let that one package through (`min-release-age-exclude`).
- Pin each pipeline action to its full commit hash, or use GitHub's lockfile (`gh actions-lock`), which also covers the actions they call. The lockfile leaves out reusable workflows and container images, so pin those yourself. Tags can be moved. That includes security scanners.
- Review `.claude`, `.vscode`, git hooks and similar files as code. They can run commands when someone opens the project.
- A clean audit covers only flaws that have been published. It won't show a package that was hijacked this morning.

## If a key has leaked

Deleting the commit doesn't help. Assume it was copied within minutes. In this order:

1. **Switch the key off now.** If that breaks something, that's still better than leaving it on. A pipeline that signs in with OIDC has no key, so cut off its roles instead. The commands are in `terraform-and-pipelines`, under "If it looks like an attack".
2. **End what it opened.** Sessions it already started can outlive the key, so revoke those too.
3. **See what it did.** Check the provider's log from the moment it leaked, in every region. Look for new users, keys, roles, servers and forwarding rules, which are how someone keeps a way back in.
4. **Replace everything it could read,** not only the key. List what its permissions reach: the secret store, settings, databases, files with keys in them. Change those together, because a half-finished change lets them read the new values.
5. **Find how it got out,** close that, and turn on push protection so the next one is stopped.
6. **Check whether people's data was reached.** You may have a legal deadline for telling them, so raise it with the owner the same day.

## Before it happens

- Keep logs where someone with production access can't delete them. Cloud providers often leave out file reads by default, including AWS CloudTrail for S3, so turn that on for private buckets.
- Keep one backup that nobody can delete early, including an admin.
- Alert on new admin users, new keys, logs being switched off and unusual spending.
- Write down who to call, and how to switch off each key.

## By architecture

**3-tier:** three zones. The internet reaches the web tier, the web tier reaches the application tier, and only the application tier reaches the database.

**Microservices:** give each service its own identity, secrets, database user and network rules, so one break-in stays in one service.

## Finish

Report what the internet can reach, who can change production, and what you tried from outside. Give the exact command for anything the person must run. Don't change firewall, access or DNS settings on a live system, or switch off a key, unless they've asked you to. Say what you couldn't see.
