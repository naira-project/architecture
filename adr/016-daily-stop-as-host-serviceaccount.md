---
status: proposed
date: 2026-12-03
written-by: Marcel Frizler
---

# ADR-016: Daily Stop Runs as a Host ServiceAccount, on Weekdays

## Context

[ADR-011](./011-manage-vcluster-lifecycle-through-gitops.md) decides a daily stop: a job on the host cluster puts labelled vClusters to sleep at 20:00, and a mirror job wakes them at 07:00. According to ADR-011, the job uses "a platform access key scoped to sleep and wakeup". The implementation ([test-infrastructure#43](https://github.com/naira-project/test-infrastructure/issues/43)) showed that this key cannot be built on the free tier:

- Sleep and wakeup are not separate API operations. `vcluster platform sleep` updates the `VirtualClusterInstance` and sets the annotation `sleepmode.loft.sh/force`. `vcluster platform wakeup` removes this annotation and sets `sleepmode.loft.sh/last-activity`. A key that can do this can also edit the rest of the instance.
- The built-in project roles cannot grant this permission. `loft-management-project-user` allows `create`, `get` and `list` on instances, but not `update` or `patch`. `loft-management-project-viewer` allows only `watch`. A custom role template is not verified on the free tier.
- In the cluster, the platform service has only a self-signed certificate (`O=loft`). Thus, a CLI login from a pod needs `--insecure`.
- The kube-apiserver also serves the management API of the platform as an aggregated API. On this path, host RBAC applies.

Also, the team wants the vClusters to sleep on the weekend. With a daily wakeup at 07:00, the jobs wake every labelled vCluster on Saturday and Sunday.

## Decision drivers

- No long-lived secret, if possible.
- Least privilege that the free tier can express.
- TLS with certificate verification.
- The job changes the same fields as the platform CLI, so that the platform still controls the sleep.

## Alternatives considered

### Option A: Platform user with an access key (ADR-011)

CON

- The key needs `update` on instances. Project User does not include it. A custom role template is not verified. The fallback is Project Admin, which has too many permissions.
- The key is a secret in OpenBao, delivered by ESO and rotated by hand.
- In the cluster, the login works only with `--insecure`.

### Option B: Host ServiceAccount with a namespace Role on the aggregated API

PRO

- No stored secret: the pod gets a short-lived projected token.
- TLS goes through the kube-apiserver and is verified.
- The Role is limited to one project namespace and to `get`, `list` and `patch`.

CON

- `patch` also allows changes to fields other than the sleep annotations.

### Option C: Automatic sleep of the platform (`sleepSchedule` and `wakeupSchedule` on the instance)

CON

- Not available on the free tier (ADR-011).

## Decision

We use Option B. This ADR amends the section "Daily stop" of ADR-011. The rest of ADR-011 stays.

- The job runs as a host ServiceAccount. A Role in the project namespace (`p-default`) allows `get`, `list` and `patch` on `virtualclusterinstances.management.loft.sh`. There is no platform user and no access key.
- The job sets the same annotations as the CLI. Wakeup removes `force` and `force-duration` and sets `last-activity`. Sleep can run in one of two modes:
  - **Wake on request** (initial mode): sleep sets `sleepmode.loft.sh/force=true` without `force-duration`. The first request through the platform proxy wakes the vCluster, as ADR-011 says.
  - **Prevent wakeup**: sleep also sets `sleepmode.loft.sh/force-duration=0`, like `--prevent-wakeup 0`. Only the wakeup job or a person who runs `vcluster platform wakeup` wakes the vCluster.

  We start with wake on request. The wakeup job logs each instance that is already awake at 07:00. If these logs show that vClusters wake at night without anyone working, we switch to prevent wakeup. This switch is an implementation change and needs no new ADR.
- Wakeup does not wake an instance that a person put to sleep with `--prevent-wakeup` on purpose.
- Sleep runs at 20:00 every day. Wakeup runs at 07:00 from Monday to Friday. Both use the time zone `Europe/Berlin`. Labelled vClusters sleep from Friday 20:00 to Monday 07:00.
- The label `naira.io/daily-sleep=true` selects the instances. This label is set by default for each Git entry. An entry can opt out in Git.
- The deny-list for dev/staging stays as ADR-011 decides. We add it when such an environment exists. Today there is none.

## Verification

EKS Auto Mode, vCluster Platform 4.12 (free tier), vCluster 0.37, on the sandbox on 2026-12-03, with a temporary ServiceAccount and Role.

| Check | Result |
| --- | --- |
| List the labelled instances in `p-default` | Works |
| List the instances in all namespaces | Denied |
| Sleep through the annotation | `Sleeping`, pods removed |
| Wakeup through the annotations | `Ready` after 25 s |

## Consequences

### Positive

- No secret, no rotation and no ESO wiring for the job.
- TLS is verified.
- The Role is in Git and can be reviewed.
- The vClusters also sleep on the weekend.

### Negative

- `patch` can change each field of the instances in the project namespace. ArgoCD reverts the fields that are declared in Git. Changes to undeclared fields are not detected, as in ADR-011.
- The job depends on the annotation names. These names are an internal contract of vCluster 0.38 and Platform 4.12. Check them again at each platform upgrade.
- On the weekend, nothing wakes the vClusters automatically. To work on the weekend, a person wakes the vCluster by hand or sends a request through the proxy.
- In the wake on request mode, a forgotten client (for example a watch in a terminal) can wake a vCluster at night. The vCluster then runs until the next sleep at 20:00.
- In the prevent wakeup mode, work after 20:00 or on the weekend always needs an explicit `vcluster platform wakeup`. A request alone does not wake the vCluster.

## Related links

- [ADR-011: Manage vCluster Lifecycle through GitOps](./011-manage-vcluster-lifecycle-through-gitops.md)
- <https://github.com/naira-project/test-infrastructure/issues/43>
- <https://github.com/naira-project/test-infrastructure/pull/74>
