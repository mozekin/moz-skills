# The foundation: accounts, state, sign-in and roles

For AWS with GitHub Actions. You write these files. A person with admin access applies `infra/bootstrap` once for each account, from their own terminal. After that, the pipeline does the rest and can't change this part.

- [Accounts](#accounts)
- [What the person does once](#what-the-person-does-once)
- [Sign-ins for the AI agent](#sign-ins-for-the-ai-agent)
- [When things already exist](#when-things-already-exist)
- [If the state is missing](#if-the-state-is-missing)
- [Give the pipeline more access](#give-the-pipeline-more-access)
- [Weak defaults to set yourself](#weak-defaults-to-set-yourself)
- [The record and the alarms](#the-record-and-the-alarms)
- [Make stolen app credentials useless elsewhere](#make-stolen-app-credentials-useless-elsewhere)
- [What this doesn't stop](#what-this-doesnt-stop)
- [Files](#files)

## Accounts

| Team | Accounts |
|---|---|
| Just starting | One for production, one for everything else |
| Several people, or an audit coming | Add one for logs that nobody works in day to day |
| Several products | Production and test accounts for each |

People sign in through IAM Identity Center with a second factor. The root user has a second factor and no access keys. Bootstrap each account separately, with its own `name`, such as `shop-prod` and `shop-test`.

For a new account, choose AWS's Paid Plan. The Free Plan closes the account after six months, or sooner if the credits run out, and offers only the smallest databases.

## What the person does once

1. Find the exact name GitHub gives the pipeline. Newer repositories have numbers in it, so don't guess:

   ```bash
   gh api repos/OWNER/REPO/actions/oidc/customization/sub
   ```

   Use `sub_claim_prefix`. If `use_default` is `false`, the names have been customised, so check a real one before going on.

2. Fill in `infra/bootstrap/terraform.tfvars`. Nothing in it is secret, so commit it.

3. Sign in as an admin in a terminal that no AI agent uses, then create everything with the state on this computer:

   ```bash
   cd infra/bootstrap
   terraform init
   terraform plan -out=tfplan     # read it: about 68 things to add, nothing to change or destroy
   terraform apply tfplan
   terraform output
   ```

   If the account is already in use, read [When things already exist](#when-things-already-exist) first, because `account.tf` changes how its storage and new servers behave. If it already has a GitHub sign-in provider, this stops partway, because AWS allows only one of each. Import that one instead of deleting it, since other pipelines may be using it.

4. Move the state into the bucket that was just made. Add `infra/bootstrap/backend.tf`, using the outputs:

   ```hcl
   terraform {
     backend "s3" {
       bucket       = "shop-prod-tfstate-111122223333" # the state_bucket output
       key          = "bootstrap/terraform.tfstate"
       region       = "eu-west-2"
       encrypt      = true
       kms_key_id   = "arn:aws:kms:eu-west-2:111122223333:key/EXAMPLE" # the state_key_arn output
       use_lockfile = true                                             # off unless you set it
     }
   }
   ```

   ```bash
   terraform init -migrate-state
   terraform plan                 # must say "No changes"
   rm -f tfplan terraform.tfstate terraform.tfstate.backup
   ```

5. Record the provider's checksums for the computers that will run it, in both folders, and commit `.terraform.lock.hcl`:

   ```bash
   terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
   ```

6. Two emails arrive from AWS, one for each group of alarms. Don't click the link in either one. If you do, anyone who sees an alarm can switch that group off with its unsubscribe link, without signing in. Copy each link instead. In the SNS console, open **Subscriptions**, choose the pending one, press **Confirm subscription** and paste the link there.

7. Check that the record is arriving. This should show `true`, a time in the last few minutes and no error:

   ```bash
   aws cloudtrail get-trail-status --name shop-prod --region eu-west-2 --query '[IsLogging, LatestDeliveryTime, LatestDeliveryError]'
   ```

8. Set off two alarms on purpose. The first command should fail because it can't find the secret's *value*. Any other error means the wrong account or region. The second makes a user with no access and removes it again, which tests the alarms that AWS announces in another region. An email should follow each one within a few minutes:

   ```bash
   aws secretsmanager get-secret-value --secret-id admin-credentials-shop-prod --region eu-west-2
   aws iam create-user --user-name alarm-test && aws iam delete-user --user-name alarm-test
   ```

9. In `infra/main/versions.tf`, put the `state_bucket` output in `bucket` and the `state_key_arn` output in `kms_key_id`. Leave `key` as it is. Then sign out of the admin session.

Later changes to `infra/bootstrap` go through review like everything else, and then a person applies them. The daily check reports it if they forget.

Add `.terraform/`, `*.tfstate*` and `tfplan` to `.gitignore`. Don't ignore `.terraform.lock.hcl`.

## Sign-ins for the AI agent

It needs to read settings, push branches and open pull requests, and nothing else. Give it sign-ins of its own, because a person's can usually do much more:

- **AWS:** a separate user in Identity Center, because a sign-in there opens every role its user has, and yours would bring your admin role along. Give it one permission set, called `ReadSettings`, with two of AWS's policies, `SecurityAudit` to read settings and `AWSResourceExplorerReadOnlyAccess` to find things. Add an inline policy that denies `rds:Download*` and `cognito-idp:ListUsers*`, or it can also read database logs and lists of the app's users. It can't open stored files, table rows or secrets, but settings can include the environment variables of a container.
- **GitHub:** a fine-grained token for this repository only, with an end date. Allow it to write Contents, Pull requests and Workflows, and to read Actions. Leave out Administration. The usual `gh auth login` can do nearly everything its owner can, which for an admin includes switching off the review rules.

## When things already exist

Most accounts aren't empty. Record what's there first and improve it later, in separate changes. That way you never rebuild something people are using.

**1. Find out what's there.** With [the agent's read-only sign-in](#sign-ins-for-the-ai-agent):

```bash
aws resource-explorer-2 search --query-string "region:eu-west-2" --query 'Resources[].Arn' --output text | tr '\t' '\n' | sort
```

This can miss things, so compare it with the services on the bill. Show the person the list, and ask what's still used and what created it. Leave out anything that another tool looks after. A tag starting `aws:cloudformation:` means CloudFormation does, and two owners will undo each other's changes.

**2. Draft the code outside the repository.** In an empty folder, put the provider and one `import` block for each thing, with no `backend`. Terraform can then describe what it finds, without going near the real state:

```bash
terraform init && terraform plan -generate-config-out=generated.tf
```

Treat that file as notes. When we tried it on made-up resources, the database code didn't pass a plan, kept every weak setting, and said to skip the final snapshot. The container code had a secret in it, copied from an environment variable.

- **Never commit a secret you find this way.** Tell the person, because everyone who can read the settings can already read it. Have it changed and moved to Secrets Manager before you import that container.
- Copy across only the arguments you need, and add `prevent_destroy` to anything that holds data.

**3. Import in small pull requests.** Start with something that wouldn't be missed, and leave the database until the route has worked a few times. Put the `import` block next to the code:

```hcl
import {
  to = aws_db_instance.main
  id = "shop" # the name it has now
}
```

- **The plan should say 0 to add, 0 to change, 0 to destroy.** Tags from `default_tags` are fine. So are four settings on a database that exist only in Terraform: `final_snapshot_identifier`, `skip_final_snapshot`, `delete_automated_backups` and `apply_immediately`. Never set `skip_final_snapshot = true` to make those go away, because it gives up the last copy. If the plan wants to change anything else, correct the code, not the cloud.
- **Don't rename things to fit** the `shop-prod-` pattern. A new `identifier` renames the live database and changes its address. Add the exact old name to the role instead, as in [Give the pipeline more access](#give-the-pipeline-more-access).
- **Existing roles** outside `/app/` are out of the pipeline's reach. Create new ones there, move the app over, then have a person remove the old ones.
- **Things that are already public** go in `public.txt`, with the date they'll be closed.
- After the first import has been applied, the person sets `INFRA_LIVE`. From then on, a plan that imports everything into an empty state is stopped, because that usually means the state is missing.

**4. Then fix the weak settings,** one at a time. Some of them interrupt a live system:

| Change | What happens to a live one |
|---|---|
| Encrypt a database | Terraform replaces it, and the data goes with it. The plan check stops this. A person makes an encrypted copy, moves the app to it, and then you import the copy |
| Turn on backups when they were off | A short outage |
| `manage_master_user_password` | The password changes, so anything using the old one stops. Give the app its own database user first |
| Make a database private | Anything that connects from outside is cut off. Find out what does first |
| Run in two zones | No outage, but it can be slow for a while |
| The storage block in `account.tf` | Every public bucket and bucket website in the account stops being public, in every region. Move those behind CloudFront first, or leave that part out until you have |
| The server default in `account.tf` | New servers must use the newer way to fetch their credentials (IMDSv2). When an old scaling group next adds one, days later, it may not start properly. Containers on servers also need `http_put_response_hop_limit = 2`. Leave it out until someone has checked |
| The analyzer in `account.tf` | It fails if the region already has one of its type. Keep the old one and take ours out |
| Image tags that can't be overwritten | A pipeline that pushes `latest` each time starts to fail |

RDS holds some changes until its maintenance window unless you set `apply_immediately`. Applied doesn't mean live, so check `PendingModifiedValues`.

**5. Retire the old route.** Two pipelines changing the same things will fight. Once the new one has made a real change, a person turns off the old workflow. If it used a stored key, they check when it was last used, switch it off, wait a week, then delete it:

```bash
aws iam get-access-key-last-used --access-key-id AKIAEXAMPLE
aws iam update-access-key --user-name old-deploy --access-key-id AKIAEXAMPLE --status Inactive
```

An older pipeline may sign in with a role instead, sometimes an admin one that every repository can use. That goes round every limit here. List the roles that let GitHub in, and have a person remove the ones nobody needs:

```bash
aws iam list-roles | jq -r '.Roles[]
  | select(.AssumeRolePolicyDocument | tostring | contains("token.actions.githubusercontent.com")) | .RoleName'
```

**If there's already Terraform,** don't import anything again. Move its state. While nobody else is applying, a person changes the `backend` block and runs `terraform init -migrate-state`. A plan before and a plan after must both say "No changes". If the state was ever committed to git, treat every secret in it as leaked. Expect the code check to refuse modules and providers from outside, and deal with those before moving.

## If the state is missing

When a plan offers to build everything again, stop and change nothing. It's usually the wrong folder, bucket, key, region or account, so compare the `backend` block with the one the last good run used.

If the file really has gone, the bucket still has its earlier versions. While nothing else is running, a person with admin access finds the last good one and puts it back:

```bash
bucket=shop-prod-tfstate-111122223333 file=main/terraform.tfstate
aws s3api list-object-versions --bucket "$bucket" --prefix "$file" --output table \
  --query "Versions[?Key=='$file'] | [:10].[LastModified,Size,VersionId]"
aws s3api copy-object --bucket "$bucket" --key "$file" --copy-source "$bucket/$file?versionId=VERSION_ID"
```

A much smaller file than the rest is an empty state, so choose the newest one before it. The next plan should show only what has changed since then. The activity record shows who removed it.

## Give the pipeline more access

The apply role starts with a network, containers, load balancers, log groups and RDS, in one region. Before the app uses any other AWS service for the first time, such as a queue, the role needs to know about it. Without that the plan still passes, because the plan role can read nearly everything, and then the apply stops halfway.

1. In a pull request of its own, add the service to `ServicesThisAppUses` in `infra/bootstrap`: what Terraform needs to create, read, change, tag and delete it. Leave out deleting if it holds data. Limit it by name where AWS allows that, such as `arn:aws:sqs:eu-west-2:111122223333:shop-prod-*`.
2. If the app needs it while running, widen `boundary` too. That's the most any app role can ever do, whatever its own policy says.
3. If the plan is refused a read, add that one to `ReadsThatSecurityAuditLacks`.
4. A person applies `infra/bootstrap`. Then merge the change that uses the service.

If an apply is still refused, the error names the action and the resource. Add those, not the whole service.

This example runs containers on Fargate, so it blocks starting servers. If the app needs servers, add `ec2:RunInstances` to `ServicesThisAppUses` and take it out of `NoWayInOrOut`. Leave the others there. Changing an existing server's start-up script, for example, is a way to run commands with that server's access.

App roles go under `/app/` and carry the boundary, or AWS refuses to create them. So does the role that writes network flow logs. Name the app's buckets, secrets, image repositories and services starting with `shop-prod-`, because the limits go by name. In each role's own policy, name the exact secret and bucket it uses.

## Weak defaults to set yourself

These pass `validate` and still leave you exposed. Terraform's defaults are often weaker than what the AWS console picks.

| Resource | Left alone | Set |
|---|---|---|
| `aws_db_instance` | Not encrypted, no backups, can be deleted | As in the example below |
| `aws_rds_cluster` | One day of backups, can be deleted | `backup_retention_period`, `deletion_protection`, `storage_encrypted` |
| `aws_lb` | Can be deleted, accepts malformed headers | `enable_deletion_protection`, `drop_invalid_header_fields` |
| `aws_lb_listener` | Accepts old TLS versions (`ELBSecurityPolicy-2016-08`) | `ssl_policy = "ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09"` |
| `aws_ecr_repository` | A tag can be overwritten | `image_tag_mutability = "IMMUTABLE"` |
| `aws_kms_key` | Never rotates | `enable_key_rotation = true` |
| `aws_cloudwatch_log_group` | Kept for ever. Renaming one deletes the old one, which the apply role can't do, so the apply stops halfway | `retention_in_days`, `skip_destroy = true` |
| `aws_security_group` with separate rules | A rule that someone adds by hand goes unnoticed | `aws_vpc_security_group_rules_exclusive` |
| `aws_dynamodb_table` | No recovery, can be deleted | `point_in_time_recovery`, `deletion_protection_enabled` |
| `aws_eks_cluster` | Control address open to the internet | Private access on, public access off or limited |
| `aws_cloudtrail` | One region, changes to logs not detectable | `is_multi_region_trail`, `enable_log_file_validation` |
| S3 backend | No lock, so two runs can collide | `use_lockfile = true` |

Removing a protective resource from the code usually switches the protection off. Treat it like deleting a database.

An example with these set. The scanner's two exceptions show what a useful reason looks like:

```hcl
resource "aws_db_instance" "main" {
  #checkov:skip=CKV_AWS_118:standard metrics and alarms are enough for this database
  #checkov:skip=CKV_AWS_353:standard metrics and alarms are enough for this database
  identifier                          = "shop-prod"
  engine                              = "postgres"
  engine_version                      = "17"
  instance_class                      = "db.t4g.small"
  allocated_storage                   = 20
  db_name                             = "shop"
  username                            = "shop"
  manage_master_user_password         = true # AWS makes it and changes it every seven days, so it never reaches the state
  db_subnet_group_name                = aws_db_subnet_group.private.name
  vpc_security_group_ids              = [aws_security_group.db.id]
  publicly_accessible                 = false
  storage_encrypted                   = true
  multi_az                            = true
  backup_retention_period             = 14
  delete_automated_backups            = false
  deletion_protection                 = true
  copy_tags_to_snapshot               = true
  final_snapshot_identifier           = "shop-prod-final"
  iam_database_authentication_enabled = true
  auto_minor_version_upgrade          = true
  enabled_cloudwatch_logs_exports     = ["postgresql", "upgrade"]
  lifecycle { prevent_destroy = true }
}

resource "aws_iam_role" "web" {
  name                 = "shop-prod-web"
  path                 = "/app/"
  permissions_boundary = "arn:aws:iam::111122223333:policy/platform/shop-prod-boundary" # the boundary_arn output
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "ecs-tasks.amazonaws.com" }
      Condition = { # only for containers in this account and region
        StringEquals = { "aws:SourceAccount" = "111122223333" }
        ArnLike      = { "aws:SourceArn" = "arn:aws:ecs:eu-west-2:111122223333:*" }
      }
    }]
  })
}

resource "aws_ecs_service" "web" {
  name            = "shop-prod-web"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.web.arn
  desired_count   = 2
  launch_type     = "FARGATE"
  network_configuration {
    subnets          = var.private_subnets
    security_groups  = [aws_security_group.web.id]
    assign_public_ip = false
  }
  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }
  lifecycle { ignore_changes = [task_definition] } # the release workflow owns this
}
```

AWS changes that password every seven days. A container that reads it once, at the start, can't connect a week later. Have the app read the secret whenever it opens a connection, or give it a database user of its own that signs in through IAM.

The scan will also ask for things that are choices, such as load balancer logs, network flow logs, a web firewall and your own keys for images and logs. Add them, or write down why not.

## The record and the alarms

`watch.tf` keeps a record of what happens in the account for a year, in a bucket that neither the pipeline nor the app can change. It emails someone about things that shouldn't happen in normal work:

| Alarm | What it means |
|---|---|
| `decoy-opened`, `decoy-refused` | Someone tried to read a secret that looks valuable and does nothing. An attacker who tries every key they find will usually touch it |
| `root-used` | The root user signed in or changed something |
| `new-login` | Someone made a user, a password, an access key or a new outside sign-in. Identity Center sets this off once, when it's first used in the account |
| `watch-changed` | Someone changed the recording, an alarm or an encryption key |
| `record-changed` | Someone deleted part of the record, or changed the bucket it's in |
| `refused` | The pipeline or the app tried something it isn't allowed to do. Expect a few while you're still building. After that, treat each one as real |
| `emergency-used` | Someone changed something by hand with the emergency sign-in, as described in [pipeline.md](pipeline.md#when-it-cant-wait). It sends one email for each change |

**Reading an alarm.** The email is the raw event. Look for `eventName` (what), `userIdentity` and its `arn` (who), `sourceIPAddress` (from where) and `errorMessage`.

**What they don't hear.** They cover your main region, and the things AWS announces elsewhere: root sign-ins, and changes to users, roles, DNS and CloudFront. Other regions are recorded but nobody is told. Reading a file from storage doesn't set one off, and neither does an admin who gives more rights to a role that already exists.

- AWS stops emailing an address that gets more than ten messages a second, until someone confirms it again. That's why the alarms that can come in floods have a group of their own, and why the daily check looks at both.
- If your organisation already has a trail for every account, remove the trail and its bucket from the file, because a second one costs money. Keep the alarms. They need a trail to be running somewhere.
- If your organisation blocks `us-east-1`, `us-east-2` or `us-west-2`, the apply stops there. Ask for EventBridge to be allowed in them. Without `us-east-1`, nobody hears about new users and roles.
- Decide how long to keep the record and write it down. No rule picks the number, but you'll be held to the one you choose.
- An admin can still delete the record, by first changing the bucket's policy. That sends an email. For an audit, or once several people have admin access, send the record to a separate account.
- Set a spending alert as well, and turn on GuardDuty if the budget allows. It spots stolen credentials and odd behaviour that these don't cover.

Before an audit, or after anything suspicious, check that nothing has been removed from the record or changed in it. This needs admin access, because it opens the record itself:

```bash
aws cloudtrail validate-logs --region eu-west-2 --start-time 2026-12-01T00:00:00Z \
  --trail-arn arn:aws:cloudtrail:eu-west-2:111122223333:trail/shop-prod
```

Don't mention the decoy in the README or name it in a diagram.

## Make stolen app credentials useless elsewhere

Someone who breaks into the app can take the role's temporary credentials and use them from their own computer. Once the network exists, fill in `app_network` in `terraform.tfvars`, and AWS refuses those credentials from anywhere else:

```hcl
app_network = { vpc_id = "vpc-0abc", nat_ips = ["203.0.113.10/32"] } # every NAT gateway's public address
```

- A missing NAT address cuts the app off from AWS. Try it on the test account first, and update this before changing the network.
- It doesn't help while the attacker is still inside the app, so limit where the app can connect as well. Give its security group outbound rules only for the database, AWS and the other services it really calls.

## What this doesn't stop

- **An approved bad change.** The apply role can turn off a database's protection. It can also shorten its backups or switch them off, which deletes the automatic ones. The plan check stops a change to the backups unless someone lists it with a reason. The role can't delete a database or its snapshots, make one public or share a copy. To keep copies that it can't affect at all, have a person add AWS Backup with a locked vault.
- **An admin.** Someone with admin access to AWS or GitHub can undo all of it. Keep that to very few people, and use it rarely.
- **Someone inside the app.** They can do whatever the app can, for as long as they're in. That's why each role should reach so little.
- **Reading settings.** The plan role can't read stored files, table rows, secrets or logs, but it can see how everything is configured. Settings can hold secrets, for example in the environment variables of a container or a function. Don't put any there.
- **An approval by an agent.** A token that can open pull requests can also approve other people's, in its owner's name. GitHub can't tell the two apart, so tell agents never to approve, and have people look now and then at what was approved in their name.

To delete a database on purpose, a person with admin access does it by hand after taking a final snapshot. Then a pull request removes it from the code.

## Files

`infra/bootstrap/terraform.tfvars`:

```hcl infra/bootstrap/terraform.tfvars
account_id     = "111122223333"
region         = "eu-west-2"
name           = "shop-prod"
github_subject = "repo:acme@123456/shop@456789" # sub_claim_prefix from step 1
github_repo    = "acme/shop"                    # the plain name, without numbers
environment    = "production"
alert_email    = "alerts@example.com" # a shared inbox that someone reads

reviews_enforced = true # false on a free private GitHub repository; see pipeline.md
# hand_deployers = "Deploy" # only if named people may apply by hand; see pipeline.md
```

`infra/bootstrap/main.tf`:

```hcl infra/bootstrap/main.tf
terraform {
  required_version = ">= 1.11"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

variable "account_id" { type = string }
variable "region" { type = string }
variable "name" { type = string }           # shop-prod
variable "github_subject" { type = string } # step 1 prints it
variable "github_repo" { type = string }    # acme/shop
variable "environment" { type = string }    # production
variable "reviews_enforced" { type = bool } # false on a free private repository, or anyone who can push could use them

variable "hand_deployers" { # an Identity Center permission set whose people may use the apply and release roles by hand
  type    = string
  default = null
}

variable "app_network" { # fill in once the network exists, so stolen app credentials don't work elsewhere
  type    = object({ vpc_id = string, nat_ips = list(string) })
  default = null
}

provider "aws" {
  region              = var.region
  allowed_account_ids = [var.account_id] # stops an apply to the wrong account
  default_tags { tags = { managed-by = "terraform", stack = "bootstrap" } }
}

locals {
  arn    = "arn:aws:iam::${var.account_id}"
  github = "token.actions.githubusercontent.com"

  main_state      = "${aws_s3_bucket.state.arn}/main/terraform.tfstate"
  bootstrap_state = "${aws_s3_bucket.state.arn}/bootstrap/terraform.tfstate"
  record          = "arn:aws:s3:::${var.name}-trail-${var.account_id}" # the activity record, made in watch.tf

  # Who can use each role. Every line must match exactly, down to the workflow file as it is on main. That way a branch
  # can't use a version it has changed, and no other workflow can use the role. To rename a file, change it here first.
  roles = {
    plan = [
      { sub = "${var.github_subject}:pull_request", file = "plan-with-access.yml" },
      { sub = "${var.github_subject}:ref:refs/heads/main", file = "terraform-drift.yml" },
    ]
    apply   = [{ sub = "${var.github_subject}:environment:${var.environment}-infra", file = "terraform-apply.yml" }]
    release = [{ sub = "${var.github_subject}:environment:${var.environment}", file = "release.yml" }]
  }
}

# --- State -----------------------------------------------------------------

resource "aws_kms_key" "state" {
  #checkov:skip=CKV2_AWS_64:the default key policy leaves it to the roles below, which is what we want
  description         = "Terraform state"
  enable_key_rotation = true
  lifecycle { prevent_destroy = true }
}

resource "aws_s3_bucket" "state" {
  #checkov:skip=CKV_AWS_18:the trail in watch.tf records everyone who reads or writes this
  #checkov:skip=CKV_AWS_144:one region by choice, and versioning keeps every earlier state
  #checkov:skip=CKV2_AWS_61:old versions stay, because they are the way back from a lost state
  #checkov:skip=CKV2_AWS_62:nobody needs a message when the state changes
  bucket = "${var.name}-tfstate-${var.account_id}"
  lifecycle { prevent_destroy = true }
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.state.id
  rule {
    bucket_key_enabled = true
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.state.arn
    }
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket                  = aws_s3_bucket.state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

data "aws_iam_policy_document" "state_bucket" {
  statement {
    effect    = "Deny"
    actions   = ["s3:*"]
    resources = [aws_s3_bucket.state.arn, "${aws_s3_bucket.state.arn}/*"]
    principals {
      type        = "*"
      identifiers = ["*"]
    }
    condition {
      test     = "Bool"
      variable = "aws:SecureTransport"
      values   = ["false"]
    }
  }
}

resource "aws_s3_bucket_policy" "state" {
  bucket = aws_s3_bucket.state.id
  policy = data.aws_iam_policy_document.state_bucket.json
}

# --- Sign-in for the pipeline ----------------------------------------------

resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://${local.github}"
  client_id_list = ["sts.amazonaws.com"]
}

data "aws_iam_policy_document" "trust" {
  for_each = local.roles
  dynamic "statement" {
    for_each = each.value
    content {
      effect  = each.key == "plan" || var.reviews_enforced ? "Allow" : "Deny"
      actions = ["sts:AssumeRoleWithWebIdentity"]
      principals {
        type        = "Federated"
        identifiers = [aws_iam_openid_connect_provider.github.arn]
      }
      dynamic "condition" {
        for_each = {
          aud              = "sts.amazonaws.com"
          sub              = statement.value.sub
          job_workflow_ref = "${var.github_repo}/.github/workflows/${statement.value.file}@refs/heads/main"
        }
        content {
          test     = "StringEquals"
          variable = "${local.github}:${condition.key}"
          values   = [condition.value]
        }
      }
    }
  }
  dynamic "statement" { # so that work done by hand has the same limits as the pipeline
    for_each = each.key == "plan" ? [] : var.hand_deployers[*]
    content {
      actions = ["sts:AssumeRole"]
      principals {
        type        = "AWS"
        identifiers = ["${local.arn}:root"]
      }
      condition {
        test     = "ArnLike"
        variable = "aws:PrincipalArn"
        values   = ["${local.arn}:role/aws-reserved/sso.amazonaws.com*/AWSReservedSSO_${statement.value}_*"]
      }
    }
  }
}

resource "aws_iam_role" "pipeline" {
  for_each             = local.roles
  name                 = "${var.name}-${each.key}"
  path                 = "/platform/"
  assume_role_policy   = data.aws_iam_policy_document.trust[each.key].json
  max_session_duration = each.key == "apply" ? 7200 : 3600
}

# Apply can write the main state. Plan can read both, so drift in this stack shows up too.
data "aws_iam_policy_document" "state_access" {
  for_each = toset(["apply", "plan"])
  statement {
    actions   = ["s3:ListBucket"]
    resources = [aws_s3_bucket.state.arn]
  }
  statement {
    actions   = each.key == "apply" ? ["s3:GetObject", "s3:PutObject"] : ["s3:GetObject"]
    resources = each.key == "apply" ? [local.main_state] : [local.main_state, local.bootstrap_state]
  }
  dynamic "statement" {
    for_each = each.key == "apply" ? [1] : []
    content {
      actions   = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"]
      resources = ["${local.main_state}.tflock"]
    }
  }
  statement {
    actions   = each.key == "apply" ? ["kms:Decrypt", "kms:Encrypt", "kms:GenerateDataKey"] : ["kms:Decrypt"]
    resources = [aws_kms_key.state.arn]
  }
}

resource "aws_iam_role_policy" "state_access" {
  for_each = toset(["apply", "plan"])
  name     = "state"
  role     = aws_iam_role.pipeline[each.key].id
  policy   = data.aws_iam_policy_document.state_access[each.key].json
}

# --- Plan role: settings, not data -----------------------------------------

resource "aws_iam_role_policy_attachment" "plan" {
  role       = aws_iam_role.pipeline["plan"].name
  policy_arn = "arn:aws:iam::aws:policy/SecurityAudit" # ReadOnlyAccess would read logs and customer lists as well
}

data "aws_iam_policy_document" "plan" {
  statement {
    sid     = "ReadsThatSecurityAuditLacks" # when a new service needs another one, name it here
    actions = ["application-autoscaling:ListTagsForResource", "s3:ListTagsForResource"]
    resources = [
      "arn:aws:application-autoscaling:${var.region}:${var.account_id}:scalable-target/*",
      "arn:aws:s3:::*",
    ]
  }
  statement {
    sid           = "NoObjectsExceptState"
    effect        = "Deny"
    actions       = ["s3:GetObject", "s3:GetObjectVersion"]
    not_resources = [local.main_state, local.bootstrap_state]
  }
  statement {
    sid    = "NoData" # these stay shut even if you later attach a wider policy
    effect = "Deny"
    actions = [
      "athena:GetQueryResults*", "cognito-idp:AdminGetUser", "cognito-idp:ListUsers*", "dynamodb:BatchGetItem",
      "dynamodb:GetItem", "dynamodb:GetRecords", "dynamodb:PartiQLSelect", "dynamodb:Query", "dynamodb:Scan",
      "kinesis:GetRecords", "logs:FilterLogEvents", "logs:GetLogEvents", "logs:GetLogRecord", "logs:GetQueryResults",
      "logs:StartLiveTail", "logs:StartQuery", "rds:Download*", "secretsmanager:BatchGetSecretValue",
      "secretsmanager:GetSecretValue", "sqs:ReceiveMessage", "ssm:GetParameter*",
    ]
    resources = ["*"]
  }
}

resource "aws_iam_role_policy" "plan" {
  name   = "settings-only"
  role   = aws_iam_role.pipeline["plan"].id
  policy = data.aws_iam_policy_document.plan.json
}

# --- Apply role: only the services this app uses, and no way to widen itself ---

data "aws_iam_policy_document" "boundary" { # the most any role the pipeline creates can do
  statement {
    actions   = ["ecr:GetAuthorizationToken", "logs:DescribeLogGroups"]
    resources = ["*"] # AWS offers no narrower choice for these two
  }
  statement {
    actions = [
      "ecr:BatchGetImage", "ecr:GetDownloadUrlForLayer", "kms:Decrypt", "kms:GenerateDataKey", "logs:CreateLogStream",
      "logs:DescribeLogStreams", "logs:PutLogEvents", "rds-db:connect", "secretsmanager:GetSecretValue",
    ]
    resources = [
      "arn:aws:ecr:${var.region}:${var.account_id}:repository/${var.name}-*",
      "arn:aws:kms:${var.region}:${var.account_id}:key/*",
      "arn:aws:logs:${var.region}:${var.account_id}:log-group:*",
      "arn:aws:rds-db:${var.region}:${var.account_id}:dbuser:*",
      "arn:aws:secretsmanager:${var.region}:${var.account_id}:secret:${var.name}-*",
      "arn:aws:secretsmanager:${var.region}:${var.account_id}:secret:rds!*",
    ]
  }
  statement {
    actions   = ["s3:DeleteObject", "s3:GetObject", "s3:ListBucket", "s3:PutObject"]
    resources = ["arn:aws:s3:::${var.name}-*"] # so name the app's buckets shop-prod-...
    condition {                                # an attacker can give their own bucket a name that starts the same way
      test     = "StringEquals"
      variable = "aws:ResourceAccount"
      values   = [var.account_id]
    }
  }
  statement {
    sid       = "NotTheStateOrTheRecord"
    effect    = "Deny"
    actions   = ["s3:*"]
    resources = [aws_s3_bucket.state.arn, "${aws_s3_bucket.state.arn}/*", local.record, "${local.record}/*"]
  }
  statement {
    sid       = "NorTheirKeys"
    effect    = "Deny"
    actions   = ["kms:*"]
    resources = [aws_kms_key.state.arn, aws_kms_key.watch.arn]
  }
  dynamic "statement" { # not through our VPC, not from our addresses and not AWS acting for us
    for_each = var.app_network[*]
    content {
      sid         = "OnlyFromOurNetwork"
      effect      = "Deny"
      not_actions = ["rds-db:connect"] # database sign-in can't see these conditions, and the database isn't public anyway
      resources   = ["*"]
      condition {
        test     = "StringNotEqualsIfExists"
        variable = "aws:SourceVpc"
        values   = [statement.value.vpc_id]
      }
      condition {
        test     = "NotIpAddressIfExists"
        variable = "aws:SourceIp"
        values   = statement.value.nat_ips
      }
      condition {
        test     = "BoolIfExists"
        variable = "aws:ViaAWSService"
        values   = ["false"]
      }
    }
  }
}

resource "aws_iam_policy" "boundary" {
  name   = "${var.name}-boundary"
  path   = "/platform/"
  policy = data.aws_iam_policy_document.boundary.json
}

data "aws_iam_policy_document" "apply" {
  #checkov:skip=CKV_AWS_356:limited to these services and one region; role changes are limited below
  statement {
    sid = "ServicesThisAppUses" # a new service starts here, in a change of its own
    actions = [
      # the network
      "ec2:*Address", "ec2:*InternetGateway", "ec2:*NatGateway", "ec2:*NetworkAcl*", "ec2:*Route", "ec2:*RouteTable*",
      "ec2:*SecurityGroup*", "ec2:*Subnet*", "ec2:*Tags", "ec2:*Vpc", "ec2:*VpcAttribute", "ec2:*VpcCidrBlock",
      "ec2:*VpcEndpoint", "ec2:*VpcEndpoints", "ec2:CreateFlowLogs", "ec2:Describe*",
      # containers and load balancers
      "ecr:*", "ecs:*", "elasticloadbalancing:*",
      # log settings, not what's in the logs
      "logs:AssociateKmsKey", "logs:CreateLogGroup", "logs:Describe*", "logs:ListTagsForResource",
      "logs:PutRetentionPolicy", "logs:TagResource", "logs:UntagResource",
      # databases: create and change, never copy, restore or delete
      "rds:*DBClusterParameterGroup", "rds:*DBParameterGroup", "rds:*DBSubnetGroup", "rds:AddTagsToResource",
      "rds:CreateDBCluster", "rds:CreateDBInstance", "rds:Describe*", "rds:ListTagsForResource", "rds:ModifyDBCluster",
      "rds:ModifyDBInstance", "rds:RebootDBInstance", "rds:RemoveTagsFromResource",
    ]
    resources = ["*"]
    condition {
      test     = "StringEquals"
      variable = "aws:RequestedRegion"
      values   = [var.region]
    }
  }
  statement {
    sid       = "LetRdsKeepItsOwnPassword" # manage_master_user_password
    actions   = ["secretsmanager:CreateSecret", "secretsmanager:DescribeSecret", "secretsmanager:TagResource"]
    resources = ["arn:aws:secretsmanager:${var.region}:${var.account_id}:secret:rds!*"]
  }
  statement {
    sid       = "AndLookAtTheKeyForIt" # describes a key, and opens nothing
    actions   = ["kms:DescribeKey"]
    resources = ["arn:aws:kms:${var.region}:${var.account_id}:key/*"]
  }
  statement {
    sid       = "ReadRoles"
    actions   = ["iam:Get*", "iam:List*"]
    resources = ["*"]
  }
  statement {
    sid       = "ServiceRolesAwsNeeds" # missing in a new account
    actions   = ["iam:CreateServiceLinkedRole"]
    resources = ["${local.arn}:role/aws-service-role/*"]
    condition {
      test     = "StringEquals"
      variable = "iam:AWSServiceName"
      values   = ["ecs.amazonaws.com", "elasticloadbalancing.amazonaws.com", "rds.amazonaws.com"]
    }
  }
  statement {
    sid = "AppRolesOnlyInsideTheBoundary"
    actions = [
      "iam:AttachRolePolicy", "iam:CreateRole", "iam:DeleteRolePolicy", "iam:DetachRolePolicy",
      "iam:PutRolePermissionsBoundary", "iam:PutRolePolicy", "iam:UpdateAssumeRolePolicy",
    ]
    resources = ["${local.arn}:role/app/*"]
    condition {
      test     = "StringEquals"
      variable = "iam:PermissionsBoundary"
      values   = [aws_iam_policy.boundary.arn]
    }
  }
  statement {
    sid       = "TidyAppRoles"
    actions   = ["iam:DeleteRole", "iam:TagRole", "iam:UntagRole"]
    resources = ["${local.arn}:role/app/*"]
  }
  statement {
    sid       = "HandAppRolesToContainersAndFlowLogs"
    actions   = ["iam:PassRole"]
    resources = ["${local.arn}:role/app/*"]
    condition {
      test     = "StringEquals"
      variable = "iam:PassedToService"
      values   = ["ecs-tasks.amazonaws.com", "vpc-flow-logs.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy" "apply" {
  name   = "deploy"
  role   = aws_iam_role.pipeline["apply"].id
  policy = data.aws_iam_policy_document.apply.json
}

data "aws_iam_policy_document" "apply_deny" {
  statement {
    sid         = "HandsOffThePlatform"
    effect      = "Deny"
    not_actions = ["iam:Get*", "iam:List*"]
    resources   = ["${local.arn}:role/platform/*", "${local.arn}:policy/platform/*", "${local.arn}:oidc-provider/*"]
  }
  statement {
    sid       = "BoundariesStayOn"
    effect    = "Deny"
    actions   = ["iam:DeleteRolePermissionsBoundary"]
    resources = ["*"]
  }
  statement {
    sid    = "StateStaysPut" # still holds if you later allow s3:* or kms:* for the app
    effect = "Deny"
    not_actions = [
      "kms:Decrypt", "kms:DescribeKey", "kms:Encrypt", "kms:GenerateDataKey", "s3:DeleteObject", "s3:GetObject",
      "s3:ListBucket", "s3:PutObject",
    ]
    resources = [aws_kms_key.state.arn, aws_s3_bucket.state.arn, "${aws_s3_bucket.state.arn}/*"]
  }
  statement {
    sid       = "NotTheBootstrapState"
    effect    = "Deny"
    actions   = ["s3:*"]
    resources = ["${aws_s3_bucket.state.arn}/bootstrap/*"]
  }
  statement {
    sid    = "AccountDefaultsStay" # set in account.tf
    effect = "Deny"
    actions = [
      "ec2:DisableEbsEncryptionByDefault", "ec2:ModifyInstanceMetadataDefaults", "s3:PutAccountPublicAccessBlock",
    ]
    resources = ["*"]
  }
  statement {
    sid    = "NoWayInOrOut" # shells, spare computers to misuse, copies of data for other accounts, wiped logs
    effect = "Deny"
    actions = [
      "ec2:AcceptVpcPeeringConnection", "ec2:CreateFleet", "ec2:CreateLaunchTemplateVersion",
      "ec2:CreateTrafficMirrorSession", "ec2:CreateVpcPeeringConnection", "ec2:DeleteFlowLogs", "ec2:ModifyImageAttribute",
      "ec2:ModifyInstanceAttribute", "ec2:ModifyLaunchTemplate", "ec2:ModifySnapshotAttribute", "ec2:RequestSpotFleet",
      "ec2:RequestSpotInstances", "ec2:RunInstances", "ec2:StartInstances", "ecr:PutRegistryPolicy",
      "ecr:PutReplicationConfiguration", "ecr:SetRepositoryPolicy", "ecs:ExecuteCommand", "logs:CreateExportTask",
      "logs:DeleteLogGroup", "logs:DeleteLogStream", "logs:PutAccountPolicy", "logs:PutSubscriptionFilter",
      "rds:ModifyDBClusterSnapshotAttribute", "rds:ModifyDBSnapshotAttribute", "rds:StartExportTask",
    ]
    resources = ["*"]
  }
  statement {
    sid       = "NoPublicDatabase" # however it's made, copies and restored backups included
    effect    = "Deny"
    actions   = ["rds:*"]
    resources = ["*"]
    condition {
      test     = "Bool"
      variable = "rds:PubliclyAccessible"
      values   = ["true"]
    }
  }
  statement {
    sid    = "NeverDeleteDataOrBackups"
    effect = "Deny"
    actions = [
      "rds:DeleteDBCluster", "rds:DeleteDBClusterAutomatedBackup", "rds:DeleteDBClusterSnapshot", "rds:DeleteDBInstance",
      "rds:DeleteDBInstanceAutomatedBackup", "rds:DeleteDBSnapshot",
    ]
    resources = ["*"]
  }
}

resource "aws_iam_role_policy" "apply_deny" {
  name   = "never"
  role   = aws_iam_role.pipeline["apply"].id
  policy = data.aws_iam_policy_document.apply_deny.json
}

# --- Release role: publish this app's image and restart it, nothing else ----

data "aws_iam_policy_document" "release" {
  statement {
    actions   = ["ecr:GetAuthorizationToken", "ecs:DescribeTaskDefinition"]
    resources = ["*"] # AWS offers no narrower choice for these two
  }
  statement {
    actions = [
      "ecr:BatchCheckLayerAvailability", "ecr:BatchGetImage", "ecr:CompleteLayerUpload", "ecr:DescribeImages",
      "ecr:InitiateLayerUpload", "ecr:PutImage", "ecr:UploadLayerPart",
    ]
    resources = ["arn:aws:ecr:${var.region}:${var.account_id}:repository/${var.name}-*"]
  }
  statement {
    actions = ["ecs:DescribeServices", "ecs:RegisterTaskDefinition", "ecs:UpdateService"]
    resources = [
      "arn:aws:ecs:${var.region}:${var.account_id}:service/${var.name}/*",
      "arn:aws:ecs:${var.region}:${var.account_id}:task-definition/${var.name}-*:*",
    ]
  }
  statement {
    actions   = ["iam:PassRole"]
    resources = ["${local.arn}:role/app/*"]
    condition {
      test     = "StringEquals"
      variable = "iam:PassedToService"
      values   = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy" "release" {
  name   = "release"
  role   = aws_iam_role.pipeline["release"].id
  policy = data.aws_iam_policy_document.release.json
}

# --- Nothing added by hand ---------------------------------------------------

# A policy that someone adds to these roles shows up in the daily check, and the next apply takes it off.
resource "aws_iam_role_policies_exclusive" "pipeline" {
  for_each = {
    plan    = [aws_iam_role_policy.plan.name, aws_iam_role_policy.state_access["plan"].name]
    release = [aws_iam_role_policy.release.name]
    apply = [
      aws_iam_role_policy.apply.name, aws_iam_role_policy.apply_deny.name, aws_iam_role_policy.state_access["apply"].name,
      aws_iam_role_policy.watch_deny.name,
    ]
  }
  role_name    = aws_iam_role.pipeline[each.key].name
  policy_names = each.value
}

resource "aws_iam_role_policy_attachments_exclusive" "pipeline" {
  for_each    = aws_iam_role.pipeline
  role_name   = each.value.name
  policy_arns = each.key == "plan" ? [aws_iam_role_policy_attachment.plan.policy_arn] : []
}

output "state_bucket" { value = aws_s3_bucket.state.bucket }
output "state_key_arn" { value = aws_kms_key.state.arn }
output "boundary_arn" { value = aws_iam_policy.boundary.arn }
output "role_arns" { value = { for name, role in aws_iam_role.pipeline : name => role.arn } }
```

`infra/bootstrap/watch.tf`:

```hcl infra/bootstrap/watch.tf
# Records what happens in the account, and emails a person about the few things that should never happen.
# If your organisation already has a trail for every account, remove the trail and its bucket. Keep the rest.

variable "alert_email" { type = string }

locals {
  trail       = "arn:aws:cloudtrail:${var.region}:${var.account_id}:trail/${var.name}"
  alarm_rules = "arn:aws:events:*:${var.account_id}:rule/${var.name}-alarm-*"
  home_bus    = "arn:aws:events:${var.region}:${var.account_id}:event-bus/default"
}

# --- The record --------------------------------------------------------------

data "aws_iam_policy_document" "watch_key" {
  #checkov:skip=CKV_AWS_109:a key's own policy, where * means this key
  #checkov:skip=CKV_AWS_111:a key's own policy, where * means this key
  #checkov:skip=CKV_AWS_356:a key's own policy, where * means this key
  statement {
    actions   = ["kms:*"]
    resources = ["*"]
    principals {
      type        = "AWS"
      identifiers = ["${local.arn}:root"]
    }
  }
  statement {
    actions   = ["kms:Decrypt", "kms:DescribeKey", "kms:GenerateDataKey*"]
    resources = ["*"]
    principals {
      type        = "Service"
      identifiers = ["cloudtrail.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "aws:SourceArn"
      values   = [local.trail]
    }
  }
  statement { # don't add a condition here: AWS doesn't support one, and the alarms would stop without a word
    actions   = ["kms:Decrypt", "kms:GenerateDataKey*"]
    resources = ["*"]
    principals {
      type        = "Service"
      identifiers = ["events.amazonaws.com"]
    }
  }
}

resource "aws_kms_key" "watch" {
  description         = "Activity log and alerts"
  enable_key_rotation = true
  policy              = data.aws_iam_policy_document.watch_key.json
  lifecycle { prevent_destroy = true } # without this key, nobody can read the record
}

resource "aws_s3_bucket" "trail" {
  #checkov:skip=CKV_AWS_18:the trail itself records every deletion in here
  #checkov:skip=CKV_AWS_144:one region by choice; for an audit, send the record to a separate account instead
  #checkov:skip=CKV2_AWS_61:nothing is deleted until you have decided how long to keep it
  #checkov:skip=CKV2_AWS_62:the record-changed alarm does this
  bucket              = "${var.name}-trail-${var.account_id}"
  object_lock_enabled = true
  lifecycle { prevent_destroy = true }
}

resource "aws_s3_bucket_versioning" "trail" {
  bucket = aws_s3_bucket.trail.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_object_lock_configuration" "trail" {
  bucket = aws_s3_bucket.trail.id
  rule {
    default_retention {
      mode = "GOVERNANCE" # COMPLIANCE can't be shortened by anyone, including you
      days = 365          # the time you've promised to keep it
    }
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "trail" {
  bucket = aws_s3_bucket.trail.id
  rule {
    bucket_key_enabled = true
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.watch.arn
    }
  }
}

resource "aws_s3_bucket_public_access_block" "trail" {
  bucket                  = aws_s3_bucket.trail.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

data "aws_iam_policy_document" "trail_bucket" {
  statement {
    actions   = ["s3:GetBucketAcl", "s3:PutObject"]
    resources = [aws_s3_bucket.trail.arn, "${aws_s3_bucket.trail.arn}/AWSLogs/${var.account_id}/*"]
    principals {
      type        = "Service"
      identifiers = ["cloudtrail.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "aws:SourceArn"
      values   = [local.trail]
    }
  }
  statement {
    sid       = "NobodySkipsTheLock" # an admin can still remove this line, and that sets off record-changed
    effect    = "Deny"
    actions   = ["s3:BypassGovernanceRetention"]
    resources = ["${aws_s3_bucket.trail.arn}/*"]
    principals {
      type        = "*"
      identifiers = ["*"]
    }
  }
  statement {
    sid       = "EncryptedConnectionsOnly"
    effect    = "Deny"
    actions   = ["s3:*"]
    resources = [aws_s3_bucket.trail.arn, "${aws_s3_bucket.trail.arn}/*"]
    principals {
      type        = "*"
      identifiers = ["*"]
    }
    condition {
      test     = "Bool"
      variable = "aws:SecureTransport"
      values   = ["false"]
    }
  }
}

resource "aws_s3_bucket_policy" "trail" {
  bucket = aws_s3_bucket.trail.id
  policy = data.aws_iam_policy_document.trail_bucket.json
}

resource "aws_cloudtrail" "this" {
  #checkov:skip=CKV_AWS_252:alerts come from the rules below
  #checkov:skip=CKV2_AWS_10:alerts come from the rules below, without paying to store the log twice
  name                       = var.name
  s3_bucket_name             = aws_s3_bucket.trail.id
  kms_key_id                 = aws_kms_key.watch.arn
  is_multi_region_trail      = true
  enable_log_file_validation = true
  depends_on                 = [aws_s3_bucket_policy.trail]

  # What to record. Asking for anything about files replaces the usual list, so the first line puts that back.
  dynamic "advanced_event_selector" {
    for_each = {
      "Every change, and every look at settings" = { eventCategory = ["Management"] }
      "Who opens the Terraform state" = {
        eventCategory = ["Data"], "resources.type" = ["AWS::S3::Object"], "resources.ARN" = ["${aws_s3_bucket.state.arn}/"]
      }
      "Who deletes from this record" = {
        eventCategory = ["Data"], "resources.type" = ["AWS::S3::Object"], "resources.ARN" = ["${aws_s3_bucket.trail.arn}/"]
        eventName     = ["DeleteObject", "DeleteObjects"]
      }
    }
    content {
      name = advanced_event_selector.key
      dynamic "field_selector" {
        for_each = advanced_event_selector.value
        content {
          field       = field_selector.key
          equals      = field_selector.key == "resources.ARN" ? null : field_selector.value
          starts_with = field_selector.key == "resources.ARN" ? field_selector.value : null
        }
      }
    }
  }
}

# --- The alarms --------------------------------------------------------------

# Looks valuable and does nothing. Nobody has a reason to read it, so anyone who tries is worth a call.
resource "aws_secretsmanager_secret" "decoy" {
  #checkov:skip=CKV2_AWS_57:it holds nothing, so there is nothing to rotate
  name        = "admin-credentials-${var.name}" # outside what app roles may open
  description = "Production administrator access"
  kms_key_id  = aws_kms_key.watch.arn
}

locals {
  alarms = {
    decoy-opened = {
      eventSource = ["secretsmanager.amazonaws.com"]
      eventName   = ["GetSecretValue"]
      requestParameters = { secretId = [
        aws_secretsmanager_secret.decoy.name,
        { prefix = "arn:aws:secretsmanager:${var.region}:${var.account_id}:secret:${aws_secretsmanager_secret.decoy.name}" },
      ] }
    }
    decoy-refused = { # when AWS says no, the name is only in the error message
      eventSource  = ["secretsmanager.amazonaws.com"]
      errorMessage = [{ wildcard = "*${aws_secretsmanager_secret.decoy.name}*" }]
    }
    root-used = { # the account's owner, which nobody needs from day to day
      readOnly     = [false]
      userIdentity = { type = ["Root"], invokedBy = [{ exists = false }] }
    }
    new-login = { # people come in through Identity Center and the pipeline through GitHub, so nobody needs these
      eventSource = ["iam.amazonaws.com"]
      eventName   = ["CreateAccessKey", "CreateLoginProfile", "CreateOpenIDConnectProvider", "CreateSAMLProvider", "CreateUser"]
    }
    watch-changed = { # leaves out the pipeline, which can't touch the alarms but may change the app's own rules
      eventSource = ["cloudtrail.amazonaws.com", "events.amazonaws.com", "kms.amazonaws.com", "sns.amazonaws.com"]
      eventName = [
        "DeleteRule", "DeleteTopic", "DeleteTrail", "DisableKey", "DisableRule", "PutEventSelectors", "PutKeyPolicy",
        "PutRule", "PutTargets", "RemoveTargets", "ScheduleKeyDeletion", "SetSubscriptionAttributes", "SetTopicAttributes",
        "StopLogging", "Unsubscribe", "UpdateTrail",
      ]
      userIdentity = { arn = [{ "anything-but" = { prefix = "arn:aws:sts::${var.account_id}:assumed-role/${var.name}-apply/" } }] }
    }
    record-changed = { # its settings, or a deleted file
      eventSource       = ["s3.amazonaws.com"]
      readOnly          = [false]
      requestParameters = { bucketName = [trimprefix(local.record, "arn:aws:s3:::")] }
    }
    refused = { # the pipeline or the app tried something it isn't allowed to do
      errorCode = [{ prefix = "AccessDenied" }, { suffix = "UnauthorizedOperation" }, "AuthorizationError"]
      userIdentity = { sessionContext = { sessionIssuer = {
        arn = [{ prefix = "${local.arn}:role/platform/" }, { prefix = "${local.arn}:role/app/" }]
      } } }
    }
    emergency-used = { # someone changed something by hand with the emergency sign-in
      readOnly     = [false]
      userIdentity = { sessionContext = { sessionIssuer = { userName = [{ prefix = "AWSReservedSSO_Emergency_" }] } } }
    }
  }
  busy = ["emergency-used", "record-changed", "refused"] # these can come in floods
}

resource "aws_cloudwatch_event_rule" "alarm" {
  for_each = local.alarms
  name     = "${var.name}-alarm-${each.key}"
  event_pattern = jsonencode({
    detail-type = [ # AWS's own pages spell the last one both ways
      "AWS API Call via CloudTrail", "AWS Console Sign In via CloudTrail", "AWS Console Signin via CloudTrail",
    ]
    detail = each.value
  })
  state = "ENABLED_WITH_ALL_CLOUDTRAIL_MANAGEMENT_EVENTS" # plain ENABLED misses reads
}

resource "aws_cloudwatch_event_target" "alarm" {
  for_each = local.alarms
  rule     = aws_cloudwatch_event_rule.alarm[each.key].name
  arn      = aws_sns_topic.alarm[contains(local.busy, each.key) ? "busy" : "rare"].arn
}

# Two topics, because AWS stops emailing an address that gets more than ten a second. A flood can't silence the rare ones.
resource "aws_sns_topic" "alarm" {
  for_each          = toset(["busy", "rare"])
  name              = "${var.name}-alarm-${each.key}"
  kms_master_key_id = aws_kms_key.watch.arn
}

data "aws_iam_policy_document" "alarm" {
  for_each = aws_sns_topic.alarm
  statement {
    actions   = ["sns:Publish"]
    resources = [each.value.arn]
    principals {
      type        = "Service"
      identifiers = ["events.amazonaws.com"]
    }
  }
}

resource "aws_sns_topic_policy" "alarm" {
  for_each = aws_sns_topic.alarm
  arn      = each.value.arn
  policy   = data.aws_iam_policy_document.alarm[each.key].json
}

resource "aws_sns_topic_subscription" "alarm" {
  for_each  = aws_sns_topic.alarm
  topic_arn = each.value.arn
  protocol  = "email" # a person has to confirm each one, as in foundation.md
  endpoint  = var.alert_email
}

# --- Events that AWS announces in another region -----------------------------

# Changes to users and roles are announced only in us-east-1, and root sign-ins in one of these three. Send them home.
locals {
  elsewhere = setsubtract(["us-east-1", "us-east-2", "us-west-2"], [var.region]) # never this one, or events would circle
}

resource "aws_cloudwatch_event_rule" "forward" {
  for_each      = local.elsewhere
  region        = each.key
  name          = "${var.name}-alarm-forward"
  event_pattern = jsonencode({ source = ["aws.cloudfront", "aws.iam", "aws.route53", "aws.signin"] })
  state         = "ENABLED_WITH_ALL_CLOUDTRAIL_MANAGEMENT_EVENTS"
}

resource "aws_cloudwatch_event_target" "forward" {
  for_each = local.elsewhere
  region   = each.key
  rule     = aws_cloudwatch_event_rule.forward[each.key].name
  arn      = local.home_bus
  role_arn = aws_iam_role.forward.arn
}

resource "aws_iam_role" "forward" {
  name = "${var.name}-forward"
  path = "/platform/"
  assume_role_policy = jsonencode({
    Version   = "2012-10-17"
    Statement = [{ Effect = "Allow", Action = "sts:AssumeRole", Principal = { Service = "events.amazonaws.com" } }]
  })
}

resource "aws_iam_role_policy" "forward" {
  name = "forward"
  role = aws_iam_role.forward.id
  policy = jsonencode({
    Version   = "2012-10-17"
    Statement = [{ Effect = "Allow", Action = "events:PutEvents", Resource = local.home_bus }]
  })
}

# --- Hands off ---------------------------------------------------------------

# Still holds if you later let the pipeline manage buckets, topics or rules for the app.
data "aws_iam_policy_document" "watch_deny" {
  statement {
    effect = "Deny"
    not_actions = [
      "cloudtrail:Describe*", "cloudtrail:Get*", "events:Describe*", "events:List*", "s3:GetBucket*", "sns:Get*", "sns:List*",
    ]
    resources = concat([for topic in aws_sns_topic.alarm : topic.arn], [
      local.trail, local.alarm_rules, local.record, "${local.record}/*", aws_kms_key.watch.arn,
      aws_secretsmanager_secret.decoy.arn,
    ])
  }
}

resource "aws_iam_role_policy" "watch_deny" {
  name   = "hands-off-the-alarms"
  role   = aws_iam_role.pipeline["apply"].id
  policy = data.aws_iam_policy_document.watch_deny.json
}
```

`infra/bootstrap/account.tf`. Leave out anything your organisation already sets for every account:

```hcl infra/bootstrap/account.tf
# Defaults for everything created later in this account and region. If the account is already in use, read
# "When things already exist" in foundation.md first. The second and third can break something that's running, and the
# fourth fails if there's one already.

resource "aws_ebs_encryption_by_default" "this" {}

resource "aws_s3_account_public_access_block" "this" { # every region, and the buckets you already have
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_ec2_instance_metadata_defaults" "this" { # the next server an old scaling group starts, too
  http_tokens = "required"
}

resource "aws_accessanalyzer_analyzer" "outside_access" { # looks at this region only, and AWS allows one of its type
  analyzer_name = "${var.name}-outside-access"
}
```

`infra/main/versions.tf`:

```hcl infra/main/versions.tf
terraform {
  required_version = ">= 1.11"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
  backend "s3" {
    bucket       = "shop-prod-tfstate-111122223333" # the state_bucket output
    key          = "main/terraform.tfstate"
    region       = "eu-west-2"
    encrypt      = true
    kms_key_id   = "arn:aws:kms:eu-west-2:111122223333:key/EXAMPLE" # the state_key_arn output
    use_lockfile = true                                             # off unless you set it
  }
}

provider "aws" {
  region              = "eu-west-2"
  allowed_account_ids = ["111122223333"]
  default_tags { tags = { managed-by = "terraform", stack = "main" } }
}
```

## Try these

From a branch, in a throwaway job or with the policy simulator:

| Try | Expect |
|---|---|
| Use the plan role from a pull request that changes `plan-with-access.yml` | Refused |
| Use the apply role from a pull request, or from a branch that names its environment | Refused |
| Use the apply role from the release workflow | Refused |
| As the plan role, read a secret | Refused, and an alarm |
| As the plan role, read a stored file that isn't the state | Refused, without an alarm |
| Sign in as the root user, to check its second factor | An alarm |
| As the apply role, create a role with no boundary, or change its own policy | Refused, and an alarm |
| As the apply role, delete the state bucket or a database, or make a database public | Refused, and an alarm |
| Use an app role's credentials from your own computer | Refused, once `app_network` is set |

If Checkov reports `CKV_AWS_393` on a plan, read the rule before changing anything. It doesn't recognise GitHub's newer names with numbers in them. Going back to the old format to please it breaks sign-in.
