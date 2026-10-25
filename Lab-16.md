# Lab 16 — Managed cache (ElastiCache single-node Redis)

Index: [[Labs]] · Setup: [[Getting-Started]]

One of the last pieces of the managed-services track: a small, private,
encrypted Redis cache built on the Library `aws_elasticache_redis` module,
backed by a two-AZ VPC subnet group. As with every lab: one self-contained
Terraform configuration, applied against the local Floci emulator.

## What you'll learn

- How ElastiCache manages a single-node Redis cache through the
  **replication group** API (the current one, and forward-compatible with a
  future replica set)
- Why the cache subnet group needs at least two subnets in different AZs
- How an open-by-default security group is dangerous and why this module starts
  with **no** ingress rules, only opening port 6379 to an explicit CIDR
- At-rest encryption (default on), in-transit TLS (default on), the AUTH
  token rule (only legal with TLS), and daily 1-day snapshots
- How `Environment` is stamped on every object and why it has no default (a
  cache from the wrong env must never look like one you meant)

## Resources created

- `module.network` → a VPC (`10.47.0.0/16`) with two **private** subnets
  in `us-east-1a` / `us-east-1b`; no public subnets (caches must never be
  internet-facing)
- `module.redis` →
  - `aws_elasticache_subnet_group` over the two private subnets
  - optional security group `astrolumina-learning-cache-redis`, ingress on
    port 6379 only from `10.47.0.0/16`
  - optional parameter group pinned to `redis7` (`redis` 7.1)
  - `aws_elasticache_replication_group`, single node, node type
    `cache.t3.micro`, no failover, no Multi-AZ, both encryption modes on
    (`at_rest` + `transit`), 1 day of daily snapshots
- Outputs: primary/reader endpoint addresses, port, replication group id and
  ARN, security group id

## Run it

```bash
cd labs/16-elasticache-redis
terraform init
terraform apply
```

## Verify

```bash
export AWS_ACCESS_KEY_ID=111111111111 AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1 AWS_ENDPOINT_URL=http://localhost:4566

# The replication group + its node
aws --no-cli-pager elasticache describe-replication-groups

# subnet group and security group
aws --no-cli-pager elasticache describe-cache-subnet-groups \
  --cache-subnet-group-name astrolumina-learning-cache-subnets
aws --no-cli-pager ec2 describe-security-groups \
  --filters Name=group-name,Values=astrolumina-learning-cache-redis

# confirm the Redis port is reachable only from the VPC CIDR (no public
# ingress)
```

## Destroy

```bash
terraform destroy
```

## Try next

- Set `create_security_group = false` and pass an existing security group
  instead — observe how the module keeps the caller's groups alongside its
  own instead of replacing them
- Open a peer security group from one of the other labs and connect Redis to
  it with `allowed_security_group_ids` (no CIDR arithmetic)
- Enable AUTH (`auth_token`, 16–128 chars) over TLS and confirm AWS rejects
  it when transit encryption is off
- Grow the cache to 2 nodes, then flip `automatic_failover_enabled` and
  `multi_az_enabled` together — the same resource grows up

## Floci notes

- The provider is configured with dummy account `111111111111` and Floci
  endpoints that override only `elasticache` and `ec2`
  (`http://localhost:4566`); apply runs against the emulator
- Trust that Floci stores most cache attributes as-is; verify the
  replication-group plan with your Floci version, the same convention as
  for [[Lab-13]]'s VPN notes
- Built on Library release `1.0.5`:
  [`git::…/aws_elasticache_redis?ref=1.0.5`](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library/modules/aws_elasticache_redis)
