---
status: proposed
date: 2026-12-11
written-by: Marcel Frizler
---

# ADR-018: Observability and Cost on the Sandbox Host Cluster

## Context

[ADR-007](./007-testbed-aws-rebuild.md) moves the testbed to the sandbox EKS cluster with vCluster Platform. One of its goals is to "keep infrastructure cost visible and controlled". [ADR-011](./011-manage-vcluster-lifecycle-through-gitops.md) makes Git the only source for vClusters. Argo CD applies the changes.

Today the host cluster has no metrics, no logs and no cost data:

- Prometheus, Grafana and Loki run only inside the naira demo vCluster. They see only the workloads of that vCluster. They have no node metrics, because Pod Security and the NetworkPolicy of the template block node-exporter.
- vCluster Platform has a Cost Control feature, which installs its own Prometheus and OpenCost. It is disabled. Its pods inherit the scheduling of the platform with no override. When a pod is not schedulable for a short time, the platform deletes it and does not try again. OpenCost never became ready (since 2026-09-11).
- The AWS Budget ([ADR-009](./009-aws-account-governance-guardrails.md)) shows the total spend of the account. It does not show which vCluster, owner or platform component causes the spend.

If a vCluster is slow, a pod restarts, a node pool grows or the bill goes up, the team cannot see the cause without `kubectl` access to the host.

The team is about 10 people in two Tailscale groups: `group:infra` (cluster admins) and `group:dev`. Some of them own a developer vCluster and some do not. The team does not isolate tenants from each other.

Naira cannot export traces yet. Thus, this ADR does not decide on tracing.

### Terms

| Term | Meaning |
| --- | --- |
| Host cluster | The sandbox EKS Auto Mode cluster |
| Host namespace of a vCluster | The namespace on the host where the vCluster's control plane runs and its synced pods run |
| Synced pod | A pod that a workload creates in a vCluster. The vCluster syncer creates it on the host, where it gets scheduled |
| Owner | The vCluster Platform user that the vCluster list in Git assigns to a vCluster |
| Category | The kind of a namespace for cost: `developer`, `demo`, `e2e` or `platform` |
| Cost Control | The cost feature of vCluster Platform |

## Decision drivers

- The team can see metrics and logs of the host and of each vCluster without `kubectl` access.
- The team can see an estimated cost per vCluster, per owner, per category and in total.
- Git stays the only writer. This covers the stack, its dashboards and the labels that attribute cost (ADR-011).
- No secrets in Git. Charts come only from the ECR mirror.
- Access only over the tailnet ([ADR-010](./010-replace-cloudflare-warp-with-tailscale.md)).
- Low running cost, and few new AWS services.
- The naira demo and its Perses panels keep working.

## Alternatives considered

### Option A: Repair vCluster Platform Cost Control

PRO

- It is a built-in feature. One value turns it on.
- The platform UI shows cost next to each vCluster.

CON

- The platform controls the scheduling of its Prometheus and OpenCost. We cannot override it. The failure from 2026-09-11 can occur again.
- It adds a Prometheus that only serves cost. Metrics and logs still need a second stack.
- Cost is visible only in the platform UI, not next to metrics and logs, and cannot be grouped by our labels.

### Option B: AWS managed services (Amazon Managed Service for Prometheus, Amazon Managed Grafana, CloudWatch Logs)

PRO

- AWS runs storage and availability.
- The services scale with no work from us.

CON

- Amazon Managed Grafana needs IAM Identity Center for login. The sandbox account does not have it.
- Each service has its own cost for ingest, queries and users.
- Access goes through AWS endpoints, not the tailnet, and needs new IAM roles and network setup.
- Cost per vCluster still needs OpenCost in the cluster.

### Option C: A stack in each vCluster, like the naira demo

PRO

- The pattern exists and works in the demo.
- Each vCluster owner controls their own stack.

CON

- Pod Security and NetworkPolicy block node metrics. Nobody sees the host or the node pools.
- Each vCluster pays for its own stack.
- No view across vClusters, and no cost for the platform or for idle nodes.

### Option D: A self-hosted stack on the host, deployed by Argo CD

kube-prometheus-stack (Prometheus, Grafana, node-exporter, kube-state-metrics), Loki, Alloy and OpenCost.

PRO

- One view of the host, the node pools, the platform and all vClusters.
- Synced pods run in the host namespace of their vCluster. Thus, host metrics and logs cover the workloads of all vClusters with no agent inside a vCluster.
- OpenCost runs on the shared Prometheus and groups cost by our namespace labels.
- It uses the patterns of the other platform components: Argo CD, the ECR mirror, OpenBao and External Secrets, and Tailscale Ingress.

CON

- We operate the stack: upgrades, storage and sizing.
- It uses capacity on the `infra` pool, and that capacity costs money.
- Without AWS billing data, cost is an estimate from list prices.

## Decision

**Chosen option**: Option D, a self-hosted stack on the host, deployed by Argo CD.

Cost Control of vCluster Platform stays disabled. The demo vCluster keeps its own stack (see [Demo vCluster](#demo-vcluster)).

### Components

| Component | Role |
| --- | --- |
| kube-prometheus-stack | Prometheus Operator, Prometheus, Grafana, node-exporter and kube-state-metrics |
| Loki (single binary) | Log store |
| Alloy | Collects pod logs and sends them to Loki |
| OpenCost, with its UI | Cost allocation on the shared Prometheus |

Each component is an Argo CD Application in the sandbox root. Each chart goes through the ECR mirror, like the other charts.

### Placement

- The stack runs on the `infra` NodePool (on-demand, no voluntary disruption in working hours). The CPU limit of the pool goes from 8 to 12.
- node-exporter and Alloy run as DaemonSets. They tolerate the taints of all pools, so they run on every node.
- Monitoring does not run on spot capacity and does not get repacked.

### Storage and retention

| Data | Storage | Retention |
| --- | --- | --- |
| Metrics | Prometheus on a gp3 EBS volume, about 50 GiB | 15 days |
| Logs | Loki on a dedicated S3 bucket, accessed through EKS Pod Identity | 14 days |

Terraform creates the bucket and the Pod Identity role. No static AWS keys.

### Scope of collection

- **Metrics**: nodes (node-exporter), kubelet and cAdvisor, host kube-state-metrics, the control-plane pods of each vCluster, and the platform components that expose `/metrics` (Argo CD, vCluster Platform, External Secrets, OpenBao, Tailscale operator).
- **Logs**: pod logs of all host namespaces. This includes the synced pods of all vClusters.
- **vCluster metrics come from the host.** Resource use per vCluster comes from the host namespace of the vCluster. We do not scrape the workloads' own `/metrics` inside vClusters.
- Where the NetworkPolicy of a vCluster template blocks the scrape of the control plane, the template allows ingress from the monitoring namespace to the metrics ports only.

### Cost attribution

- The host namespace of each vCluster has labels for the vCluster name, the owner and the category. Platform namespaces have the category `platform`.
- The labels come from the vCluster list in Git. No person and no controller outside Git sets them.
- OpenCost and the dashboards group cost by these labels. The views are:
  - per vCluster
  - per owner
  - per category
  - the cluster total, with idle capacity as its own line
- Idle capacity and shared platform cost are not distributed to owners.
- OpenCost uses the AWS public on-demand price list. Dashboards label all cost as an estimate. The AWS Budget stays the source of truth for the bill.

### Access

- Grafana and the OpenCost UI are exposed through Tailscale operator Ingresses. Only the tailnet can reach them.
- Anonymous visitors on the tailnet get the Grafana `Viewer` role. Thus, `group:dev` and `group:infra` can read all dashboards, metrics, logs and costs.
- A local Grafana `admin` user is the admin access for `group:infra`. The password is in OpenBao. External Secrets syncs it.
- The OpenCost UI has no authentication. Only the tailnet can reach it.
- There is no isolation between tenants. Each team member can see the logs and metrics of each vCluster.

### Dashboards and alerting

- Dashboards are code in Git. Grafana's sidecar provisions them: the defaults of kube-prometheus-stack, an OpenCost dashboard and a "vCluster overview" with resources, restarts, control-plane health and cost per vCluster and per owner.
- Changes in the Grafana UI do not persist. Changes that we keep go into Git.
- Alerting is off. Alertmanager has no receivers. The AWS Budget sends the cost alerts.

### Demo vCluster

The demo vCluster keeps its own kube-prometheus-stack, Loki, Alloy and Grafana. The Perses panels of the naira UI read its Prometheus. The host stack sees the demo from outside, like the other vClusters.

## Consequences

### Positive

- The team can see the host, the node pools, the platform and each vCluster in one Grafana, without `kubectl` access.
- New vClusters show in metrics, logs and cost when their entry is added to the vCluster list. No other step is needed.
- Cost per vCluster, per owner and for the platform becomes visible, including the cost of idle capacity.
- The stack can be rebuilt from Git. No secrets are in Git.
- No new AWS services except one S3 bucket.

### Negative

- We operate and upgrade four more components.
- The `infra` pool can use more on-demand capacity. This increases the cost of the platform.
- Spot nodes are priced at on-demand list price, so their cost is too high. Costs outside the cluster (NAT, Bedrock, ECR, S3) are not visible here.
- Each team member can read the logs of each vCluster. Workloads must not log secrets.
- Grafana has no personal logins. The audit trail does not show who did what as admin.
- An edit to a vCluster template, for example for the metrics NetworkPolicy, restarts each vCluster that uses that template.
- The demo vCluster has two stacks: its own and the view from the host.

## Verification

During implementation, make sure that these items are true:

- The ECR mirror can copy the charts that are published only as OCI.
- Prometheus can scrape the control-plane pods of vClusters from the `pro`, `demo` and `e2e` templates.
- The owner and category labels arrive on the host namespace of each vCluster from Git. Record how (template, project setting or label rule) in the implementation.
- Loki writes to S3 through Pod Identity and deletes logs after 14 days.
- The sum of cost per owner and per category equals the total minus idle.
- Grafana loads anonymously as `Viewer` from the tailnet, and the admin login works.
- The demo vCluster's Grafana and the Perses panels of the naira UI still work.

## Out of scope

- Traces and OpenTelemetry, until Naira can export traces.
- Metrics from inside vClusters beyond the host view of synced pods.
- Alert routing and on-call.
- Exact spot prices, the AWS Cost and Usage Report, and costs outside the cluster.
- Personal Grafana logins and tenant isolation.

## Related links

- [ADR-007: Testbed AWS rebuild](./007-testbed-aws-rebuild.md)
- [ADR-009: AWS account governance and guardrails](./009-aws-account-governance-guardrails.md)
- [ADR-010: Replace Cloudflare WARP with Tailscale](./010-replace-cloudflare-warp-with-tailscale.md)
- [ADR-011: Manage vCluster lifecycle through GitOps](./011-manage-vcluster-lifecycle-through-gitops.md)
- [RFC-005: Perses as Naira's embedded dashboard foundation](../rfc/rfc-005-perses-embedded-dashboards.md)
- naira-project/product#74: Testbed observability and cost
- naira-project/architecture#39: ADR: observability and cost stack for the testbed
