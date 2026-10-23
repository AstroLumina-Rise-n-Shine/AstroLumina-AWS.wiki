# Pending lab: `labs/16-elasticache-redis` (and the `aws_elasticache_redis` module)

> ⚠️ **Status: PENDING.** The Library module
> (`AstroLumina-Terraform-Library/modules/aws_elasticache_redis`) and the lab
> (`AstroLumina-AWS/labs/16-elasticache-redis`) are being added through
> separate PRs (Library first, then the lab after the new tag exists).
> Nothing below exists in the repositories yet — this page documents the
> **planned** design and stays pending until those PRs merge. Once merged,
> remove this banner and update [[Labs]].

## The planned pieces

1. **Library module `aws_elasticache_redis`** (in
   [AstroLumina-Terraform-Library](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library),
   following the `aws_rds` module conventions):
   - Inputs: `name`, `subnet_ids`, `security_group_ids` /
     `create_security_group`, `environment` (no default — every caller must
     consciously name its env), `node_type` (default `cache.t3.micro`),
     `port` (6379), encryption flags (in transit / at rest, default true),
     optional sensitive `auth_token`, `tags`.
   - Outputs: endpoint, port, ARN, security group id.
2. **Lab 16** in this repo (like every lab: one self-contained Terraform
   configuration, for it to follow the same rhythm as [[Lab-01]]…[[Lab-15]]):
   - Calls `aws_network` for the infrastructure and the new
     `aws_elasticache_redis` for the cache.
   - Documents **Floci support/limitations** for the ElastiCache APIs —
     exact emulator behavior will be stated in the lab README (source gap
     until the PR merges).

## Deliberate scope: no Kubernetes integration

This is a constraint of the organization plan, not an oversight: Redis lands
as a **Terraform Library module plus this AWS lab only**. There is no
Kubernetes or Helm wiring — applications do not learn to consume this cache
from the cluster in this track. The platform's real workloads run on RKE2
VMs (see the
[Terraform wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform/wiki)).

## Release sequencing (why the lab waits on the Library)

Per the repo rule, labs consume Library modules over `git::` sources pinned
to a release tag (`1.0.4` today), and CI fails if the pinned tag is missing.
So the order is fixed:

```mermaid
graph LR
    A["Library PR merges<br/>(module aws_elasticache_redis)"] --> B["Library auto-tagged release"]
    B --> C["Lab 16 PR bumps module refs<br/>to the new tag"]
    C --> D["labs CI: terraform fmt + validate<br/>(validates the new lab against the tag)"]
    D --> E["Lab 16 live — this page's<br/>PENDING banner comes off"]
```

The same sequencing governs the EKS autoscaler PRs — see
[[EKS-Autoscaling]].

## What is a "source gap" here

Until the Library PR merges, the following facts are **unknown** and are
marked rather than guessed:

- exact variable defaults beyond those fixed by the plan (e.g. final
  encryption variable names),
- the module's outputs beyond the planned endpoint / port / ARN / SG id,
- whether Floci implements the ElastiCache (or the Redis-API surface) the
  lab exercises — plan-only vs apply-able will be decided by the lab README,
  as with [[Lab-13]]'s VPN precedent.

No account IDs, ARNs, node types beyond the planned `cache.t3.micro`
default, or endpoints are invented on this page.
