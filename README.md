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
- **Infrastructure or a deploy pipeline:** `terraform-and-pipelines`. Its files are for AWS and GitHub Actions, and it has a guide to [SOC 2 Type 1](skills/terraform-and-pipelines/references/soc2-type1.md). They've been tested offline but not yet in a real account.
- **Splitting an app into services:** `choose-the-architecture`, `design-apis`, then `connect-services`.

Your project's own instructions come first. If they say not to run tests or builds, most of the skills list the commands for you instead.

## Test the skills

`evals/` has one realistic request for each skill, harder build requests where every lesson is graded separately, and near-miss and unrelated requests that shouldn't trigger any. Running them uses your Claude plan or API credit: each case runs three times with the skills and three times without.

```bash
claude plugin eval . --case start-checkout
```

## Licence

[MIT](LICENSE)
