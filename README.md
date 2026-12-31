# moz-skills

Skills that help Claude build web apps, 3-tier systems and microservices that hold up once real people use them.

Each rule says what to do. Where it isn't obvious, **Breaks when** says what goes wrong without it and **Check** gives a way to test it. Lines marked **Seen** describe something that really happened in an app the author built, usually a failure or a problem caught in review.

## Install

In Claude Code:

```bash
claude plugin marketplace add mozekin/moz-skills
```

```bash
claude plugin install moz-skills@moz-skills
```

Skills load by themselves when a request matches. To call one directly, type its name, such as `/moz-skills:app-review`.

**If skills don't load when they should,** Claude may not have room to see their descriptions. It shortens or hides them when you have many skills installed, or when the model has a 200K context window. Give the list more room in `~/.claude/settings.json`:

```json
{ "skillListingBudgetFraction": 0.03 }
```

That sets aside up to 3% of the context window for the list.

To install without the plugin, copy the folders you want from `skills/` into `~/.claude/skills/`. They use only the standard `name` and `description` fields; each works alone except `app-review`, which works best alongside the other skills it routes to.

## Skills

**Plan and design**

| Skill | Use it to |
|---|---|
| [plan-the-build](skills/plan-the-build/SKILL.md) | Agree a brief, a small first version and the phases after it |
| [choose-the-architecture](skills/choose-the-architecture/SKILL.md) | Decide between 3-tier, a modular monolith and microservices |
| [design-apis](skills/design-apis/SKILL.md) | Shape endpoints and events, and change them without breaking callers |

**Build**

| Skill | Use it to |
|---|---|
| [accounts-and-input](skills/accounts-and-input/SKILL.md) | Secure sign-in, permissions, uploads and AI features |
| [payments-and-access](skills/payments-and-access/SKILL.md) | Keep what people paid for and what they can use in step |
| [data-and-migrations](skills/data-and-migrations/SKILL.md) | Change schemas, import data and prove backups work |
| [connect-services](skills/connect-services/SKILL.md) | Survive slow, repeated and failed calls between systems |
| [failure-states](skills/failure-states/SKILL.md) | Handle missing, late and partial data on screen |
| [fast-pages](skills/fast-pages/SKILL.md) | Find the work a slow page doesn't need to do |

**Secure**

| Skill | Use it to |
|---|---|
| [secure-code](skills/secure-code/SKILL.md) | Find and close the holes in an app's own code, with proof |
| [secure-platform](skills/secure-platform/SKILL.md) | Lock down servers, containers, cloud, pipelines and secrets, and handle a leaked key |

**Release and run**

| Skill | Use it to |
|---|---|
| [terraform-and-pipelines](skills/terraform-and-pipelines/SKILL.md) | Write the Terraform and the pipeline, with a person approving every change to production |
| [prove-the-deploy](skills/prove-the-deploy/SKILL.md) | Confirm a release is really live |
| [see-production](skills/see-production/SKILL.md) | Explain what happened from logs, metrics and traces |
| [find-the-cause](skills/find-the-cause/SKILL.md) | Track a bug to its source |
| [site-launch](skills/site-launch/SKILL.md) | Launch or replace a public website |
| [true-claims](skills/true-claims/SKILL.md) | Check that what a site says is true |
| [app-review](skills/app-review/SKILL.md) | Review a whole app and rank what to fix |

## Where to start

- **New app:** `plan-the-build`, then `choose-the-architecture`.
- **Existing app:** `app-review`. It picks the other skills it needs, and has a checklist each for [3-tier apps](skills/app-review/references/three-tier.md) and [microservices](skills/app-review/references/microservices.md).
- **Security check:** `secure-code` for the app, `secure-platform` for what it runs on.
- **Infrastructure or a deploy pipeline:** `terraform-and-pipelines`. [What it does, how and why](#terraform-and-pipelines) is below.
- **Splitting an app into services:** `choose-the-architecture`, `design-apis`, then `connect-services`.

Your project's own instructions come first. If they say not to run tests or builds, most of the skills list the commands for you instead.

## Terraform and pipelines

### What

With [this skill](skills/terraform-and-pipelines/SKILL.md), Claude writes the Terraform that builds your infrastructure and the pipeline that releases your app. Someone other than the person who asked approves each change, and the pipeline makes it. People do the first set-up and any emergency fix by hand, using commands Claude has written for them.

It comes with:

- **19 starting files** for AWS and GitHub Actions. They cover sign-in without stored keys, separate roles with limits, a record of activity with email alarms, and the workflows that plan, apply, release and check every day.
- **A guide to [SOC 2 Type 1](skills/terraform-and-pipelines/references/soc2-type1.md).** It lists 22 controls the files support, what you still need to build, the work only people can do, and a script that collects the evidence.
- **Steps for a bad day:** missing state, a stuck deploy, a rollback or a suspected attack.

For Google Cloud, Azure, GitLab and OpenTofu there are short notes, not files.

### How

Ask in your own words, such as "Set up AWS and a deploy pipeline for this app", or type `/moz-skills:terraform-and-pipelines`.

1. **Claude looks first.** It checks which account is production, what's already running and what it can reach. If it has a sign-in that could change production, it asks you to take that away.
2. **A person sets up the foundation.** Claude writes the files. Someone with admin access applies them once, then turns on the rules for who must approve.
3. **Every change is a pull request.** It's scanned with no access to the cloud, then planned with a role that can only read. The pipeline stops if the plan would delete something or make it public without a written reason, or if it would store a secret in the usual unsafe ways.
4. **Someone else reads the plan and approves it.** After the merge, the pipeline plans again, and goes ahead only if the plan is still the one they read.
5. **The pipeline checks every day** that what Terraform manages still matches the code. If it doesn't, it opens an issue.

You need an AWS account, a GitHub repository and a second person who can approve. The repository has to be public or on a paid plan, because GitHub can't enforce reviews on a free private one. There, the pipeline only checks and plans, and a person applies.

### Why

- **AI agents have wiped live infrastructure.** The published accounts share one cause: the agent could reach a key that was able to. Telling it to be careful doesn't fix that, so the skill has you take those keys away from Claude.
- **Attackers use AI agents too.** They work in minutes and try every path, so the limits have to hold when nobody is watching.
- **Controls are easier to show when they're there from the start.** A Type 1 report looks at what's in place on one date, and switching things on the night before leaves nothing to show.

### Expected outcomes

| Once it's set up | How you can tell |
|---|---|
| Every change through the pipeline has a second person's approval | Try to merge without one, and GitHub refuses |
| Claude has no sign-in that can change production | The check it runs at the start doesn't find one |
| GitHub holds no permanent AWS keys | There are none in the repository's secrets, and each run signs in with access that expires |
| Terraform doesn't delete things or make them public by surprise | Remove a resource without giving a reason, and the plan check stops |
| Changes made by hand to anything Terraform manages get noticed | Change a tag in the AWS console, and the next daily check opens an issue |
| Someone hears about unusual activity | Sign in as the root user, and an email arrives |
| You have evidence for an auditor | `scripts/evidence.sh` shows what's in place and what it couldn't check, and saves the proof |

**What not to expect**

- **It hasn't run for real yet.** The files passed scanners and simulated attacks, all offline. Before you rely on them, work through the "Try these" tables for [the foundation](skills/terraform-and-pipelines/references/foundation.md#try-these) and [the pipeline](skills/terraform-and-pipelines/references/pipeline.md#try-these) in a test account.
- **It can't make an attack impossible.** It makes one harder, slower and easier to notice. Someone with admin access can still undo all of it.
- **It doesn't make you SOC 2 compliant.** The report is an auditor's opinion of your whole company, and these files are one part of that.

## Test the skills

`evals/` has one realistic request for each skill, harder build requests where every lesson is graded separately, and near-miss and unrelated requests that shouldn't trigger any. Running them uses your Claude plan or API credit: each case runs three times with the skills and three times without.

```bash
claude plugin eval . --case start-checkout
```

## Licence

[MIT](LICENSE)
