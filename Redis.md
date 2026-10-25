# Lab 16 — ElastiCache (single-node Redis) with `aws_elasticache_redis`

Index: [[Labs]] · Library module:
[`AstroLumina-Terraform-Library/modules/aws_elasticache_redis`](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library) (released at tag **1.0.5**).

Status: **SHIPPED.** The Library module (`aws_elasticache_redis`) and the lab
(`labs/16-elasticache-redis`) both exist in the repositories and consume
Library **1.0.5**. The `PENDING` banner that used to live here was stale —
the Library PR it waited on (tag **1.0.5**, `feat: add ElastiCache Redis
module and EKS autoscaler IRSA`) has merged — and is removed below.

## What the module creates

Single-node managed Redis, created through the ElastiCache **replication
group** API (not the bare cache-cluster API), so the same resource can grow
into a real replica set later without changing its type:

- `aws_elasticache_subnet_group` — cache subnet group over the caller's
  subnets.
- optional `aws_security_group` — starts with **no ingress rules**; port 6379
  is opened only via `allowed_cidr_blocks` / `allowed_security_group_ids`.
  Empty `egress` on purpose (a cache never dials out).
- optional `aws_elasticache_parameter_group` — pins `redis7` to `engine_version`
  (redis `7.1` by default).
- `aws_elasticache_replication_group` — `engine=redis`, 1 node, no automatic
  failover / no Multi-AZ (they need ≥ 2 nodes), encryption free-of-choice:

| Feature | Default | Notes |
|---|---|---|
| node type | `cache.t3.micro` | |
| engine version | `7.1` | `redis7` family |
| port | `6379` | |
| at-rest encryption | on | AWS-managed KMS by default, or `kms_key_id` |
| transit (TLS) encryption | on | |
| AUTH token | none | sensitive; only allowed when TLS is on, 16–128 chars |
| daily snapshots | 1 day | `0` disables them |

Caller-supplied tags are merged in, `Environment` always comes from
`var.environment` (no default — every caller must name its env consciously).

## Lab wiring (`labs/16-elasticache-redis`)

Two modules over the Library's `git::` sources pinned to `ref=1.0.5`:

1. `aws_network` → two **private** subnets in different AZs (`us-east-1a`,
   `us-east-1b`); no public subnets (caches must never be internet-facing).
   VPC CIDR `10.47.0.0/16`.
2. `aws_elasticache_redis` → node `cache.t3.micro`, port `6379`, security
   group created, ingress limited to the lab VPC (`10.47.0.0/16`), at-rest
   + in-transit encryption left at the defaults (both on).

Outputs: primary/reader endpoints, port, replication group id/arn, security
group id.

## Deliberate scope: no Kubernetes integration

Redis lands as a **Terraform Library module plus this AWS lab only**. There
is no Kubernetes or Helm wiring — applications do not learn to consume this
cache from the cluster in this track; the platform's real workloads run on
RKE2 VMs (see the
[Terraform wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform/wiki).

## Release sequencing (now completed)

Labs consume Library modules over `git::` sources pinned to a release tag, and
CI rejects a missing tag. The sequence that made this lab mergeable is done:

```mermaid
graph LR
    A["Library 1.0.5 merged<br/>(aws_elasticache_redis + EKS IRSA)"] --> B["Lab 16 bumps module refs<br/>to ref=1.0.5"]
    B --> C["labs CI validates the lab"]
    C --> D["Lab 16 live — PENDING banner removed"]
```

## Floci notes

- The provider is configured with dummy account `111111111111` and endpoints
  that override only `elasticache` and `ec2` (`http://localhost:4566`);
  apply runs against the emulator.
- `cache.t3.micro` / the `redis7` family are usually accepted by Floci as
  stored attributes, but verify ElastiCache-specific behavior against your
  Floci version. If the replication-group plan is accepted but the Floci
  data path errors, downgrade to plan/apply guidance and document it (the
  same convention already used for [[Lab-13]]'s VPN).

## Still unknown / source gaps (marked, not guessed)

- Whether the Floci emulation covers all of the replication-group attributes
  (retry/recheck after running the lab — no invented numbers on this page).
- Module outputs are at most `primary_endpoint_address`, `reader_endpoint_address`,
  `configuration_endpoint_address` (null here), `port`, `security_group_id`,
  `id`, `arn`; nothing else should be relied on without re-checking the module.

See also [[EKS-Autoscaling]] (same Library PR family) and the
[[Labs]] dependency graph (Library tag `1.0.5`).
