# AstroLumina-AWS — Learning Labs Wiki

Hands-on Terraform labs that teach AWS by deploying real (emulated)
infrastructure against **[Floci](https://floci.io)**, a local AWS emulator.
Every lab is a small, self-contained Terraform configuration that composes
reusable modules from
[AstroLumina-Terraform-Library](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library)
(pinned to release tag `1.0.4`), applies them through the Terraform AWS
provider pointed at Floci, and verifies the result with the same AWS CLI
commands you would run against a real account. Running costs: zero. Risk to
real AWS: zero.

## How it fits together

- **AstroLumina-Terraform-Library** — the building blocks: one reusable Terraform
  module per AWS concept. The labs call these over `git::` sources pinned to the
  Library release tag `1.0.4`. Library changes are merged and released there
  first; this repo consumes the tagged release.
- **AstroLumina-Terraform** — the actual AstroLumina infrastructure repo (the
  production target: RKE2 VMs on KVM). It reuses the same Library modules in
  earnest. These labs exist so that, before a module reaches production, it
  has been applied, inspected and destroyed dozens of times locally.
- **This repo (AstroLumina-AWS)** — the learning track: labs + guides, no real
  credentials ever required.

## Pages

| Page | What it covers |
| --- | --- |
| [[Getting-Started]] | Prerequisites (Terraform, Floci, AWS CLI, Docker), provider wiring, first apply, CLI environment |
| [[Labs]] | The full lab index and the lab/module dependency graph |
| [[Lab-01]] … [[Lab-15]] | One page per lab, derived from each `labs/*/README.md` |
| [[EKS-Autoscaling]] | Cluster Autoscaler on EKS via IRSA, HPA vs CA, node group sizing (in-flight PR — see page) |
| [[Redis]] | The planned `labs/16-elasticache-redis` lab and `aws_elasticache_redis` module (**pending** until the Library/lab PRs merge) |

Related repositories:

- [AstroLumina-Terraform wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform/wiki) — the real infrastructure (RKE2 on KVM, thin environment roots).
- [AstroLumina-Terraform-Library](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library) — the modules every lab consumes.
- [AstroLumina-Terraform-Library wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library/wiki) — module reference.
- [.github wiki / Org governance](https://github.com/AstroLumina-Rise-n-Shine/.github/wiki/Org-Governance) — repository settings and ruleset standards.

## Quickstart (lab 01 — S3)

```bash
floci start

cd labs/01-s3
terraform init
terraform apply
```

Verify with the shared CLI environment (full story in
[[Getting-Started]]):

```bash
export AWS_ACCESS_KEY_ID=111111111111 \
       AWS_SECRET_ACCESS_KEY=test \
       AWS_DEFAULT_REGION=us-east-1 \
       AWS_ENDPOINT_URL=http://localhost:4566

aws s3 ls
aws s3 cp s3://astrolumina-learning-s3-data/hello.txt -
aws sts get-caller-identity   # Account: 111111111111
```

## The two-account model

Labs deploy against a fixed, two-account back story (Floci identifies an
account by the access key: a 12-digit key *is* the account ID). These are
documented emulator dummies from the repo README — never reuse them
anywhere else, on Floci or beyond.

- **Account A** — `111111111111`, access key `111111111111` — where most
  labs deploy.
- **Account B** — `222222222222`, access key `222222222222` — exists only
  for [[Lab-15]] (cross-account IAM role assumption).

## Guides in the repo (`docs/`)

- [01 — Terraform install](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/01-terraform-install.md) (Ubuntu 24.04, HashiCorp APT repo)
- [02 — Floci + AWS CLI](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/02-floci-aws-cli.md) (verified with Floci 0.2.3, aws-cli 2.37.10)
- [03 — Terraform ↔ Floci wiring](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/03-terraform-floci.md) (the provider block, line by line)
- [04 — EKS clusters](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/04-eks-clusters.md) (mental model; also summarized with the autoscaling story in [[EKS-Autoscaling]])
- [05 — Floci web consoles](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/05-floci-consoles.md) (Floci Dash at `http://localhost:8080`)

## CI and local validation

CI (`.github/workflows/validate.yml`) runs two checks only:
`terraform fmt -check -recursive` and `terraform validate` per lab.
**No `apply` ever runs in CI** — nothing is deployed from a pipeline, and the
validate job resolves module sources from the pinned Library release tag
(`1.0.4`), so a Library change must be released and the `ref` bumped here
before CI sees it.

To test a lab immediately against a local Library checkout:

```bash
./scripts/check-local.sh
# Optionally point at a different Library checkout:
LIB_PATH=~/Workdir/AstroLumina/AstroLumina-Terraform-Library ./scripts/check-local.sh
```

## Rules of the repo

- **All changes via PR.** Direct pushes to `main` are not the workflow.
- **Docs in English.** Code comments too.
- Fixed resource names (`astrolumina-learning-<thing>`, no random suffixes),
  `environment = "learning"` and a `lab` tag on every module call — see any
  lab for the pattern.
- Everything is disposable: every lab ends with `terraform destroy` and Floci
  keeps no trace that matters.
