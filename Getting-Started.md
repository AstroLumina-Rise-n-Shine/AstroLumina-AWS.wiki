# Getting started with the AWS labs

Everything below is sourced from the repo README and the
[`docs/`](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/tree/main/docs)
guides. Start here, then head to [[Labs]] to pick a lab.

## Prerequisites

| Tool | Why | Install guide |
| --- | --- | --- |
| **Terraform >= 1.6** | applies and destroys every lab | [docs/01-terraform-install.md](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/01-terraform-install.md) (HashiCorp APT repo on Ubuntu; the guide is verified with Terraform v1.15.0) |
| **AWS CLI v2** | the verification commands in every lab (the distro `aws` package is v1 — never use it) | [docs/02-floci-aws-cli.md](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/02-floci-aws-cli.md) (verified with aws-cli 2.37.10) |
| **Docker** | Floci runs the emulated services and the heavier lab resources — RDS, Lambda, ECS, EKS, EC2 — as real local containers | `docker info` should succeed |
| **Floci** | the local AWS emulator (`floci start`) | `curl -fsSL https://floci.io/install.sh \| sh`, then `floci start`, `floci status` |

## Pointing the CLI at Floci before every fresh shell

```bash
eval "$(floci env)"
```

which exports (dummy emulator credentials — inspect with `floci env` before
trusting):

```bash
export AWS_ACCESS_KEY_ID=111111111111 AWS_SECRET_ACCESS_KEY=test \
       AWS_DEFAULT_REGION=us-east-1 AWS_ENDPOINT_URL=http://localhost:4566
```

`floci start / stop / restart / status / logs / wait` manage the emulator
container lifecycle; `floci stop` leaves everything in place except
emulator state (see `floci snapshot` to persist it). No `aws configure`
is needed for emulator work.

## How Terraform talks to Floci

The AWS provider assumes real AWS by default, so every lab's provider block
redirects or disables exactly the calls that would fail on a laptop ([source:
docs/03](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/03-terraform-floci.md)):

```hcl
provider "aws" {
  region     = "us-east-1"
  access_key = "test"
  secret_key = "test"

  s3_use_path_style           = true
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  endpoints {
    s3  = "http://localhost:4566"
    sts = "http://localhost:4566"
    iam = "http://localhost:4566"
    # One line per AWS service the configuration touches
    # (ec2, eks, elb, ...), all with the same URL.
  }
}
```

Why each line exists:

- `endpoints` — redirects API calls from `*.amazonaws.com` to the emulator.
  Anything missing an entry goes to **real AWS** (and fails without network
  credentials).
- `access_key / secret_key = "test"` — Floci accepts any non-empty values;
  they only satisfy the provider's credentials-exist check.
- `skip_credentials_validation` — no real STS `GetCallerIdentity` call.
- `skip_metadata_api_check` — no EC2 metadata lookup (there is none on a laptop).
- `skip_requesting_account_id` — no real STS account-ID lookup.
- `s3_use_path_style` — the emulator serves `http://host:4566/bucket/key`,
  not virtual-hosted URLs.

## First lab, end to end (the verified loop)

```bash
floci start
eval "$(floci env)"

cd labs/01-s3
terraform init
terraform apply -auto-approve
# bucket_id = "astrolumina-learning-s3-data"

aws s3api list-buckets --query 'Buckets[].Name'
# ["astrolumina-learning-s3-data"]

terraform destroy -auto-approve
floci stop
```

## Watching results in a console

Floci ships a minimal built-in console at `http://localhost:4566/_floci/ui`.
For an AWS-console-style UI, run **Floci Dash** (a community image, not an
official Floci release) next to it — full run command in
[docs/05-floci-consoles.md](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/05-floci-consoles.md).
It listens on **http://localhost:8080**; sign in with the emulator
credentials (`test` / `test`). Every lab page links the relevant dashboard
view.

## Validating without a Library release

CI validates labs against the pinned Library tag (`1.0.4`). To test a lab
**now** against your local Library checkout:

```bash
./scripts/check-local.sh
LIB_PATH=~/Workdir/AstroLumina/AstroLumina-Terraform-Library ./scripts/check-local.sh
```

The script copies each lab into `.local-check/`, rewrites module sources to
the local Library path, then runs `terraform init -backend=false` and
`terraform validate` per lab, printing PASS/FAIL. The working tree is
untouched.

## Conventions to know before opening a PR

- Fixed resource names (`astrolumina-learning-<thing>`), `environment =
  "learning"` and a `lab` tag on every module call.
- All changes via PR; docs and code comments in English.
- Every lab ends with `terraform destroy` — everything about the labs is
  disposable.
- A Library module change follows the release flow: **Library merge → auto
  tag → lab `ref` bump in this repo**; CI fails if the tag is missing.

Next: [[Labs]] (the full index) or jump straight to [[Lab-01]].
