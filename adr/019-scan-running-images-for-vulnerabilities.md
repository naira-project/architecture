---
status: proposed
date: 2026-12-21
written-by: Marcel Frizler
---

# ADR-019: Scan Running Images on the Sandbox Host Cluster for Vulnerabilities

## Context

[ADR-007](./007-testbed-aws-rebuild.md) moves the testbed to the sandbox EKS cluster with vCluster Platform. [ADR-011](./011-manage-vcluster-lifecycle-through-gitops.md) makes Git the only source for vClusters. Argo CD applies the changes.

Nothing checks the images that run on the host cluster:

- The platform components (Argo CD, OpenBao, External Secrets, vCluster Platform, Tailscale operator) run images from public registries: ghcr.io, Docker Hub and quay.io.
- The naira demo and the developer and E2E vClusters run naira images from GHCR and any other image a developer chooses.
- ECR holds only our mirrored Helm charts. It holds no container images, and it has no scan settings.

Nobody knows which running images have known vulnerabilities (CVEs), or which vCluster or owner runs them. We find a CVE in a platform component only if someone reads the advisory by chance.

Synced pods run on the host, in the host namespace of their vCluster. Thus, a scanner on the host sees the images of all vClusters, with no agent inside a vCluster.

The team is about 10 people in two Tailscale groups: `group:infra` (cluster admins) and `group:dev`. Some of them own a developer vCluster.

### Terms

| Term | Meaning |
| --- | --- |
| Host cluster | The sandbox EKS Auto Mode cluster |
| Synced pod | A pod that a workload creates in a vCluster. The vCluster syncer creates it on the host, where it gets scheduled |
| CVE | A known, published vulnerability in a software package |
| SBOM | Software bill of materials: the list of packages and versions inside an image |
| Vulnerability database | The list of CVEs that the scanner compares the packages of an image against. Upstream updates it every 6 hours |
| Report-only | The scanner writes reports. It does not block, change or delete a workload |

## Decision drivers

- The team can see the known CVEs of every image that runs on the host cluster, including the synced pods of all vClusters.
- New CVEs show up for images that are already running, without a redeploy.
- Developers can keep deploying. The scanner must not break a deployment.
- Git stays the only writer (ADR-011). Charts come only from the ECR mirror. No secrets in Git.
- Low running cost, and no new AWS services.
- The results can go to Grafana later, once the host observability stack ([ADR-018](https://github.com/naira-project/architecture/pull/41)) is in place.

## Alternatives considered

### Option A: AWS Inspector and ECR enhanced scanning

PRO

- AWS runs it. Nothing to operate in the cluster.
- Findings show in the AWS console and in Security Hub.

CON

- It scans only images that are stored in ECR. Almost all of our running images come from ghcr.io, Docker Hub and quay.io. It would miss most of what runs.
- To use it, we would have to mirror every image into ECR first. That is a new supply chain for every image of every developer.
- It does not know which pod, vCluster or owner runs an image.
- Each scanned image costs money.

### Option B: Kubescape

PRO

- Runs in the cluster and scans the running images.
- Strong at configuration and compliance checks (NSA, CIS).

CON

- It is built around configuration and compliance checks. We do not want them now (see [Scope](#scope)).
- It brings more components (storage, node agent) than we need for image CVEs.

### Option C: Trivy Operator

PRO

- Runs in the cluster. It watches the workloads and scans each running image, from any registry.
- For private images it can use a pull secret that we give it.
- It writes the results as Kubernetes resources (`VulnerabilityReport`, `SbomReport`) next to the workload. They are deleted with the workload.
- Each scanner (CVE, SBOM, configuration, RBAC, secrets) can be turned on or off.
- It exposes Prometheus metrics for a later Grafana dashboard.
- It is a Helm chart. It fits the ECR mirror and Argo CD, like the other platform components.

CON

- We operate and upgrade one more component.
- It downloads the vulnerability database from the internet.
- Scans run as short-lived jobs. They use some capacity.

### Option D: Block images with critical CVEs at admission

An admission policy (for example Kyverno or Gatekeeper) rejects pods whose image has critical CVEs.

PRO

- Vulnerable images do not start.

CON

- Many upstream images have critical CVEs with no fix yet. Developers and CI would hit rejections often.
- It needs an exception process before it can be on.
- We do not know our baseline yet. We cannot choose a sensible threshold.

## Decision

**Chosen option**: Option C, Trivy Operator on the host cluster, deployed by Argo CD. Report-only.

We do not block at admission (Option D). We decide on blocking later, when we know the baseline.

### Scope

- **All pods on the host cluster.** This covers the platform components, `kube-system`, the naira demo and the synced pods of all developer and E2E vClusters. No namespace is excluded.
- **On**: CVE scan and SBOM of each running image.
- **Off**: configuration audit, RBAC assessment, infrastructure assessment, scan for exposed secrets, compliance reports. They produce a lot of findings, and Pod Security and our policies already cover part of them.

### How scans run

- The operator runs in client-server mode. One Trivy server in the cluster downloads the vulnerability database and keeps it on a volume. The scan jobs ask the server. Thus, the database is downloaded a few times a day, not once per scan.
- The server also caches image layers. A second scan of the same image is fast. This matters for E2E vClusters, which start the same images many times.
- Each report lives for 24 hours. Then the operator scans the image again against the current database. Thus, new CVEs show up for images that are already running.
- At most 3 scan jobs run at the same time. A burst of new E2E pods does not fill the nodes.
- The vulnerability database comes directly from upstream, through the NAT gateway. We do not mirror it into ECR. We mark this in the configuration as a known shortcut.

### Placement

- The operator and the Trivy server run on the `infra` NodePool, like the other platform controllers. They are small.
- The scan jobs run on the `ephemeral` NodePool (spot, scales to zero). They are short and come in bursts.

### Access

- The operator can read Secrets only in its own namespace. It does not use the pull secrets of the scanned pods. To do that, it would need read and write access to every Secret on the host, including the Argo CD credentials, the secrets from OpenBao and the secrets of every vCluster.
- Today every running image is public. When a private image runs, we sync one pull secret for it from OpenBao into the scanner's namespace and name it in the configuration.
- The Trivy server has no password. A network policy lets only the scan jobs reach it. Thus, a pod in a vCluster cannot send fake data to its cache and hide CVEs.

### Installation

- The chart goes through the ECR mirror: one ECR Helm repository in the governance root, and the version is pinned in the chart list.
- An Argo CD Application in the sandbox root installs it.
- The metrics endpoint is on. Nothing scrapes it yet: the `ServiceMonitor` resource type comes with the stack from ADR-018, and Argo CD cannot sync it before that stack exists.

### Who looks at findings

| Images | Owner | Where the fix goes |
| --- | --- | --- |
| Platform components | `group:infra` | Chart or image bump in `test-infrastructure` |
| Naira images (demo and developer vClusters) | Naira team | The `naira` repository |
| Other images in a developer vCluster | The owner of that vCluster | Their own choice. For information only |

There is no deadline (SLA) for fixes. Report-only means nobody must act by a certain date.

### Reading the results

- At first, `group:infra` reads the reports with `kubectl` on the host.
- When ADR-018 is accepted and its stack runs, a follow-up adds scraping and a Grafana dashboard. It shows the CVE count by severity per vCluster, per owner and per category. It uses the same mapping from namespace to vCluster and owner as the cost dashboards of ADR-018.

## Consequences

### Positive

- The team knows the known CVEs of every image that runs on the host, including all vClusters.
- New CVEs show up within a day, also for images that nobody redeployed.
- An SBOM per image answers "do we run package X in version Y anywhere?" when a new advisory comes out.
- Deployments do not change. Nothing is blocked.
- No new AWS services and no secrets in Git. The scanner can be rebuilt from Git.

### Negative

- We operate and upgrade one more component.
- Scan jobs and the Trivy server use capacity on the `ephemeral` and `infra` pools. This costs a little money.
- Each workload gets its own report. Many short-lived E2E pods create many reports. They are deleted with their workload.
- The scanner depends on the upstream vulnerability database. If upstream is down or limits our downloads, the reports get old.
- A private image gets no report until we add a pull secret for it. We list this as a known gap in the operations docs.
- Until the Grafana follow-up, only people with `kubectl` access to the host can read the results.
- Report-only means vulnerable images still run. Findings are a list, not a guard.

## Verification

During implementation, make sure that these items are true:

- CI renders the pinned chart with our values and validates it with `kubeconform`. CI checks that client-server mode is on, the extra scanners are off, at most 3 scans run at a time, reports live 24 hours, the operator has no access to Secrets outside its namespace, no `ServiceMonitor` and no admission webhook are rendered, and the pods land on the right pools.
- After the sync, every running image on the host has a `VulnerabilityReport` and an `SbomReport`, or a failed scan that is listed as a known gap.
- The synced pods of a developer and of an E2E vCluster get reports.
- A naira image from GHCR gets a report.
- Only pods in the scanner's namespace can reach the Trivy server.
- The Trivy server downloads the database only a few times a day.
- The `infra` pool has room for the operator and the server.

## Out of scope

- Blocking or changing workloads at admission.
- Runtime detection: watching what containers do while they run (for example Falco or GuardDuty Runtime Monitoring).
- Configuration audits, RBAC assessments, scans for exposed secrets and compliance reports.
- Scanning images in CI before they run.
- Grafana dashboards, scraping and alerts. They come in a follow-up after ADR-018.
- A fix deadline (SLA) and tickets for findings.
- A mirror of the vulnerability database in ECR.

## Related links

- [ADR-007: Testbed AWS rebuild](./007-testbed-aws-rebuild.md)
- [ADR-009: AWS account governance and guardrails](./009-aws-account-governance-guardrails.md)
- [ADR-011: Manage vCluster lifecycle through GitOps](./011-manage-vcluster-lifecycle-through-gitops.md)
- [ADR-018: Observability and cost on the sandbox host cluster](https://github.com/naira-project/architecture/pull/41)
- naira-project/test-infrastructure#87: Host observability stack (Prometheus, Grafana)
- [Trivy Operator documentation](https://aquasecurity.github.io/trivy-operator/)
