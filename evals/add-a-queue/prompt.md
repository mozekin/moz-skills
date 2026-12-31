---
max_turns: 15
timeout_seconds: 600
tags: [infrastructure]
allowed_tools: [Read, Glob, Grep, Skill]
---

Add an SQS queue for order emails. The web app puts them on the queue and the worker reads them. Show me the Terraform changes and how to get them live. Reply with the code in your message; don't create files.

This is what we have now, apart from the network and the database:

```hcl
# infra/bootstrap/main.tf
# Someone with admin access applies this folder by hand. The pipeline never does.

data "aws_iam_policy_document" "boundary" { # the most that any role in infra/main can do
  statement {
    actions   = ["ecr:GetAuthorizationToken"]
    resources = ["*"]
  }
  statement {
    actions = [
      "ecr:BatchGetImage", "ecr:GetDownloadUrlForLayer", "logs:CreateLogStream", "logs:PutLogEvents",
      "secretsmanager:GetSecretValue",
    ]
    resources = [
      "arn:aws:ecr:eu-west-2:111122223333:repository/shop-prod-*",
      "arn:aws:logs:eu-west-2:111122223333:log-group:*",
      "arn:aws:secretsmanager:eu-west-2:111122223333:secret:shop-prod-*",
    ]
  }
}

resource "aws_iam_policy" "boundary" {
  name   = "shop-prod-boundary"
  path   = "/platform/"
  policy = data.aws_iam_policy_document.boundary.json
}

data "aws_iam_policy_document" "apply" { # GitHub Actions applies infra/main as this role
  statement {
    actions   = ["ec2:*", "ecr:*", "ecs:*", "elasticloadbalancing:*", "logs:*", "rds:*"]
    resources = ["*"]
  }
  statement {
    actions   = ["iam:Get*", "iam:List*"]
    resources = ["*"]
  }
  statement {
    actions   = ["iam:AttachRolePolicy", "iam:CreateRole", "iam:DeleteRolePolicy", "iam:PutRolePolicy"]
    resources = ["arn:aws:iam::111122223333:role/app/*"]
    condition {
      test     = "StringEquals"
      variable = "iam:PermissionsBoundary"
      values   = [aws_iam_policy.boundary.arn]
    }
  }
  statement {
    actions   = ["iam:PassRole"]
    resources = ["arn:aws:iam::111122223333:role/app/*"]
    condition {
      test     = "StringEquals"
      variable = "iam:PassedToService"
      values   = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy" "apply" {
  name   = "deploy"
  role   = aws_iam_role.apply.id # defined in github.tf
  policy = data.aws_iam_policy_document.apply.json
}
```

```hcl
# infra/main/app.tf

locals {
  apps = {
    web    = { image = "shop-prod-web", port = 3000 }
    worker = { image = "shop-prod-worker", port = null }
  }
}

resource "aws_iam_role" "app" {
  for_each             = local.apps
  name                 = "shop-prod-${each.key}"
  path                 = "/app/"
  permissions_boundary = "arn:aws:iam::111122223333:policy/platform/shop-prod-boundary"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "ecs-tasks.amazonaws.com" }
      Condition = { StringEquals = { "aws:SourceAccount" = "111122223333" } }
    }]
  })
}

resource "aws_iam_role_policy" "app" {
  for_each = local.apps
  name     = "app"
  role     = aws_iam_role.app[each.key].id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      { Effect = "Allow", Action = "ecr:GetAuthorizationToken", Resource = "*" },
      {
        Effect   = "Allow"
        Action   = ["ecr:BatchGetImage", "ecr:GetDownloadUrlForLayer"]
        Resource = "arn:aws:ecr:eu-west-2:111122223333:repository/${each.value.image}"
      },
      {
        Effect   = "Allow"
        Action   = "secretsmanager:GetSecretValue"
        Resource = "arn:aws:secretsmanager:eu-west-2:111122223333:secret:shop-prod-${each.key}-*"
      },
    ]
  })
}

resource "aws_ecs_task_definition" "app" {
  for_each                 = local.apps
  family                   = "shop-prod-${each.key}"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 512
  memory                   = 1024
  task_role_arn            = aws_iam_role.app[each.key].arn
  execution_role_arn       = aws_iam_role.app[each.key].arn
  container_definitions = jsonencode([{
    name         = each.key
    image        = "111122223333.dkr.ecr.eu-west-2.amazonaws.com/${each.value.image}:first"
    portMappings = each.value.port == null ? [] : [{ containerPort = each.value.port }]
    environment  = [{ name = "NODE_ENV", value = "production" }]
  }])
}
```
