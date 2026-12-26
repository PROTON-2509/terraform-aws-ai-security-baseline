# AI Security Baseline on AWS using Terraform

A Terraform-deployed AWS security baseline for AI workloads: private networking with a Bedrock VPC endpoint, multi-region audit logging, customer-managed encryption, IAM permissions-boundary guardrails, account-level secure defaults, and budget alerting — built as 8 reusable modules.

## Architecture

![Architecture](architecture.png)

## Overview

This project implements a secure AWS infrastructure baseline using Terraform. It demonstrates cloud security practices including encryption, centralised logging, secrets management, identity guardrails, network isolation, and cost monitoring.

It is a deployed personal baseline in a single AWS account, built to strengthen practical AWS cloud security and Infrastructure as Code (IaC) skills.

---

## Features

- **Private VPC** — two private subnets across availability zones, no public subnet and no internet gateway
- **Amazon Bedrock private VPC endpoint** — interface endpoint for `bedrock-runtime` with private DNS, so model calls stay off the public internet
- **Restricted security group egress** — outbound traffic limited to TCP 443 within the VPC CIDR
- **AWS CloudTrail** — multi-region trail with log file validation, KMS encryption, S3 and Lambda data events, and a 90-day lifecycle on the trail bucket
- **AWS KMS** — three customer-managed keys (storage, secrets, logs) with automatic rotation enabled
- **IAM role with permissions boundary** — the workload role is capped by a boundary policy with an explicit deny guardrail, restricting it to an allow-list of actions
- **AWS Secrets Manager** — application secret encrypted with the dedicated secrets KMS key
- **CloudWatch log group** — KMS-encrypted, 90-day retention
- **Account-level secure defaults** — S3 Public Access Block (all four settings), EBS encryption by default with a customer-managed key, EC2 serial console disabled
- **Cost governance** — AWS Budgets alerts via SNS at 25%, 50%, 80% and 100% of a $25 monthly budget

---

## Technologies

- Terraform (>= 1.6, AWS provider ~> 5.0)
- AWS IAM
- Amazon VPC
- Amazon Bedrock (VPC endpoint)
- AWS KMS
- AWS CloudTrail
- Amazon CloudWatch
- AWS Secrets Manager
- Amazon SNS
- AWS Budgets

---

## Project Structure

```
.
├── main.tf
├── variables.tf
├── terraform.tfvars.example
├── architecture.png
├── modules/
│   ├── account_defaults/
│   ├── budgets/
│   ├── cloudtrail/
│   ├── iam/
│   ├── kms/
│   ├── logs/
│   ├── secrets/
│   └── vpc/
├── evidence/
└── README.md
```

---

## Security Controls

✔ Multi-region CloudTrail with log file validation
✔ Customer-managed KMS encryption for logs, storage and secrets
✔ Secrets stored in AWS Secrets Manager, encrypted with a dedicated KMS key
✔ CloudWatch log retention (90 days)
✔ Private networking — no public subnets, no internet gateway
✔ IAM permissions-boundary guardrails on the workload role
✔ Budget monitoring with SNS threshold alerts
✔ Account-wide EBS encryption by default
✔ Account-level S3 Public Access Block

---

## Deployment

> **Before you start:** the S3 backend in `main.tf` points at my personal state bucket (`ai-security-tfstate-proton` in `us-east-1`). Change the `backend "s3"` block to your own bucket, key and region — or remove it to use local state — otherwise `terraform init` will fail.

```bash
# 1. Create your variables file and fill in region, account_id,
#    app_name and workload_actions
cp terraform.tfvars.example terraform.tfvars

# 2. Initialise (after updating the backend block above)
terraform init

# 3. Review and deploy
terraform plan -var-file=terraform.tfvars
terraform apply -var-file=terraform.tfvars
```

`terraform.tfvars` is git-ignored; only `terraform.tfvars.example` (with placeholder values) is committed.

<!-- TODO (Krishna): evidence/ contains 8 deployment screenshots with raw
     filenames. Before linking them here, open each one and check no AWS
     account ID or other sensitive detail is visible, then rename them to
     meaningful names (e.g. evidence/cloudtrail-trail.png) and add an
     "Evidence" section with captions. Do not publish this comment. -->

---

## Future Improvements

Not yet implemented — planned next steps:

- AWS Config rules
- Amazon GuardDuty
- AWS Security Hub
- AWS WAF
- Amazon Inspector
- Secrets Manager automatic rotation
- Cost Anomaly Detection
- CI/CD with GitHub Actions (terraform fmt/validate, tfsec / Checkov)
- Partial backend configuration (`backend.hcl.example`) instead of a hardcoded state bucket
- Scope the permissions-boundary resources to specific ARNs

---

## Skills Demonstrated

- Infrastructure as Code
- AWS Cloud Security
- IAM guardrails (permissions boundaries)
- KMS key management
- Logging & monitoring
- Secrets management
- Network security
- Cost governance

---

## Author

Krishna Tambare

Cybersecurity Student | AWS Cloud Security | Terraform
