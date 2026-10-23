# EKS node autoscaling — Cluster Autoscaler via IRSA

> Status: **in flight.** The IRSA enablement and the lab-side values/README
> example are being added through pending PRs (Library `aws_eks` module
> changes, then `labs/09-eks`/autoscaler subdirectory). Until those PRs
> merge, treat every *repo-specific* block on this page as the planned
> design. The general mechanics below are standard EKS + Cluster Autoscaler
> behavior. Baseline lab: [[Lab-09]] · Mental model:
> [docs/04-eks-clusters.md](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/04-eks-clusters.md)

## Where autoscaling happens: two layers

EKS pods and EKS nodes are scaled by **separate controllers** that must work
together:

1. **HPA (Horizontal Pod Autoscaler)** — lives *inside* Kubernetes. Reads
   resource metrics (CPU/memory via Metrics Server) and scales Deployment
   replicas up/down. It can only add pods that **fit on existing nodes**.
2. **Cluster Autoscaler (CA)** — lives *partly outside*: runs as a
   Deployment in the cluster, but talks to the AWS APIs that own the worker
   nodes (the Auto Scaling groups behind the managed node group). When the
   scheduler parks pods as **Pending (unschedulable)**, CA adds nodes; when
   nodes run underutilized for long enough, CA drains and removes them.

Rule of thumb: **HPA changes request count, CA changes capacity.** HPA alone
cannot create a new node; CA alone will not scale your Deployment. They
compose: HPA tries to place more pods → pods go Pending → CA notices and
grows the node group.

## Node group sizing: desired / min / max

The managed node group created by the Library `aws_eks` module declares
`instance_types` plus `desired_size`, `min_size`, `max_size` (see
[[Lab-09]]: t3.small, 1 desired / 1 min / 1 max on Floci).

- **desired** — what EKS maintains right now. Terraform sets it at apply
  time.
- **min / max** — the guardrails the Cluster Autoscaler is allowed to move
  desired within. With CA active, desired is no longer "owned" by
  Terraform.
- With autoscaling enabled, the design pins **`desired_size = min_size`** at
  apply time so Terraform and the Cluster Autoscaler never fight over the
  desired count (Terraform would otherwise keep resetting desired back to
  its own pinned value, while CA tries to move it).

## How the Cluster Autoscaler finds the ASGs: auto-discovery tags

Auto-discovery means CA discovers/edits Auto Scaling groups instead of
listing them statically. Groups are found by tags (the standard keys):

- `k8s.io/cluster-autoscaler/enabled` = `true` (or any value)
- `k8s.io/cluster-autoscaler/<cluster-name>` = `true`

The Library `aws_eks` module change stamps these ASG tags for
auto-discovery so the controller only ever touches the groups that belong
to *this* cluster.

## Access through IRSA, not node credentials

The planned design wires IAM Roles for Service Accounts (IRSA):

1. The module provisions an **OIDC provider** for the cluster.
2. A dedicated **IAM role** carries a **least-privilege autoscaling policy**
   whose `Resource` scope is limited by cluster tag — the role may only
   describe/modify ASGs tagged for that cluster, nothing else in the
   account.
3. The role is trustable by the Cluster Autoscaler's Kubernetes ServiceAccount
   (IRSA), so the pod never touches node-instance credentials.
4. The module exports `cluster_autoscaler_role_arn` for the Helm install to
   annotate the ServiceAccount with.

## The install itself is external Helm

Terraform provisions the *enabler* (OIDC provider, IRSA role, ASG tags);
the **Cluster Autoscaler Deployment is installed with Helm**, outside the
Terraform apply, from the official chart, pointed at the cluster with the
role ARN annotated on its ServiceAccount and its `autoDiscovery` set to find
the tagged ASGs. A planned autoscaler subdirectory under `labs/09-eks/`
will carry the values/README example. **Do not deploy** — per repo rules,
nothing in this learning repo is applied by CI, and the example is study
material.

## Node-scale flow

```mermaid
flowchart TD
    A["Workload spikes (HPA-scaled or bursty)"] --> B["HPA raises Deployment replicas"]
    B --> C{"Do the pods fit<br/>on existing nodes?"}
    C -- "yes" --> D["Pods scheduled on existing nodes<br/>(nothing else needed)"]
    C -- "no" --> E["Scheduler marks pods Pending (unschedulable)"]
    E --> F["Cluster Autoscaler Deployment<br/>sees pending pods"]
    F --> G["Auto-discovery: finds ASGs by tags<br/>k8s.io/cluster-autoscaler/enabled<br/>k8s.io/cluster-autoscaler/&lt;cluster-name&gt;"]
    G --> H["CA increases the ASG desired count<br/>within min/max; IRSA role scopes<br/>the API call to this cluster's ASGs"]
    H --> I["EC2 launches, node registers into EKS"]
    I --> J["Pending pods schedule onto the new node"]
    J --> K["After scale-down window: node<br/>underutilized → CA drains and<br/>removes it, decreasing desired<br/>(never below min)"]
    K --> L["Steady state; desired now drifting<br/>from Terraform's pinned value — which is why<br/>desired_size is pinned = min_size at apply time"]
```

## Why Karpenter is not used

- The whole learning track teaches the **managed node group** model: you
  declare `instance_types` + desired/min/max and EKS owns the AMI,
  bootstrap and rolling updates ([docs/04](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/04-eks-clusters.md)).
  The Cluster Autoscaler retrofits **onto that existing model** with two
  additive pieces (IRSA role + Helm chart) rather than replacing it.
- Karpenter is a different provisioning architecture: it bypasses managed
  node groups (no ASGs to annotate, no min/max desired to reason about),
  brings its own controller/CRDs, and would replace the node group module
  story this repo is built to teach — a much bigger change with no benefit
  for the learning goal.
- The real AstroLumina platform runs on **RKE2 VMs in KVM**, not EKS
  ([docs/04](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/blob/main/docs/04-eks-clusters.md));
  EKS here is the learning track, so the smallest correct autoscaling
  pattern (CA via IRSA) is preferred over introducing a second node
  lifecycle system.

## Checklist when the PRs land

- [ ] Library `aws_eks`: `enable_cluster_autoscaler` (default `false`), OIDC provider, IRSA role, cluster-tag-scoped policy, `cluster_autoscaler_role_arn` output, ASG auto-discovery tags
- [ ] Lab 09/autoscaler: Helm values + README example, **no deploy**
- [ ] Module `ref` bump in the labs only after the Library tag exists (CI fails otherwise)
- [ ] Redis and EKS-PR sequencing noted in [[Redis]]
