# SOC 2 Type 1: what this covers, and what people still do

Read this when someone mentions SOC 2, an auditor or a customer's security questionnaire. It turns the files in [foundation.md](foundation.md) and [pipeline.md](pipeline.md) into a list of controls, and says how to prove each one.

- [What a Type 1 report is](#what-a-type-1-report-is)
- [Ask these first](#ask-these-first)
- [Controls the files give you](#controls-the-files-give-you)
- [Controls you still need to build](#controls-you-still-need-to-build)
- [Work only people can do](#work-only-people-can-do)
- [What you may write](#what-you-may-write)
- [Numbers are promises](#numbers-are-promises)
- [Before the report date](#before-the-report-date)
- [Collect the evidence](#collect-the-evidence)

## What a Type 1 report is

An independent accounting firm gives its opinion about one date. Is the description of the system fair? Were the right controls designed and in place that day? A Type 2 report also tests whether they worked over several months.

- **It's an opinion, not a certificate.** Don't say "SOC 2 certified" or "SOC 2 compliant". Say "controls designed to support a SOC 2 Type 1 examination".
- **Written isn't in place.** Code that hasn't been applied and a setting that hasn't been switched on don't count.
- **There's no official list of controls.** The criteria describe results, the company chooses how to reach them, and the auditor decides if that's enough. Nothing here is certain to be accepted.
- **Use the 2017 criteria,** with the points of focus revised in 2022. New ones were proposed in October 2026, for audits that begin on or after 31 December 2027, and many of the numbers change meaning. Write the version next to any number, and don't copy numbers from a web search.

## Ask these first

The answers change what you build. Only the owner has them.

1. **Who wants the report, and will a Type 1 do?** Some customers only accept a Type 2.
2. **What date?** Everything has to be live before then, with a real example of each control.
3. **Which system, and which categories?** Security is always included. The other four are availability, confidentiality, processing integrity and privacy. Add one only if customers have been promised it. This guide covers security, availability and confidentiality. The other two need more than what's here.
4. **What has already been promised** in contracts, policies and on the website? The controls are measured against that.
5. **Who's the auditor?** Ask them early about anything unusual.

## Controls the files give you

These become true once the files are applied and the settings are on. Your own database code has to copy the settings in the [foundation.md](foundation.md#weak-defaults-to-set-yourself) example, because that part isn't a ready-made file. **Script** means `evidence.sh` checks it. **Run** means the proof is a link to a real pull request or workflow run. Fill in anything in [square brackets] with the owner.

### Changes

| | Control | Criteria | Lives in | Proof |
|---|---|---|---|---|
| CH-1 | Someone other than the author and the last person to push approves every change to `main`. While the rules are on, nobody can skip this, admins included. If they're off, the daily check opens an issue | CC8.1, CC6.3, CC5.1 | `ruleset.json`, `terraform-drift.yml` | Script |
| CH-2 | Before infrastructure or the app goes live, the pipeline confirms that someone who didn't ask for the change or write any of it approved its final version | CC8.1, CC5.1 | `find-review.sh` | Run |
| CH-3 | The pipeline applies only the plan that was reviewed | CC8.1 | `terraform-apply.yml` | Script in part, run |
| CH-4 | Every pull request is checked for unsafe settings, unsafe workflows and secrets, and can't merge until the checks pass | CC8.1, CC7.1, CC6.8 | `terraform-plan.yml` | Script, run |
| CH-5 | Deleting something, keeping backups or logs for less time, or making something public needs a written reason in the change | CC8.1, CC6.6 | `plan-gate.sh` | Run |
| CH-6 | The platform team approves changes to the pipeline, the infrastructure and the files that instruct AI agents | CC8.1, CC6.8 | `CODEOWNERS` | Script |
| CH-7 | Everything Terraform manages is compared with the code every day, and a difference opens an issue | CC7.1, CC4.1 | `terraform-drift.yml` | Script |
| CH-8 | The app is built and tested by a job that holds no keys, then released by a job that builds nothing | CC8.1, CC6.8 | `release.yml` | Run |

An auditor may ask about the edges of these, so know them:

- **CH-1:** an admin could switch the rules off and on again between two daily checks. An organisation's audit log shows it.
- **CH-2:** a commit can carry an email address that belongs to nobody on GitHub, and then there's no name to compare.
- **CH-7:** something made by hand outside Terraform, such as a new server, isn't compared with anything.

On a free private GitHub repository, CH-1, CH-4, CH-6 and AC-2 aren't in place, because GitHub doesn't enforce any of them there. CH-2, CH-3, CH-5, CH-8 and DA-3 depend on a person following [the steps by hand](pipeline.md#apply-by-hand). Tell the owner before they agree a date with the auditor.

### Access

| | Control | Criteria | Lives in | Proof |
|---|---|---|---|---|
| AC-1 | The pipeline signs in for each run with access that expires. No cloud keys are stored | CC6.1 | `main.tf` | Script |
| AC-2 | Reading, changing infrastructure and releasing are separate roles. The two that change things work only from `main` | CC6.1, CC6.3 | `main.tf`, environments | Script |
| AC-3 | The pipeline can't change its own access or limits | CC6.3 | `main.tf` | Script |
| AC-4 | Workflows start with read access, can't approve changes, and use exact versions of other people's actions | CC6.3, CC6.8 | Repository settings | Script |
| AC-5 | People sign in through the company's identity provider with a second factor. Nobody has a permanent AWS user, and the root user has no keys | CC6.1 | Set up by a person | Script, in part |
| AC-6 | The app's roles can't go beyond a fixed limit. Once `app_network` is set, their credentials fail outside the app's network | CC6.1, CC6.6 | `main.tf` | Run |

### Data, monitoring and backups

| | Control | Criteria | Lives in | Proof |
|---|---|---|---|---|
| DA-1 | Databases, disks, state and activity records are encrypted where they're stored | CC6.1 | `main.tf`, `account.tf`, `watch.tf`, your database code | Script |
| DA-2 | Storage and databases can't be reached by the public | CC6.1, CC6.6 | `account.tf`, `main.tf` | Script |
| DA-3 | The code is scanned for secrets, and the pipeline refuses the usual ways of putting one in Terraform's state | CC6.1 | `terraform-plan.yml`, `plan-gate.sh` | Run |
| DA-4 | AWS reports anything in [eu-west-2] that's shared outside the account, and [name] reviews the list every [period] | CC6.1, CC7.1 | `account.tf`, and a person | Script, in part |
| MO-1 | Changes and sign-ins across the AWS account are recorded and kept for [365 days]. Neither the pipeline nor the app can change or delete the record, and [name] is emailed if anyone does | CC7.2 | `watch.tf` | Script |
| MO-2 | An alarm emails [name] when a decoy is touched, the root user is used, a permanent sign-in is created, the pipeline or app is refused, the emergency sign-in changes something, or the monitoring is changed | CC7.2, CC7.3 | `watch.tf` | Script, and a test alarm |
| MO-3 | Records of plans and releases are kept for [time]. Approvals stay on the pull request | CC8.1, CC2.1 | Repository settings | Script |
| AV-1 | Databases are backed up daily, kept for [14 days], run in two zones and can't be deleted by the pipeline | A1.2 | Your database code, `main.tf` | Script |

Know the edges of these too:

- **DA-4:** the check looks at one region. Add an analyzer for each region you use.
- **MO-1:** an admin could still delete the record after changing its bucket's policy. To promise more, keep it in a separate account. It doesn't record each file read from storage, because AWS charges extra for that.
- **MO-2:** the alarms cover the main region and what AWS announces elsewhere, as [foundation.md](foundation.md#the-record-and-the-alarms) explains.
- **MO-3:** anyone who can push can delete a finished run. An organisation's audit log shows it.

One control rarely covers a whole criterion, so don't call a criterion "done" because it appears here.

**Write the project's own list** in `docs/controls.md`, with only the rows that are live. If a listed control isn't in place, the description is wrong and the auditor has to deal with it. Give each one a person, an action, a time and a record:

- **Too vague:** "Changes are reviewed."
- **Can be checked:** "Before a change merges to `main`, someone with write access who didn't open it or push last approves the final version. For the pipeline, the infrastructure and the AI instruction files, that's a member of the platform team. GitHub blocks the merge without that. The pull request is the record."

## Controls you still need to build

The files don't include these, and auditors often ask about them. Offer to build the ones that apply.

| Missing | Criteria | Start with |
|---|---|---|
| HTTPS for visitors, and no plain HTTP | CC6.7 | The `aws_lb_listener` row in [foundation.md](foundation.md#weak-defaults-to-set-yourself) |
| A check for known holes in packages and images, with someone who fixes them by an agreed time | CC7.1, CC6.8 | Dependabot alerts, and `scan_on_push` on `aws_ecr_repository` |
| App logs in one place, and alerts that reach someone | CC7.2 | `see-production` |
| Spotting stolen credentials and odd behaviour | CC7.2 | GuardDuty, which costs extra |
| Noticing things made by hand outside Terraform | CC7.1, CC6.1 | AWS Config, which costs extra |
| Who opened customers' files | CC7.2 | One more `advanced_event_selector` in `watch.tf` for those buckets, which costs extra |
| Backups that nobody can delete, admins included | A1.2, CC7.5 | AWS Backup with a locked vault |
| Alarms before the system runs out of room | A1.1 | Alarms on database storage, processor use and the number of running containers |
| An alert when backups stop | A1.2 | A daily check that `LatestRestorableTime` on each database is recent |
| Deleting customer data when you said you would, backups included | C1.2 | Expiry rules that match the written promise |

## Work only people can do

Code can't do these. You can draft the documents and set reminders. Someone at the company has to decide, do the work and keep the record.

| Work | Criteria | A record an auditor can check |
|---|---|---|
| Say who's responsible for what, set conduct rules, hire and train people, and have someone oversee it all | CC1.1 to CC1.5, CC2.2 | Organisation chart, signed policies, training dates |
| Set goals, list the risks (fraud and insiders included), choose controls for them, and look again after a big change | CC3.1 to CC3.4, CC5.1 | A dated list of risks with owners and decisions |
| Approve the policies, including the ones for technology | CC5.2, CC5.3 | Each policy with an owner, an approval and a review date |
| Keep a current list of systems and what data goes where | CC2.1 | The list and a diagram, with a date |
| Approve access before it's given, remove it when people leave, and review all of it. Include the pipeline's roles and AI agents | CC6.2, CC6.3 | The request, the approval, the removal date, the signed review |
| Look after laptops and offices | CC6.4, CC6.5, CC6.7, CC6.8 | A device list showing encryption, updates and malware protection |
| Decide what each alarm means, respond to incidents and recover from them | CC7.3 to CC7.5 | A response plan, notes on a real alarm, and one rehearsal |
| Say who may skip the normal route in an emergency, and review it afterwards, as in [pipeline.md](pipeline.md#when-it-cant-wait) | CC8.1 | The names, the reason, and the later review |
| Plan for losing a supplier, a region or a key person | CC9.1 | A plan with an owner |
| Check suppliers, including AWS, GitHub and the company behind the AI | CC9.2 | Their report, who read it, and what it says is the customer's job |
| Restore a backup and compare the result | A1.3, CC7.5 | Date, time taken, what was compared, who did it |
| Check that the controls work, and fix the ones that don't | CC4.1, CC4.2 | Findings with an owner and a closing date |
| Tell customers what they need to know, and give them a way to report a problem | CC2.3 | The page, contract or notice |
| Decide what's confidential and how long to keep it | C1.1, C1.2 | A short written rule |

The company also writes the description of the system, signs a statement that it's accurate and hires the auditor.

**AWS handles** its buildings, its hardware and the safe disposal of its disks (most of CC6.4 and CC6.5, and part of A1.2). That's only covered if someone reads AWS's report, which is in AWS Artifact and comes out twice a year.

## What you may write

An auditor relies on these records, so an invented one is a false statement made in the company's name.

- **Draft policies and plans** when asked. Put "DRAFT, not approved" at the top and leave the owner, approver and dates blank.
- **Never make up** a risk, a review, an approval, a test result, a supplier check or a date. Never backdate anything. If a record is missing, say so.
- **Don't answer a customer's questionnaire as fact.** Draft each answer with its proof, mark the ones you can't prove, and have the owner approve it.
- **You're part of what's being audited.** List yourself in the access review, and the company that makes you in the supplier list. The files that instruct you go through review like code.
- **You and the person directing you are one person.** SOC 2 doesn't say a reviewer must be human. Audit firms writing about this in late 2026 still expect a person to approve infrastructure, pipelines and permissions, and this setup needs one.
- **If nobody else approves changes, the control isn't there.** Say so, and never use a second account or a bot to make it look as if it is.

## Numbers are promises

SOC 2 sets no length of time for keeping logs, changing keys, running scans, making backups or reviewing access. Never write "SOC 2 requires 90 days". The company picks each number and is then held to it, so choose ones it will keep.

| In the files | Value | Confirm it fits |
|---|---|---|
| Activity record, `watch.tf` | 365 days | Contracts, and a later Type 2 period |
| Run logs, repository settings | 400 days, or 90 if public | The same |
| Database backups, from the example | 14 days | How far back you've promised to recover |
| Pipeline access, `main.tf` | 1 hour, 2 for applying | The longest real run |
| Comparison with the code, `terraform-drift.yml` | Every day | Someone who reads the issue |

Laws, contracts and other standards can set real numbers. Ask whether any apply.

## Before the report date

1. **On the first day,** set how long run logs are kept. The setting doesn't reach back to older runs. GitHub keeps an organisation's audit log for 180 days, so export it if the company has promised longer.
2. **Apply everything,** then work through the "Try these" tables in the other two files.
3. **Do each thing once for real,** and keep the link or the note:
   - a normal change, from pull request to live
   - a change that a check refused
   - an alarm, with a note of who looked and what they decided
   - access given to someone, and access removed
   - a backup restored
4. **Run the evidence script a week early.** Fix what isn't in place, through the normal route.
5. **Run it again on the date,** and give the auditor the whole folder. Have an admin [check that the activity record is whole](foundation.md#the-record-and-the-alarms) on the same day, and keep what that prints.

Switching a control on the night before leaves nothing to show for it.

## Collect the evidence

`scripts/evidence.sh` reads the live settings, prints a table of what's in place, and saves every answer with the command, the time and a checksum. It only reads. Anything it can't confirm shows as "couldn't check" and never as a pass.

A person runs it, because it needs admin access to the repository. For AWS, a sign-in with the `SecurityAudit` policy is enough:

```bash
NAME=shop-prod REPO=acme/shop AWS_ACCOUNT_ID=111122223333 AWS_REGION=eu-west-2 scripts/evidence.sh
```

- Set `LOG_DAYS` and `BACKUP_DAYS` to what the company has promised.
- If the organisation has its own trail, set `TRAIL` to its whole ARN. The lock on that record has to be shown from the account that holds it.
- It looks for databases in every region, so it takes a minute or two. It skips regions that the organisation blocks.
- Times are in UTC. In Asia or Australia, a run in the morning carries the day before, so run it in the afternoon.
- The folder goes in the home directory, not the repository, because it names people and accounts. Keep it private.
- `shared-outside.json` lists what AWS found shared outside the account. The pipeline's roles will probably be there, and the ones people sign in with, because an outside service signs in to them. A person looks at the rest.
- It can't see the work people do, so a full table of "yes" is only part of an audit.

A few things show as "NO" and may be fine. Explain them to the auditor instead of changing them:

- **CH-1, CH-4 and CH-6,** if the repository uses GitHub's older branch protection instead of a ruleset.
- **CH-7,** if the daily check found a real difference. Then it worked, so show the issue it opened.
- **AC-1,** if another project in the same account lets GitHub sign in. Say what it's for, and check that it names one repository.
- **AC-2,** if you've added a policy to one of the pipeline's roles in the code. Add its name to the list in the script.

`scripts/evidence.sh`:

```bash scripts/evidence.sh
#!/usr/bin/env bash
# Reads the live settings, says which controls are in place and keeps the proof. It changes no settings.
# Needs a GitHub login that administers the repository, and a read-only AWS sign-in (AWS's SecurityAudit policy is enough).
# Usage: NAME=shop-prod REPO=acme/shop AWS_ACCOUNT_ID=111122223333 AWS_REGION=eu-west-2 scripts/evidence.sh
set -euo pipefail
export NAME=${NAME:?} REPO=${REPO:?} AWS_ACCOUNT_ID=${AWS_ACCOUNT_ID:?} AWS_REGION=${AWS_REGION:?}
export AWS_PAGER='' AWS_DEFAULT_OUTPUT=json LC_ALL=C
export ENVIRONMENT=${ENVIRONMENT:-production} TRAIL=${TRAIL:-$NAME} # for an organisation's trail, its whole ARN
export LOG_DAYS=${LOG_DAYS:-365} BACKUP_DAYS=${BACKUP_DAYS:-14}     # your promises, because SOC 2 sets no numbers
iam=arn:aws:iam::$AWS_ACCOUNT_ID
here=$AWS_REGION:$AWS_ACCOUNT_ID

at=$(date -u +%Y-%m-%dT%H%M%SZ)
out=${OUT:-$HOME/evidence}/$NAME/$at # outside the repository, because it names people and accounts
umask 077
mkdir -p "$out"
cp "$0" "$out/evidence.sh"
bad=0

save() { # name, command: keeps the answer, or the error if there wasn't one
  local name=$1 answer; shift
  echo "$name.json: $*" >> "$out/commands.txt"
  if answer=$("$@" 2>> "$out/errors.txt"); then echo "$answer" > "$out/$name.json"; else echo "^ $name" >> "$out/errors.txt"; fi
}
check() { # control, what should be true, saved answer, test. Anything but a plain true counts as a problem.
  local answer=''
  if [ -s "$out/$3.json" ]; then
    answer=$(jq -r "($4) | if . == true then \"yes\" elif . == false then \"NO\" else strings end" \
      "$out/$3.json" 2>> "$out/errors.txt") || answer=''
  fi
  [ "$answer" = yes ] || bad=1
  [ -n "$answer" ] || answer="couldn't check"
  echo "| $1 | $2 | $answer | $3 |" | tee -a "$out/summary.md"
}

save who aws sts get-caller-identity
jq -e '.Account == $ENV.AWS_ACCOUNT_ID' "$out/who.json" > /dev/null 2>&1 ||
  { echo "Sign in to AWS account $AWS_ACCOUNT_ID first." >&2; exit 1; }
printf '%s\n' "Settings of $NAME and $REPO at $at (UTC)" '' '| Control | What was checked | In place | Proof |' '|---|---|---|---|' |
  tee "$out/summary.md"

# --- GitHub ------------------------------------------------------------------

rules() { # what GitHub enforces on main today, and who may skip each rule
  local rules id
  rules=$(gh api --paginate "repos/$REPO/rules/branches/main" | jq -s 'add // []') || return 1
  for id in $(jq -r 'map(.ruleset_id) | unique[]' <<< "$rules"); do gh api "repos/$REPO/rulesets/$id" || return 1; done |
    jq -s --argjson rules "$rules" '(map({(.id | tostring): .bypass_actors}) | add) as $skippers
      | $rules | map({type, parameters, from: .ruleset_source, skippers: $skippers[.ruleset_id | tostring]})'
}
codeowners() {
  local errors file
  errors=$(gh api "repos/$REPO/codeowners/errors") || return 1
  file=$(gh api -H 'Accept: application/vnd.github.raw' "repos/$REPO/contents/.github/CODEOWNERS") || return 1
  jq --arg file "$file" '{errors, lines: [$file | split("\n")[] | sub("(^|\\s)#.*"; "") | [splits("\\s+")]
    | map(select(. != "")) | select(. != [])]}' <<< "$errors"
}
environments() {
  local env
  for env in "$ENVIRONMENT" "$ENVIRONMENT-infra"; do
    gh api "repos/$REPO/environments/$env" || return 1
    gh api "repos/$REPO/environments/$env/deployment-branch-policies" || return 1
  done | jq -s '[.[0:2], .[2:4] | {name: .[0].name, limited: .[0].deployment_branch_policy.custom_branch_policies,
    to: [.[1].branch_policies[] | "\(.type) \(.name)"]}]'
}
secrets() { # the name of every secret this repository can use. GitHub never shows what's in them
  local owner places place
  owner=$(gh api "repos/$REPO" --jq .owner.type) || return 1
  places=$(gh api --paginate "repos/$REPO/environments" --jq '.environments[].name | "environments/\(@uri)/secrets"') || return 1
  [ "$owner" = User ] || places="$places actions/organization-secrets"
  for place in actions/secrets dependabot/secrets $places; do gh api --paginate "repos/$REPO/$place" || return 1; done |
    jq -s '[.[].secrets[].name] | unique'
}
runs() { gh api "repos/$REPO/actions/workflows/$1/runs?per_page=1&$2"; }

save commit gh api "repos/$REPO/commits/main" --jq '{sha, date: .commit.committer.date}'
save rules rules
save codeowners codeowners
save environments environments
save secrets secrets
save subject gh api "repos/$REPO/actions/oidc/customization/sub"
save actions gh api "repos/$REPO/actions/permissions"
save workflows gh api "repos/$REPO/actions/permissions/workflow"
save run-logs gh api "repos/$REPO/actions/permissions/artifact-and-log-retention"
save last-apply runs terraform-apply.yml 'branch=main&status=success'
save last-daily-check runs terraform-drift.yml 'event=schedule&status=completed'

rule() { # the same, for a rule nobody may skip. GitHub hides who can skip a rule from people who can't edit it
  check "$1" "$2" rules "map(select($3) | .skippers) | if any(. == []) then true
    elif any(. == null) then error(\"GitHub hides who can skip this\") else false end"
}
rule CH-1 "Someone else must approve every change to main, and nobody is excused" '.type == "pull_request" and (.parameters
  | .required_approving_review_count >= 1 and .dismiss_stale_reviews_on_push and .require_last_push_approval)'
check CH-3 "The apply workflow has finished on main. Open the run to see what it applied" last-apply '.total_count > 0'
rule CH-4 "The checks must pass before a merge" '.type == "required_status_checks" and
  any(.parameters.required_status_checks[]; .context == "gate" and .integration_id == 15368)'
rule CH-6 "GitHub requires the owners' approval" '.type == "pull_request" and .parameters.require_code_owner_review'
# GitHub goes by the last line that matches a file, so look for later lines that take one over
check CH-6 "The pipeline, infrastructure and AI instruction files have owners" codeowners '.lines as $lines | .errors == [] and
  all("/.github/", "/infra/", "/scripts/", "/.claude/", "/.mcp.json", "/AGENTS.md", "/CLAUDE.md"; . as $file
    | [$lines[] | select(.[0] as $line | ($line | test("[*?]|^[^/]") or startswith($file)) or ($file | startswith($line)))]
    | (map(.[0]) | rindex($file)) as $own | $own != null and all(.[$own:][]; length > 1 and (.[0] | startswith($file))))'
check CH-7 "The daily check ran in the last two days" last-daily-check '.workflow_runs[0] |
  (.conclusion | IN("success", "failure")) and now - (.created_at | fromdateiso8601) < 172800'
check CH-7 "It found nothing. If it did, show the auditor the issue it opened" last-daily-check \
  '.workflow_runs[0].conclusion == "success"'
check AC-1 "No secret on GitHub is named like a cloud key" secrets \
  'any(test("(AWS|AMAZON).*(KEY|SECRET|TOKEN)|GOOGLE|GCP|GCLOUD|AZURE|ARM_"; "i")) | not'
check AC-2 "Only main can use the environments that hold access" environments \
  'length == 2 and all(.[]; .limited == true and .to == ["branch main"])'
check AC-4 "Workflows start read-only and can't approve" workflows \
  '.default_workflow_permissions == "read" and .can_approve_pull_request_reviews == false'
check AC-4 "Actions must be pinned to an exact version" actions '.sha_pinning_required == true'
check MO-3 "Run logs are kept as long as this repository allows" run-logs '.days >= .maximum_allowed_days'

# --- AWS ---------------------------------------------------------------------

roles() { # who can use each role, and every policy on it
  local role
  for role in plan apply release; do
    aws iam get-role --role-name "$NAME-$role" && aws iam list-attached-role-policies --role-name "$NAME-$role" &&
      aws iam list-role-policies --role-name "$NAME-$role" || return 1
  done | jq -s '[range(0; 9; 3) as $i
    | .[$i].Role + {attached: [.[$i + 1].AttachedPolicies[].PolicyArn], inline: (.[$i + 2].PolicyNames | sort)}]'
}
github_roles() { # every role in the account that lets GitHub in
  aws iam list-roles | jq '[.Roles[] | {RoleName, AssumeRolePolicyDocument}
    | select(.AssumeRolePolicyDocument | tostring | contains("token.actions.githubusercontent.com"))]'
}
ask() { # role, resource, actions: AWS works out what it would answer. Nothing is really tried
  local role=$1 resource=$2; shift 2
  aws iam simulate-principal-policy --policy-source-arn "$iam:role/platform/$NAME-$role" --resource-arns "$resource" \
    --action-names "$@" ${given:+--context-entries "$given"} |
    jq --arg role "$role" '.EvaluationResults[]
      | {$role, action: .EvalActionName, on: .EvalResourceName, answer: .EvalDecision}'
}
limits() {
  local state=arn:aws:s3:::$NAME-tfstate-$AWS_ACCOUNT_ID given=''
  {
    ask apply "$iam:role/platform/$NAME-apply" iam:AttachRolePolicy iam:PutRolePolicy iam:UpdateAssumeRolePolicy &&
      ask apply "$iam:policy/platform/$NAME-boundary" iam:CreatePolicyVersion &&
      ask apply "$iam:role/app/any" iam:DeleteRolePermissionsBoundary &&
      ask apply "$state" s3:PutBucketPolicy &&
      ask apply "arn:aws:cloudtrail:$here:trail/$NAME" cloudtrail:StopLogging &&
      ask apply "arn:aws:events:$here:rule/$NAME-alarm-refused" events:DisableRule &&
      ask apply '*' ec2:RunInstances ecs:ExecuteCommand logs:DeleteLogGroup rds:DeleteDBInstance \
        rds:DeleteDBInstanceAutomatedBackup rds:DeleteDBSnapshot rds:ModifyDBSnapshotAttribute s3:PutAccountPublicAccessBlock &&
      ask plan "$state/main/terraform.tfstate" s3:PutObject && ask plan '*' rds:ModifyDBInstance secretsmanager:GetSecretValue &&
      ask release "$iam:role/app/any" iam:PutRolePolicy && ask release '*' ec2:AuthorizeSecurityGroupIngress rds:ModifyDBInstance &&
      given=ContextKeyName=rds:PubliclyAccessible,ContextKeyValues=true,ContextKeyType=boolean &&
      ask apply '*' rds:CreateDBInstance
  } | jq -s .
}
trail() {
  { aws cloudtrail describe-trails --trail-name-list "$TRAIL" && aws cloudtrail get-trail-status --name "$TRAIL" &&
    aws cloudtrail get-event-selectors --trail-name "$TRAIL"; } | jq -s '{trail: .[0].trailList[0], status: .[1], records: .[2]}'
}
record() { # the bucket that the trail really writes to
  local bucket
  bucket=$(jq -er .trail.S3BucketName "$out/trail.json") || return 1
  { aws s3api get-object-lock-configuration --bucket "$bucket" && aws s3api get-bucket-policy --bucket "$bucket"; } |
    jq -s --arg bucket "$bucket" '{$bucket, lock: .[0].ObjectLockConfiguration.Rule.DefaultRetention,
      policy: (.[1].Policy | fromjson)}'
}
alarms() { # each rule, whether it's on, and where it sends what it sees
  local region rules rule
  for region in $(printf '%s\n' "$AWS_REGION" us-east-1 us-east-2 us-west-2 | sort -u); do
    rules=$(aws events list-rules --name-prefix "$NAME-alarm-" --region "$region") || return 1
    for rule in $(jq -r '.Rules[].Name' <<< "$rules"); do
      aws events list-targets-by-rule --rule "$rule" --region "$region" |
        jq --arg region "$region" --arg rule "$rule" --argjson rules "$rules" '{$region, $rule, to: [.Targets[].Arn],
          on: any($rules.Rules[]; .Name == $rule and .State == "ENABLED_WITH_ALL_CLOUDTRAIL_MANAGEMENT_EVENTS")}' || return 1
    done
  done | jq -s .
}
emails() {
  local topic
  for topic in rare busy; do
    aws sns list-subscriptions-by-topic --topic-arn "arn:aws:sns:$here:$NAME-alarm-$topic" || return 1
  done | jq -s 'map([.Subscriptions[] | select(.Protocol == "email")])'
}
state_key() {
  local bucket key
  bucket=$(aws s3api get-bucket-encryption --bucket "$NAME-tfstate-$AWS_ACCOUNT_ID") || return 1
  key=$(jq -r '[.. | .KMSMasterKeyID? // empty][0] // empty' <<< "$bucket")
  { echo "$bucket"; [ -z "$key" ] || aws kms describe-key --key-id "$key"; } | jq -s '{bucket: .[0], key: .[1].KeyMetadata}'
}
databases() { # in every region, except those the organisation blocks, where nobody can make one
  local region regions
  regions=$(aws ec2 describe-regions | jq -er '.Regions[].RegionName') || return 1
  for region in $regions; do
    { aws rds describe-db-instances --region "$region" && aws rds describe-db-clusters --region "$region"; } ||
      tail -n 1 "$out/errors.txt" | grep -q 'service control policy' || return 1
  done | jq -s '[.[].DBInstances[]?] as $servers | [.[].DBClusters[]?] as $clusters
    | {all: (($servers | map(select(.DBClusterIdentifier | not))) + $clusters),
       public: [($servers + $clusters)[] | select(.PubliclyAccessible) | .DBInstanceIdentifier // .DBClusterIdentifier]}'
}

save roles roles
save github-roles github_roles
save limits limits
save users aws iam list-users
save root aws iam get-account-summary
save trail trail
save record record
save alarms alarms
save emails emails
save disks aws ec2 get-ebs-encryption-by-default
save state-key state_key
save public-storage aws s3control get-public-access-block --account-id "$AWS_ACCOUNT_ID"
save databases databases
save analyzers aws accessanalyzer list-analyzers

SUBJECT=$(jq -r 'select(.use_default) | .sub_claim_prefix // empty' "$out/subject.json" 2> /dev/null || true)
export SUBJECT
check AC-1 "Only this repository's workflows on main can use the pipeline's roles, and your by-hand group if you named one" roles '
  def workflow($event; $file): "token.actions.githubusercontent.com" as $github | {
    Action: "sts:AssumeRoleWithWebIdentity", Principal: {Federated: "arn:aws:iam::\($ENV.AWS_ACCOUNT_ID):oidc-provider/\($github)"},
    Condition: {StringEquals: {"\($github):aud": "sts.amazonaws.com", "\($github):sub": "\($ENV.SUBJECT):\($event)",
      "\($github):job_workflow_ref": "\($ENV.REPO)/.github/workflows/\($file)@refs/heads/main"}}};
  def by_hand: "arn:aws:iam::\($ENV.AWS_ACCOUNT_ID):" as $account | .Action == "sts:AssumeRole" and .Principal == {AWS: "\($account)root"}
    and (.Condition // {} | keys == ["ArnLike"] and (.ArnLike | keys) == ["aws:PrincipalArn"] and (.ArnLike["aws:PrincipalArn"]
      | startswith("\($account)role/aws-reserved/sso.amazonaws.com*/AWSReservedSSO_") and test("_[^*]+_\\*$")));
  if $ENV.SUBJECT == "" then error("no usual name for this repository") else . end
  | map([.AssumeRolePolicyDocument.Statement] | flatten | map(select(.Effect == "Allow") | del(.Effect, .Sid))) as [$plan, $apply, $release]
  | ($plan | length) == 2
    and $plan - [workflow("pull_request"; "plan-with-access.yml"), workflow("ref:refs/heads/main"; "terraform-drift.yml")] == []
    and ($apply | map(select(by_hand | not))) - [workflow("environment:\($ENV.ENVIRONMENT)-infra"; "terraform-apply.yml")] == []
    and ($release | map(select(by_hand | not))) - [workflow("environment:\($ENV.ENVIRONMENT)"; "release.yml")] == []'
check AC-1 "No other role in the account lets GitHub in" github-roles \
  'map(.RoleName) - [$ENV.NAME + ("-plan", "-apply", "-release")] == []'
check AC-2 "Planning can't change anything or open secrets, and releasing can't change infrastructure" limits \
  'map(select(.role != "apply").answer) | length == 6 and all(. != "allowed")'
check AC-2 "Nothing extra is attached to those roles" roles 'map([.attached, .inline]) == [
  [["arn:aws:iam::aws:policy/SecurityAudit"], ["settings-only", "state"]],
  [[], ["deploy", "hands-off-the-alarms", "never", "state"]], [[], ["release"]]]'
check AC-3 "AWS says it would refuse the pipeline 17 ways to widen its access, open a door or wipe data" limits \
  'map(select(.role == "apply").answer) | length == 17 and all(. == "explicitDeny")'
check AC-5 "Nobody has a permanent AWS user" users '.Users == []'
check AC-5 "The root user has no keys, and has a second factor or no password" root '.SummaryMap |
  .AccountAccessKeysPresent == 0 and (.AccountMFAEnabled == 1 or .AccountPasswordPresent == 0)'
check DA-1 "New disks in $AWS_REGION are encrypted" disks '.EbsEncryptionByDefault == true'
check DA-1 "Terraform's state is encrypted with your own key" state-key \
  '.key.KeyManager == "CUSTOMER" and .key.KeyState == "Enabled"'
check DA-1 "Every RDS database is encrypted, in every region" databases \
  'if .all == [] then "none found" else all(.all[]; .StorageEncrypted) end'
check DA-2 "Storage can't be made public" public-storage '[.PublicAccessBlockConfiguration[]] | length == 4 and all'
check DA-2 "No RDS database is public, in any region" databases '.public == []'
check DA-4 "AWS looks for anything in $AWS_REGION that's shared outside the account" analyzers '
  if .analyzers == [] then "none in this account"
  else any(.analyzers[]; .status == "ACTIVE" and (.type | IN("ACCOUNT", "ORGANIZATION"))) end'
check MO-1 "Every change and every look at settings is recorded, in every region" trail '.status.IsLogging and
  (.status.LatestDeliveryError // "") == "" and .trail.IsMultiRegionTrail and .trail.LogFileValidationEnabled and
  (any(.records.EventSelectors[]?; .IncludeManagementEvents and .ReadWriteType == "All"
      and (.ExcludeManagementEventSources // []) == [])
    or any(.records.AdvancedEventSelectors[]?.FieldSelectors; map(.Field) == ["eventCategory"] and .[0].Equals == ["Management"]))'
check MO-1 "Each file in the record is locked for $LOG_DAYS days" record \
  '.lock | (.Days // 0) + 365 * (.Years // 0) >= ($ENV.LOG_DAYS | tonumber)'
check MO-1 "Nobody can skip that lock without changing the bucket's policy first" record '.lock.Mode == "COMPLIANCE" or
  any([.policy.Statement] | flatten[]; .Effect == "Deny" and .Condition == null
    and (.Principal == "*" or .Principal == {AWS: "*"}) and ([.Resource] | flatten | any(endswith("/*")))
    and ([.Action] | flatten | any(IN("s3:BypassGovernanceRetention", "s3:*"))))'
check MO-2 "All eight alarms are on, and send an email" alarms '
  "arn:aws:sns:\($ENV.AWS_REGION):\($ENV.AWS_ACCOUNT_ID):\($ENV.NAME)-alarm-" as $topic
  | [$ENV.NAME + "-alarm-" + ("decoy-opened", "decoy-refused", "emergency-used", "new-login", "record-changed", "refused",
      "root-used", "watch-changed")]
    - [.[] | select(.on and .region == $ENV.AWS_REGION and any(.to[]; startswith($topic))) | .rule] == []'
check MO-2 "Root sign-ins and role changes are passed on from the regions where AWS announces them" alarms '
  "arn:aws:events:\($ENV.AWS_REGION):\($ENV.AWS_ACCOUNT_ID):event-bus/default" as $home
  | ["us-east-1", "us-east-2", "us-west-2"] - [$ENV.AWS_REGION]
    - [.[] | select(.on and .rule == $ENV.NAME + "-alarm-forward" and any(.to[]; . == $home)) | .region] == []'
check MO-2 "Every address for the alarms is confirmed" emails \
  'length == 2 and all(length > 0 and all(.SubscriptionArn | startswith("arn:")))'
check AV-1 "Every RDS database is backed up for $BACKUP_DAYS days, protected and in two zones" databases '
  if .all == [] then "none found" else all(.all[] | select(.ReadReplicaSourceDBInstanceIdentifier | not);
    .BackupRetentionPeriod >= ($ENV.BACKUP_DAYS | tonumber) and .DeletionProtection and .MultiAZ) end'
check AV-1 "AWS says it would refuse the pipeline if it tried to delete a database or its backups" limits \
  'map(select(.action | startswith("rds:Delete")).answer) | length == 3 and all(. == "explicitDeny")'

analyzer=$(jq -r 'first(.analyzers[] | select(.type | IN("ACCOUNT", "ORGANIZATION"))).arn' "$out/analyzers.json" 2> /dev/null || true)
[ -z "$analyzer" ] || save shared-outside aws accessanalyzer list-findings --analyzer-arn "$analyzer"

sums=$(cd "$out" && shasum -a 256 -- *)
echo "$sums" > "$out/sha256.txt"
echo
echo "Saved in $out. Keep it private: it names people and accounts."
echo "This shows settings at one moment. It isn't an audit, and it can't see the work people do."
exit "$bad"
```
