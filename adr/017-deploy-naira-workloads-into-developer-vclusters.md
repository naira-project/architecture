---
status: proposed
date: 2026-12-10
written-by: Jagdeep Manjunatha
---

# ADR-017: Deploy Naira Workloads into Developer vClusters

## Context

[RFC-009](../rfc/rfc-009-deployment-consolidation.md) deploys the Naira stack (`naira` and `test-dependencies`) through Argo CD. [ADR-011](./011-manage-vcluster-lifecycle-through-gitops.md) makes `gitops/vclusters/developers.yaml` the only writer of vCluster lifecycle, and the vCluster Platform registers every vCluster in Argo CD as a destination cluster (`integrations.argoCD`, connector `argocd-main`).

Two ways of deploying the stack exist in `test-infrastructure` today:

- **On the host EKS cluster.** `naira` and `test-dependencies` run in `idp-system` and `naira-deps` as hand-applied Applications. A GitOps version of this was proposed in test-infrastructure#65. It shares the cluster with the platform components (Argo CD, OpenBao, ESO, vCluster Platform), has one copy for everyone, and cannot be changed or broken by a developer without affecting everyone.
- **In a vCluster, for the demo.** An ApplicationSet (`naira-demo`) selects `developers.yaml` entries with `demo: naira` and renders five child Applications per entry. They target the vCluster through the Platform proxy URL. Secrets are written by the host's External Secrets Operator (ESO) into the vCluster's host namespace and synced into the tenant by name. This works and is in use, but it is specific to the demo: the stack, its values, its secrets and its URL handling are all demo-only.

Developers need the same stack in their own vCluster, with their own overrides, without access to the host cluster or to OpenBao.

## Decision drivers

- No Naira workload on the host cluster; it runs platform components only.
- One mechanism for the demo and for developer vClusters, differing in a profile, not in code.
- Git is the only writer ([ADR-011](./011-manage-vcluster-lifecycle-through-gitops.md)). A developer opts in with a pull request.
- A tenant must not be able to read host or other tenants' secrets.
- As little self-built automation as possible; use what the Platform and Argo CD provide.
- The same chart artifacts as other environments ([ADR-015](https://github.com/naira-project/architecture/pull/37)).

## Alternatives considered

### Option A: Keep deploying on the host cluster (test-infrastructure#65)

PRO

- One copy, simple destinations.

CON

- Not per developer; no isolation or experimentation.
- Naira workloads and platform components compete for the same cluster and namespaces.
- Does not use the vCluster integration at all.

### Option B: Platform-managed Applications (`deploy.argoCD.applications` in vcluster.yaml)

PRO

- Declared next to the vCluster, no ApplicationSet.

CON

- Cannot create ApplicationSets or AppProjects, so every Application lands in one project.
- The generated Applications have no resources finalizer, and with a self-hosted Argo CD and a `vcluster` target, deleting the vCluster orphans the workloads (per the vCluster documentation).
- No sync waves across several Applications as the demo needs, and the values would live in the Platform template instead of the repository.

### Option C: Argo CD running inside each vCluster

PRO

- Tenant-local, no Platform proxy dependency.

CON

- One Argo CD per developer to run, upgrade and secure, at roughly 1 GiB each on a quota that already does not fit a full stack.
- Duplicates the single Argo CD that ADR-011 already relies on.

### Option D: Generalise the demo mechanism (chosen)

PRO

- Already proven live: the `demo` vCluster runs the full stack this way.
- Uses the registration the Platform already provides, one Argo CD, one set of AppProjects.
- Secrets never enter the tenant's reach.

CON

- The Platform proxy is a dependency: if it is down, Argo CD cannot reach any tenant. Running workloads keep running.
- Needs a rule for the order of deletion (see Consequences).

## Decision

We will deploy Naira workloads only into vClusters, through one ApplicationSet that generalises the demo mechanism.

### Selection

`developers.yaml` gets an optional `stack` field. An entry without it is an empty vCluster, as today. `stack: dev` deploys `naira` and `test-dependencies` with a small footprint. `stack: demo` is the existing demo profile. The `demo: naira` field is replaced by `stack: demo`. Removing the field removes the stack; removing the entry removes the vCluster ([ADR-011](./011-manage-vcluster-lifecycle-through-gitops.md)).

### Mechanism

One ApplicationSet reads `developers.yaml` and renders, per entry, a parent from a Local Chart in `test-infrastructure`. The parent creates the child Applications with sync waves (secrets, then `naira`, then `test-dependencies`, then ingress). Profiles are values files of that chart; per-developer overrides are an optional values file reviewed like any pull request.

Destinations are the Argo CD clusters the Platform registers. The target is to discover them with a `clusters` generator, using labels the Platform puts on the cluster Secret (`integrations.argoCD.cluster.metadata.labels`), so no Platform URL is built by hand. Until a test on a live instance shows that the labels are applied and can carry a per-instance value, the deterministic proxy URL stays, as in the demo.

The Platform-managed `deploy.argoCD.applications` is not used (Option B).

### Secrets

Tenants get no access to OpenBao. The host's ESO writes Secrets into the vCluster's host namespace, and the vCluster template syncs exactly those names in. Passwords used only inside a vCluster are generated by an ESO `Password` generator with `refreshPolicy: CreatedOnce`, so a developer vCluster needs nothing seeded. Values that cannot be generated, such as an external API key, are read from OpenBao paths specific to the profile and are never used by `stack: dev`. The template must not enable `integrations.externalSecrets`, which would sync the host's ClusterSecretStores into the tenant.

### Charts and values

Workload Charts come from the source [ADR-015](https://github.com/naira-project/architecture/pull/37) selects, pinned by version. Values live in `test-infrastructure` and are layered: shared base, profile, optional per-developer file. No chart is sourced from a Git path outside `test-infrastructure`. CI renders every profile and fails on a rendered `Secret` or on AWS-specific configuration in workload values.

### Existing host deployment

The hand-applied `naira` and `test-dependencies` Applications on the host are retired once a vCluster carries the stack the team uses. This ADR does not add a GitOps copy of them.

## Consequences

### Positive

- A developer gets a full or small stack in their own vCluster by editing one file.
- The demo and developer stacks share one mechanism; the demo is a profile.
- The host cluster no longer runs Naira workloads; a broken stack affects one vCluster.
- Tenants cannot reach OpenBao, and generated secrets are worth nothing elsewhere.

### Negative

- Argo CD depends on the Platform proxy for every tenant destination.
- The template's list of synced Secret names is static and must match what the host namespace chart writes; changing it restarts the vClusters that follow the template (see test-infrastructure#77).
- A full stack does not fit the current per-vCluster quota; `stack: dev` has to stay small, and quotas and node pools need sizing as stacks multiply.
- Deleting a vCluster before its Applications leaves their resources behind. The generated Applications carry the resources finalizer and are removed with the entry, but the order must be verified on a live instance before the first developer opts in.

### Open items to verify

- Whether the Platform applies `cluster.metadata.labels` with a per-instance value from a template parameter, to enable the `clusters` generator.
- The deletion order described above.
- How `stack: dev` is sized (resource requests so Karpenter adds nodes, quotas).

## Related links

- [RFC-009: One Deployment Path for Naira](../rfc/rfc-009-deployment-consolidation.md)
- [ADR-011: Manage vCluster Lifecycle through GitOps](./011-manage-vcluster-lifecycle-through-gitops.md)
- [ADR-015: Pull Workload Charts directly from GHCR](https://github.com/naira-project/architecture/pull/37)
- [test-infrastructure#65](https://github.com/naira-project/test-infrastructure/pull/65): host-cluster deployment, closed in favour of this decision
- [vCluster Platform: Connect to Argo CD](https://vcluster.com/docs/platform/integrations/argocd/connect-argocd)
- [vCluster Platform: Deploy applications](https://vcluster.com/docs/platform/integrations/argocd/deploy-applications)
