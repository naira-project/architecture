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
- Developers create their own ExternalSecrets inside their vCluster.
- A tenant must not be able to read host secrets or another tenant's secrets.
- As little self-built automation as possible; use what the Platform and Argo CD provide (limited to what the current license includes).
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

### Secrets: how a tenant gets its own ExternalSecrets

Verified on the sandbox (vCluster 0.37.0, current license) on `jagdeepm-dev`, 2026-12-11, with fake-provider stores.

| Option | Verdict |
| --- | --- |
| Host ESO writes named Secrets into the host namespace, the template syncs them in (the demo today) | Rejected for developers: they cannot create ExternalSecrets, and every new Secret needs a template change that restarts every vCluster that follows it |
| `integrations.externalSecrets` (sync host ClusterSecretStores into the tenant) | Not possible: it is a vCluster Pro feature, and the syncer refuses to start (`vcp-distro-integrations-external-secrets` is not available in the license). It would also expose the shared store |
| Generic custom-resource sync: ExternalSecrets to the host, a namespaced `SecretStore` from the host | Chosen. Works on the current license |

#### Getting the generated Secret into the tenant

Verified on `jagdeepm-dev`, 2026-12-11, with a throwaway vCluster that used the chosen sync settings, the OpenBao role `vc` pattern (as `adr017-vc` bound to `loft-default-v-adr017-*`) and, for the last step, a `fake` provider.

- The tenant gets the ESO CRDs and the `default/openbao` SecretStore without installing anything. A tenant ExternalSecret reaches the host ESO, reads its own `vclusters/<host namespace>/*` path, and is denied another vCluster's path and `demo/hello` through that store. The status of the tenant's ExternalSecret mirrors the host's (`SecretSynced` and the error state).
- **The Secret ESO creates is not synced into the tenant.** ESO copies the host ExternalSecret's labels onto the Secret, including `vcluster.loft.sh/managed-by`, so the vCluster treats it as its own to-host object and skips the `fromHost.secrets` mapping. Removing those labels (and the `vcluster.loft.sh/object-*` annotations) by hand made it sync within seconds. Blanking them with a `patches` entry on the ExternalSecret has no effect (the vCluster re-adds them), and ESO `template.metadata.labels` can change a value but not remove the key.
- **Chosen workaround: a label-free host copy.** A host-side chart (made by the platform, not by the vCluster) renders a `kubernetes`-provider store, a ServiceAccount whose Role can `get` only the listed Secret names, and one ExternalSecret `<name>-copy` per name. The template maps `<name>-copy` to `default/<name>`, so developers list the Secret their ExternalSecret creates. The copy synced into the tenant with the right value.
- Cost: one more Application per vCluster, and a Secret exists twice on the host. A store `hostsecrets` is visible by name to a tenant ExternalSecret; its Role limits it to the listed Secrets, which the tenant created itself.

A tenant cannot obtain a token for `openbao-eso` (verified on `jagdeepm-dev`, 2026-12-11, on a throwaway vCluster with `externalSecrets: true`). Three tokens were checked with a host `TokenReview`, the check OpenBao's Kubernetes login makes: a `TokenRequest` for a tenant ServiceAccount named `openbao-eso`, the default-mounted token of a pod running as it, and a projected `serviceAccountToken` of the same pod. All three were rejected (`invalid bearer token`), because the tenant's tokens are signed by the vCluster, not the host. A token for the real host ServiceAccount authenticated as `system:serviceaccount:<host namespace>:openbao-eso`. Tenant pods run on the host as the shared ServiceAccount `vc-workload-<name>` with `automountServiceAccountToken: false`, which the role does not accept. This holds only while `sync.toHost.serviceAccounts` stays off and nothing hands the tenant a host token; rerun the check if either changes. A real OpenBao login was not tried.

#### A tenant ExternalSecret can write into the host namespace

Verified on `jagdeepm-dev`, 2026-12-11, on a throwaway vCluster with `externalSecrets: true`. The host `target.name` is the tenant's choice, and the host ESO acts on it in the vCluster's host namespace, which also holds the control plane's Secrets. Without a guard, an ExternalSecret with `creationPolicy: Merge` added a key to `<name>-certs` (CA keys), and one with `creationPolicy: Owner` replaced all data of `vc-<name>` (the control plane's own Secret). This applies to any ExternalSecret sync to the host, whatever the store.

Chosen guard: a `patches` entry on `sync.toHost.customResources` for ExternalSecrets rewrites `spec.target.name` to `es-<name>` on the way to the host and strips the prefix on the way back. With it, Merge and Owner attempts at `<name>-certs`, `vc-<name>` and `vcluster-platform-api-key` changed nothing, and an ordinary ExternalSecret still produced `es-<name>`. Reads through the `hostsecrets` store of the host copy were limited to the listed names by its Role: a read of `vc-<name>` and a `find` over all Secrets were denied. The host copy reads `es-<name>`.

An ExternalSecret without `target.name` is not rewritten (the patch skips an absent field): ESO names the host Secret after the host ExternalSecret, a generated name that cannot be listed in `secrets`, so developers must always set `target.name` (verified on a throwaway vCluster, two such ExternalSecrets got two different generated names, no collision). Not verified: other host names starting with `es-`.

A tenant ExternalSecret can also read host Secrets: `spec.target.template.templateFrom[].secret` is resolved by the host ESO in the ExternalSecret's own namespace, which is the vCluster's host namespace. Verified on a throwaway vCluster (2026-12-11): a tenant ExternalSecret naming a host-only Secret in `templateFrom` put its content into `es-<name>` and, through the host copy, into the tenant. Chosen guard: a second `patches` entry on the same resource sets `spec.target.template.templateFrom` to `undefined`; on the host the field was gone and the content no longer leaked. Other fields (`dataFrom.sourceRef.generatorRef`, a short `refreshInterval`, the count of ExternalSecrets) are not guarded; a host-side admission policy that checks ExternalSecrets carrying the vCluster's `vcluster.loft.sh/managed-by` label is the stronger layer and is not built. The ESO flag `--unsafe-allow-generic-targets` (`target.manifest`) must stay off.

The tenant's network is a separate assumption. The pro template, unlike the demo and e2e templates, has no tenant NetworkPolicy. Tenant pods run on the host and can reach OpenBao (plain HTTP), the node metadata service and other pods. The token checks above do not cover those paths; a tenant NetworkPolicy in the pro template is a prerequisite for `externalSecrets`, not yet done.

### Option D: Generalise the demo mechanism (chosen)

PRO

- Already proven live: the `demo` vCluster runs the full stack this way.
- Uses the registration the Platform already provides, one Argo CD, one set of AppProjects.
- Secrets reach the tenant only by name, from a per-vCluster list (see Secrets).

CON

- The Platform proxy is a dependency: if it is down, Argo CD cannot reach any tenant. Running workloads keep running.
- Needs a rule for the order of deletion (see Consequences).

## Decision

We will deploy Naira workloads only into vClusters, through one ApplicationSet that generalises the demo mechanism.

### Selection

`developers.yaml` gets an optional `stack` field. An entry without it is an empty vCluster, as today. `stack: dev` deploys a small stack; today that is catalog, ui, portal and Keycloak, and test dependencies are added when a developer needs one. Renaming `demo: naira` to `stack: demo` is planned and not implemented: today `demo: naira` is unchanged and `stack` accepts only `dev`. Removing the field removes the stack; removing the entry removes the vCluster ([ADR-011](./011-manage-vcluster-lifecycle-through-gitops.md)).

### What a developer chooses

The charts already expose the toggles: `catalog.plugins.<name>.enabled` for plugins, and flags for the test dependencies (MLflow, OpenMetadata, Langfuse, monitoring, sample apps). `stack` picks a profile with a default set. An optional file `gitops/vclusters/values/<name>/naira.yaml` (a `test-dependencies.yaml` follows with the test dependencies) holds only what differs, and is reviewed like any pull request. CI renders each profile with its override and a script rejects anything outside an allow-list: only `catalog.plugins.<name>.{enabled,schedule,env}`, one YAML document per file, env names of the form `[A-Z_][A-Z0-9_]*` with plain scalar values and no template syntax, and names that look like credentials. Image overrides and chart-managed Secrets are not allowed. The credential check is a name pattern, so review still matters for env values. The vCluster `ResourceQuota` bounds what can be enabled. A plugin that needs a credential is off in the profiles until the developer seeds one under their path.

### Mechanism

One ApplicationSet per profile (`naira-demo` for `demo: naira`, `naira-dev` for `stack: dev`) reads `developers.yaml` and renders, per entry, a parent from the same Local Chart in `test-infrastructure`. The parent creates the child Applications with sync waves (host secrets 0; host copy and the stack 1; `naira` 2). A `test-dependencies` child follows with the test dependencies. This keeps Applications in `test-infrastructure`; RFC-009 places Applications and ApplicationSets in `test-dependencies`, so the RFC needs updating when this ADR is accepted. Profiles are values files of that chart; per-developer overrides are an optional values file reviewed like any pull request.

Destinations are the Argo CD clusters the Platform registers, addressed by the deterministic Platform proxy URL, as in the demo. A `clusters` generator selecting vClusters by label is not possible on vCluster 0.37.0: the chart schema rejects `integrations.argoCD.cluster` (the documented label field belongs to newer versions). It can replace the URL when vCluster is upgraded.

The Platform-managed `deploy.argoCD.applications` is not used (Option B).

### Secrets

Developers create ExternalSecrets inside their vCluster. A namespaced `SecretStore` in the vCluster's host namespace is the only store they can use, so no tenant can read anything outside its own OpenBao path.

- **Store per vCluster.** For each `developers.yaml` entry with a stack, GitOps creates in the host namespace `loft-default-v-<name>` a ServiceAccount `openbao-eso` and a namespaced `SecretStore` that logs in to OpenBao as that ServiceAccount (see "OpenBao access per vCluster"). A namespaced store can only be used by ExternalSecrets of its own namespace, so it needs no `conditions`.
- **Sync, with the generic custom-resource sync.** The template sets `sync.toHost.customResources` for `externalsecrets.external-secrets.io/v1`, and `sync.fromHost.customResources` for `secretstores.external-secrets.io/v1` with `scope: Namespaced` and a `mappings.byName` entry for that vCluster's store. The tenant's ExternalSecrets land in the host namespace, where the host ESO reconciles them. The tenant must have the ESO CRDs, and must not run its own ESO, which would race the host's.
- **Secrets come back by name, from a per-vCluster list.** The host ESO writes the target Secret into the host namespace, and `sync.fromHost.secrets.mappings.byName` maps it into the tenant. No pattern is possible: a prefix such as `"/app-*"` is rejected (the key must be a valid object name), and the only wildcard for the vCluster's own namespace, `"": "default/*"`, would sync every Secret there. That namespace also holds the control plane's certificates (`<name>-certs`), its admin kubeconfig (`vc-<name>`), the Platform API key and the Helm release Secrets. So each vCluster lists the Secret names it needs, in its `developers.yaml` entry or per-developer values file, and CI limits the name shape. The vCluster chart passes the list to the instance as a template parameter (`fromHostSecrets`, comma-separated), and the template renders one mapping per name with a `range` loop. Verified on `jagdeepm-dev`: listed names synced and an unlisted Secret did not. Adding a name recreated that vCluster's control-plane pod within about 90 seconds and did not touch any other vCluster, so a new Secret name costs a pull request and a short restart of one vCluster, not a shared template change.
- **Cluster-scoped stores are the hole.** An ExternalSecret that names a host `ClusterSecretStore` is passed to the host as is, even when the store was never synced into the tenant. The host ESO then uses it if the store's `conditions` allow the namespace. A store whose conditions named another namespace was denied (`denied by spec.condition`), and one whose conditions admitted the vCluster's namespace was used. `ClusterSecretStore` objects cannot be hidden per vCluster, because name mappings need `scope: Namespaced`. `conditions.namespaces` is an allow-list of namespaces, not an exclusion, and a store without it admits every namespace. Every host `ClusterSecretStore` must therefore carry an allow-list that contains no tenant namespace (`loft-default-v-*`). On the sandbox, `openbao-platform` has no conditions today, so test-infrastructure#76 is a prerequisite. A CI check that fails while any entry has `externalSecrets: true` and a store lacks conditions is planned and does not exist yet: today only a comment in `developers.yaml` guards it.
- **Seeding.** A developer's values live under `secret/vclusters/loft-default-v-<name>/`, written by Platform Engineering for now (see "OpenBao access per vCluster").
- **Generated passwords.** Passwords used only inside a vCluster (PostgreSQL, Keycloak) come from an ESO `Password` generator with `refreshPolicy: CreatedOnce`, written into the host namespace and synced in by name for the stack. A `stack: dev` vCluster needs nothing seeded.
- **Demo.** `stack: demo` keeps its dedicated store and paths until it moves onto the same per-vCluster store.

### OpenBao access per vCluster

Today every OpenBao role is bound to ESO's own ServiceAccount (`external-secrets/external-secrets`), and the store picks the role. Isolation between consumers therefore rests only on each store's `conditions` (test-infrastructure#76), not on OpenBao: whoever may use a store gets its role's policy. For tenants that is too weak, so each vCluster gets its own identity, which OpenBao verifies through the Kubernetes TokenReview API.

- **Identity.** The ServiceAccount `openbao-eso` in the vCluster's host namespace. A tenant cannot create ServiceAccounts there: `sync.toHost.serviceAccounts` stays off, `sync.toHost.stores` stays off, and no tenant pod can run under a host ServiceAccount.
- **One role and one policy for all vClusters (chosen; verified on stand-in names, see below).** The role `vc` is bound to the name `openbao-eso` in the namespaces `loft-default-v-*`. Its policy is written once, with the caller's namespace templated from the token's identity alias metadata:
  ```hcl
  path "secret/data/vclusters/{{identity.entity.aliases.<kubernetes mount accessor>.metadata.service_account_namespace}}/*"     { capabilities = ["read"] }
  path "secret/metadata/vclusters/{{identity.entity.aliases.<kubernetes mount accessor>.metadata.service_account_namespace}}/*" { capabilities = ["list", "read"] }
  ```
  A vCluster can read only `secret/vclusters/loft-default-v-<name>/*`, and OpenBao enforces that from the verified ServiceAccount namespace, not from a store setting. Adding or removing a vCluster needs no OpenBao change. The seed job writes the policy once, resolving the mount accessor from `bao auth list`.
- **Fallback, not needed: a role and a policy per vCluster.** Had OpenBao 2.5.3 (chart 0.28.2) not bound a role to a namespace pattern, an ApplicationSet over `developers.yaml` runs a Job in the OpenBao namespace per vCluster. It logs in as a ServiceAccount whose role `vc-provisioner` may write only `sys/policies/acl/vc-*` and `auth/kubernetes/role/vc-*`, and creates `vc-<name>` bound to `openbao-eso` in `loft-default-v-<name>` with the policy for that path. The Job is platform-owned and reviewed in Git. It never holds the root token, which exists only for the init and seed Jobs.
- **Verified on the sandbox (OpenBao 2.5.3, 2026-12-11)** with a throwaway role, policy and paths, since deleted. A role bound to `openbao-eso` in `adr017-*` accepted logins from `adr017-a` and `adr017-b`. A login from another namespace was refused (`namespace not authorized`), as was a login from another ServiceAccount name in a matching namespace (`service account name not authorized`). With the templated policy, a token from `adr017-a` read `secret/vclusters/adr017-a/*`, got 403 on `secret/vclusters/adr017-b/*`, on `secret/testbed/*`, and could not list `secret/vclusters`. A namespaced `SecretStore` using `serviceAccountRef: openbao-eso` became `Valid`, an ExternalSecret for its own path synced, and one for the other path failed with `could not get secret data from provider`. Whether a tenant can obtain a token for the host ServiceAccount was tested separately on a real vCluster (next paragraph).
- **Not chosen.** Extending the seed job with a list of vClusters needs a manual run per change and drifts from `developers.yaml`. A `ClusterSecretStore` per vCluster cannot be hidden from other tenants (name mappings need `scope: Namespaced`).
- **Writing values.** Developers have no OpenBao login in this decision. Platform Engineering writes `secret/vclusters/loft-default-v-<name>/*` with `scripts/openbao.sh`, and a self-service writer (the `developer-scratch` policy already exists, with no role) is a later decision.
- **Removal.** Removing an entry deletes the host namespace, the ServiceAccount and the store. The values under `secret/vclusters/loft-default-v-<name>/` stay until Platform Engineering deletes them, and a new vCluster with the same name would read them. `openbao.sh` gets a cleanup command.

### Charts and values

Workload Charts come from the source [ADR-015](https://github.com/naira-project/architecture/pull/37) selects, pinned by version. Values live in `test-infrastructure` and are layered: shared base, profile, optional per-developer file. No chart is sourced from a Git path outside `test-infrastructure`. CI renders every profile and rejects demo-only parts in the dev profile. A check for rendered `Secret` objects or AWS-specific configuration in workload values is not implemented.

### Existing host deployment

The hand-applied `naira` and `test-dependencies` Applications on the host are retired once a vCluster carries the stack the team uses. This ADR does not add a GitOps copy of them.

## Consequences

### Positive

- A developer gets a full or small stack in their own vCluster by editing one file.
- The demo and developer stacks share one mechanism; the demo is a profile.
- The host cluster no longer runs Naira workloads; a broken stack affects one vCluster.
- Developers manage their own ExternalSecrets, and a tenant reaches only its own OpenBao path.
- Generated secrets are worth nothing outside the vCluster.

### Negative

- Argo CD depends on the Platform proxy for every tenant destination.
- A tenant's ExternalSecret target is not synced back directly; each listed Secret has a platform-made host copy (see above). Drop it if vCluster stops marking ESO-created Secrets as its own.
- The template's list of synced Secret names is static and must match what the host namespace chart writes; changing it restarts the vClusters that follow the template (see test-infrastructure#77).
- Each vCluster adds a host ServiceAccount and `SecretStore`. OpenBao values of a removed vCluster are not deleted automatically.
- Secrets reach the tenant by name, so a developer lists each Secret name in Git, and a change restarts that vCluster's control plane for about 90 seconds.
- A full stack does not fit the current per-vCluster quota; `stack: dev` has to stay small, and quotas and node pools need sizing as stacks multiply.
- Deleting a vCluster before its Applications leaves their resources behind. The generated Applications carry the resources finalizer and are removed with the entry, but the order must be verified on a live instance before the first developer opts in.

### Open items to verify

- The same checks against the real `loft-default-v-*` pattern and role names (the tests used `adr017-*` names).
- A tenant NetworkPolicy in the pro template, a host-side admission policy for tenant ExternalSecrets, and a CI gate on `externalSecrets` (see above).
- The host copy and the `es-` prefix under Argo CD (only rendered, and run by hand on a throwaway, so far).
- Which other host-namespace resources the host ESO would act on for a tenant ExternalSecret beyond its target Secret (the generators and `PushSecret` are not synced, which was not tested).
- Whether vCluster fixes the label inheritance upstream, which would make the host copy unnecessary.
- The deletion order described above.
- How `stack: dev` is sized (resource requests so Karpenter adds nodes, quotas).

## Related links

- [RFC-009: One Deployment Path for Naira](../rfc/rfc-009-deployment-consolidation.md)
- [ADR-011: Manage vCluster Lifecycle through GitOps](./011-manage-vcluster-lifecycle-through-gitops.md)
- [ADR-015: Pull Workload Charts directly from GHCR](https://github.com/naira-project/architecture/pull/37)
- [test-infrastructure#65](https://github.com/naira-project/test-infrastructure/pull/65): host-cluster deployment, closed in favour of this decision
- [vCluster Platform: Connect to Argo CD](https://vcluster.com/docs/platform/integrations/argocd/connect-argocd)
- [vCluster Platform: Deploy applications](https://vcluster.com/docs/platform/integrations/argocd/deploy-applications)
