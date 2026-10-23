# Labs index

Sixteen hands-on labs (one pending) built on the Floci local AWS emulator.
Each is a self-contained Terraform configuration in `labs/<nn>-<topic>/`
that composes modules from
[AstroLumina-Terraform-Library](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library)
pinned to release tag `1.0.4`. Setup: [[Getting-Started]].

## The labs

| # | Lab | Topic | What it teaches | Wiki page |
| --- | --- | --- | --- | --- |
| 01 | `labs/01-s3` | Object storage | Bucket module, versioning + SSE, direct object resource, reading it back with the CLI | [[Lab-01]] |
| 02 | `labs/02-dynamodb` | NoSQL table | Table module with hash/range keys, PAY_PER_REQUEST billing, seeding items via `jsonencode` | [[Lab-02]] |
| 03 | `labs/03-iam` | Identity | Roles vs users, managed and inline policies, access keys (and why the output is sensitive) | [[Lab-03]] |
| 04 | `labs/04-vpc-network` | Networking | VPC + subnets + IGW from a single module, hand-written security groups | [[Lab-04]] |
| 05 | `labs/05-ec2` | Compute | Instance module, AMIs, user data, public IPs — runs as a real Floci container | [[Lab-05]] |
| 06 | `labs/06-lambda` | Serverless | `archive_file` data source, function module, invoking through the CLI | [[Lab-06]] |
| 07 | `labs/07-rds` | Databases | RDS in private subnets, DB security group, why deletion protection gets a lab override | [[Lab-07]] |
| 08 | `labs/08-ecs-fargate` | Containers | Fargate service module, task CPU/memory sizing, a real nginx container locally | [[Lab-08]] |
| 09 | `labs/09-eks` | Kubernetes | The heaviest lab: EKS cluster + managed node group + KMS encryption, real k3s control plane | [[Lab-09]] |
| 10 | `labs/10-route53-dns` | DNS | Hosted zones and typed record sets from a map of objects | [[Lab-10]] |
| 11 | `labs/11-alb-ingress` | Load balancing | ALB + listener + target group, internet-facing vs the module's internal default | [[Lab-11]] |
| 12 | `labs/12-security` | Security baseline | KMS key, GuardDuty, Security Hub, CloudTrail with CMK encryption — one module | [[Lab-12]] |
| 13 | `labs/13-vpn` | Site-to-site VPN | **Plan-only on Floci** (the VPN APIs return `UnsupportedOperation`) — study the plan, apply on real AWS | [[Lab-13]] |
| 14 | `labs/14-budgets-cost` | Cost | Budget module with thresholds, SNS notifications, `aws budgets describe-budgets` | [[Lab-14]] |
| 15 | `labs/15-cross-account` | Cross-account access | Two-account model, trust policy + external id, assuming a role in account A from account B | [[Lab-15]] |
| 16 | `labs/16-elasticache-redis` | Managed cache | ElastiCache Redis via the new Library module | [[Redis]] — **pending**, see that page |

## Lab → Library module dependency graph

Every lab calls Library modules over `git::` sources pinned to the
Library release tag `1.0.4`; a Library change must be merged, released and
its `ref` bumped here before CI sees it. Several labs also build on each
other's patterns (dashed arrows, all documented in the lab READMEs' "Try
next" cross-references).

```mermaid
graph LR
    subgraph LIB["AstroLumina-Terraform-Library (tag 1.0.4)"]
        S3[aws_s3_bucket]
        DDB[aws_dynamodb_table]
        IAMR[aws_iam_role]
        IAMU[aws_iam_user]
        NET[aws_network]
        EC2[aws_ec2_instance]
        LMB[aws_lambda_function]
        RDS[aws_rds]
        ECS[aws_ecs_fargate]
        EKS[aws_eks]
        R53[aws_route53_zone]
        ALB[aws_alb]
        SEC[aws_security_baseline]
        VPN[aws_vpn]
        BUD[aws_budget]
        XACC[aws_cross_account_role]
        REDIS["aws_elasticache_redis (pending)"]
    end

    L01["Lab 01 S3"] --> S3
    L02["Lab 02 DynamoDB"] --> DDB
    L03["Lab 03 IAM"] --> IAMR
    L03 --> IAMU
    L04["Lab 04 VPC"] --> NET
    L05["Lab 05 EC2"] --> NET
    L05 --> EC2
    L06["Lab 06 Lambda"] --> LMB
    L07["Lab 07 RDS"] --> NET
    L07 --> RDS
    L08["Lab 08 ECS"] --> NET
    L08 --> ECS
    L09["Lab 09 EKS"] --> NET
    L09 --> EKS
    L10["Lab 10 Route 53"] --> R53
    L11["Lab 11 ALB"] --> NET
    L11 --> ALB
    L12["Lab 12 Security"] --> SEC
    L13["Lab 13 VPN (plan-only)"] --> NET
    L13 --> VPN
    L14["Lab 14 Budgets"] --> BUD
    L15["Lab 15 Cross-account"] --> S3
    L15 --> XACC
    L16["Lab 16 Redis (pending)"] -.-> NET
    L16 -.-> REDIS

    L09 -. "KMS key from the security-baseline module" .-> SEC
    L06 -. "pairable with Lab 03's role" .-> L03
    L11 -. "target_type=instance (Lab 05) / ip (Lab 08)" .-> L05
    L11 -. "pairable" .-> L08
    L10 -. "A records can point at Lab 11's ALB" .-> L11
    L01 -. "SSE can use Lab 12's KMS key (aws:kms)" .-> L12
```

Notes on the dashed edges (sourced from the lab READMEs' "Try next"
cross-references):

- **Lab 09 ← security baseline module:** the EKS lab only needs the KMS key
  (Secrets envelope encryption) and deliberately disables GuardDuty,
  Security Hub and CloudTrail — those are covered by [[Lab-12]]. [[Lab-12]]'s
  "Try next" confirms the pattern: "attach the KMS key from this lab to
  encryption elsewhere — this exact pattern is used inside lab 09's EKS
  setup".
- **Lab 06 ← Lab 03:** a Lambda function needs an execution role; Lab 03's
  role (trusting `lambda.amazonaws.com`) is the pairing suggested by both
  labs.
- **Lab 01 ← Lab 12:** the S3 lab's SSE can be pointed at `aws:kms` using
  the security baseline's KMS key.
- **Lab 07 ↔ Lab 08:** connect from inside the network by running a psql
  container in the same VPC (Fargate, private subnets).
- **Lab 11 ↔ 05/08:** the ALB's target group is left empty on purpose;
  register Lab 05's EC2 instances (`target_type = "instance"`) or Lab 08's
  Fargate tasks (`target_type = "ip"`).
- **Lab 10 → Lab 11:** the Route 53 A records can point at a real ALB by
  DNS name.
- **Lab 16 (pending):** the planned Redis lab composes `aws_network` and the
  new `aws_elasticache_redis` module — see [[Redis]].

## The networking footprint

Labs that stand up networks each create their **own** VPC through
`aws_network` (no lab reuses another's VPC), so the CIDRs never collide:
`10.42` ([[Lab-04]]), `10.43` ([[Lab-05]]), `10.44` ([[Lab-07]]),
`10.45` ([[Lab-08]]), `10.46` ([[Lab-09]]), `10.47` ([[Lab-11]]),
`10.48` ([[Lab-13]], plan-only).

## Common shape

Every lab follows the same rhythm — `terraform init`, `terraform apply`,
verify with the AWS CLI (after `eval "$(floci env)"`), inspect on the Floci
dashboard at `http://localhost:8080`, then `terraform destroy`. The "Try
next" section on each page is the curriculum that turns a lab into
practice.
