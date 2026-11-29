# Self-Hosted 5G/4G Core Lab — Bare-Metal Kubernetes, GitOps-Managed

A cloud-native mobile core network, built end-to-end on standards-based infrastructure: a Kubernetes platform following CNCF cloud-native patterns (GitOps delivery, declarative infrastructure, service-based networking) hosting a 3GPP-compliant 5G Core (Service-Based Architecture) interworking with a 4G EPC — deployed on a bare-metal cluster, with its own container registry, a full observability stack, and, layered on top, real network microsegmentation validated against an independent breach-and-attack-simulation tool.

This README documents the platform itself. The security work built on top of it is documented separately (see [Related projects](#related-projects) below).

## Overview

- **Core network:** [Open5GS](https://github.com/open5gs/open5gs), deployed with the full set of 5G Core Network Functions plus the 4G EPC Network Functions needed for interworking — not a minimal/demo subset.
- **Platform:** [k3s](https://k3s.io/) across 2 bare-metal nodes (a repurposed desktop as control-plane, a repurposed laptop as worker), [Calico](https://www.tigera.io/project-calico/) as CNI.
- **Delivery:** [ArgoCD](https://argo-cd.readthedocs.io/) — the workloads of each ArgoCD `Application` are declared in Git and continuously reconciled. The `Application` objects in `argocd/apps/` are updated from Git by a root `Application` (app-of-apps); the others (`argo/applications/`, `cnf-dummy`, `guestbook`) are still applied by hand: see [How ArgoCD Applications are updated](#how-argocd-applications-are-updated).
- **Registry:** [Harbor](https://goharbor.io/), self-hosted, instead of depending on a public registry.
- **Observability:** `kube-prometheus-stack` (Prometheus + Grafana) and Loki for logs.
- **RAN simulation:** [UERANSIM](https://github.com/aligungr/UERANSIM) for the 5G radio/UE side, exercising real registration, authentication and user-plane traffic against the core.
- **Security layer on top:** default-deny Kubernetes `NetworkPolicy` microsegmentation across the whole core, adversarially validated with an independent breach-and-attack-simulation tool — see [Related projects](#related-projects).

## Why build this

Most hands-on Kubernetes/GitOps portfolios are built on generic web workloads. This project exists to get the same operational experience — GitOps delivery, observability, network security — against a workload that follows real standards on both sides of the stack: 3GPP-defined signaling (NGAP, PFCP, GTP, Diameter) and a Service-Based Architecture with dynamic NF discovery on the telecom side, and CNCF-defined cloud-native patterns (Kubernetes-native orchestration, GitOps continuous delivery) on the platform side — not simplified stand-ins for either.

## Architecture

![Architecture diagram: a Git repo feeds ArgoCD, which reconciles a k3s cluster running Calico CNI. The open5gs namespace hosts the 5G Core SBA network functions and the 4G EPC network functions, interworking over Diameter and GTP-C, protected by 25 default-deny NetworkPolicy objects. ArgoCD also manages Harbor and the observability stack. UERANSIM, running as an external process, connects to the 5G Core over NGAP and GTP-U.](./architecture.png)

**Core network functions deployed:**

| Domain | Network Functions |
|---|---|
| 5G Core (SBA) | AMF, AUSF, BSF, NRF, NSSF, PCF, SCP, SMF, UDM, UDR, UPF |
| 4G EPC (interworking) | HSS, MME, PCRF, SGW-C, SGW-U |
| Shared | MongoDB (subscriber data), WebUI |

The 5G Core follows the Service-Based Architecture's own discovery model: Network Functions don't address each other by fixed IP, they discover one another through the NRF (directly, or via the SCP as an indirect-communication proxy, depending on the NF). The 4G EPC interworks with it over Diameter (HSS↔MME, PCRF↔SMF) and GTP-C (MME↔SGW-C/SMF).

## Design decisions worth calling out

- **Real, repurposed hardware, not cloud VMs.** The control-plane node is a decade-old repurposed desktop; the worker is a repurposed laptop. Part of the point of this lab was learning to operate a cluster under real hardware constraints (limited RAM, mismatched CPU instruction sets between nodes) instead of provisioning uniform cloud instances.
- **CNI chosen for what it enables, not just connectivity.** The cluster originally ran Flannel, which provides overlay networking but does not enforce `NetworkPolicy` at all. Calico replaced it specifically to make the security layer possible — validated with zero pod loss during the migration and a full RAN registration cycle run before and after, to separate "did the CNI change break anything" from "do the policies break anything."
- **GitOps discipline, not just GitOps tooling.** Every change to the cluster goes through a branch, a pull request, and a review before merge — direct pushes to the main branch are disabled. ArgoCD is the only thing that applies changes to the live cluster.
- **Configuration mapped from the live cluster, not assumed from generic docs.** When building the network policy layer on top of this platform, every Network Function relationship was confirmed by reading the actual deployed `ConfigMap`/`Deployment`/`Service` objects rather than assuming Open5GS's generic reference architecture — which surfaced several real deviations from the documented default (see the microsegmentation project for details).

## Validated end-to-end

This isn't just a set of Deployments that report `Running` — the full 5G signaling path has been exercised against it with UERANSIM: SCTP/NG association and NG Setup, initial registration and 5G-AKA authentication, PDU Session establishment, and real user-plane traffic (UE → UPF → external network) with zero packet loss. That baseline is what the microsegmentation and breach-simulation work in the related projects was validated against, both before and after each change — to confirm that adding security controls never broke the thing they were protecting.

## Honest current scope

This is a working lab, not a finished product, and it's documented that way:

- The srsRAN release (`lab-srs-lte`) is kept at `replicaCount: 0` in `charts/srs-lte/values-lab.yaml` to free RAM; set it back to `1` to run it.
- 4G radio simulation (via srsRAN) is not functional yet — the 4G EPC Network Functions are deployed and interworking with the 5G side, but there's no live 4G RAN test today, only the 5G RAN path via UERANSIM.
- The two nodes run different k3s versions and have different CPU capabilities (one lacks a newer CPU instruction set that some container images require) — worked around today by being deliberate about which workloads land on which node, with version homogenization as known follow-up work.
- MongoDB runs `mongod` directly as uid/gid 999 (the image's `mongodb` user) rather than through the image's default `gosu`-based entrypoint. Around a node update in late 2026-10 (which updated package changed the behavior is not confirmed), `gosu` hung before exec'ing `mongod` (`setpriv` from the same image worked); the cause is the AppArmor behavior described in [Known issue](#known-issue-default-apparmor-profile-blocks-signals-inside-a-container) below. That left the pod `Running` with nothing listening on 27017 and every NF that needs subscriber data failing. The Deployment has no readiness/liveness probes yet, so that state was invisible to Kubernetes; adding a TCP probe on 27017 is known follow-up work.

## How ArgoCD Applications are updated

Checked for `lab-harbor` on 2026-11-28: merging a change to its file (`argocd/apps/harbor-app.yaml`) does **not** change the `Application` object in the cluster. Its `syncPolicy.automated` (`prune` + `selfHeal`) only reconciles what the `Application` manages (the Helm chart's resources); nothing watches the `Application` definition itself, and there was no app-of-apps at that date. The live object carried a `kubectl.kubernetes.io/last-applied-configuration` annotation, i.e. it was applied by hand. The same gap was already noted in the lab notes on 2026-08-11. It was not checked for the other Applications (`argocd/apps/` and `argo/applications/`).

Evidence: after the pull requests that added `database.podAnnotations` (the AppArmor annotation, see below) and the Harbor secrets (see below) were merged, the live `lab-harbor` spec still lacked those values; `kubectl diff -f argocd/apps/harbor-app.yaml` showed exactly those additions and nothing else.

Until 2026-11-29 every `Application` file needed that manual step. Since the root `Application` below exists, it is only needed for `Application` files the root does not track (`argo/applications/`). After merging a change to one of those, apply it by hand:

```bash
kubectl diff -f argo/applications/lab-open5gs.yaml   # read-only: shows live vs. file
kubectl apply -f argo/applications/lab-open5gs.yaml  # updates the Application object; ArgoCD then syncs
```

Changes inside a chart that an `Application` already tracks (for example `charts/open5gs`, `charts/srs-lte`) are picked up by ArgoCD after the merge without that step; the MongoDB and `srs-lte` replica fixes were. A pointer from an `Application` to a chart in this repo is itself part of the `Application` file, so changing it needs the manual apply unless the root tracks that file.

### App-of-apps, stage 1

`argocd/bootstrap/app-of-apps.yaml` defines a root `Application`, `app-of-apps`, that tracks the directory `argocd/apps/` (`lab-harbor`, `kube-prometheus-stack`, `loki-stack`). Once the root exists in the cluster, merging a change to one of those files updates the live `Application` without the manual `kubectl apply` above. This is the pattern described in the ArgoCD [Cluster Bootstrapping](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/) page.

- **Status:** the root was applied by hand on 2026-11-29 (`kubectl diff`, then `kubectl apply -f argocd/bootstrap/app-of-apps.yaml`; nothing can bootstrap the root from Git). Checked afterwards: `app-of-apps` is `Synced` and `Healthy`, the resources it manages are the three `Application`s of `argocd/apps/` (all `Synced`), and no new Harbor ReplicaSet appeared after its first sync. The Git-to-cluster path was verified the same day: after the pull request that added a `managed-by: app-of-apps` label to those three files was merged, the label appeared on the three live `Application`s within about five minutes, with no manual apply (`kubectl get applications -n argocd -L managed-by`); the other five Applications have no label, as expected.
- **Before it was written**, the five `Application` files in this repo were compared with the live objects (`kubectl diff`, 2026-11-28). `lab-harbor`, `loki-stack`, `lab-open5gs` and `lab-srs-lte` showed no differences. `kube-prometheus-stack` differed in its Grafana admin settings and was applied by hand the same day, so the first sync of the root should find nothing to change in `argocd/apps/`. That comparison does not replace reading the root's first sync.
- **`prune: false`, `selfHeal: true`.** Removing a file from `argocd/apps/` does not delete the live `Application`. `lab-harbor` carries the `resources-finalizer.argocd.argoproj.io` finalizer, so deleting that `Application` would also delete the Harbor workloads it manages. The root has no finalizer, so deleting it does not cascade to the children. With `selfHeal`, a change made by hand to a child is reverted to what Git says.
- **Not covered yet:** `argo/applications/` (`lab-open5gs`, `lab-srs-lte`, project `telcolab1`) and `cnf-dummy` and `guestbook` (no definition found in this repo). They are still applied by hand.

## Known issue: default AppArmor profile blocks signals inside a container

Observed 2026-11-25 on both nodes (Ubuntu 26.04.1; kernel 7.0.0-44 confirmed on the control-plane node), after OS updates:

- **Symptom.** Containers that start as root and call `gosu` (the official `mongo` and `postgres` images) never reach their main process: `gosu` sits at ~100% of one core, spinning on `sched_yield` (`strace -c`). Separately, PostgreSQL, even running directly as uid 999, waited ~299 s at startup, or hung in its first client connection, instead of starting in about a second.
- **Cause.** The default containerd AppArmor profile (`cri-containerd.apparmor.d`) is being applied stacked with `unconfined` (`cri-containerd.apparmor.d//&unconfined`), and the kernel log shows `DENIED` for signals between processes of the same container (`comm="gosu"`: `rtmin+1`; `comm="postgres"`: `urg`, `term`, `usr1`). `gosu` (a Go program) and PostgreSQL appear to depend on those signals, which is consistent with the hangs but not proven at the code level. The exact profile text and which package update introduced the stacking were not verified.
- **Evidence.** Controlled tests on `postgres:18` (same image, same node, `emptyDir`): root + `gosu` + default profile spins; root + `gosu` + `Unconfined` starts in under 30 s; uid 999 + default profile hangs; uid 999 + `Unconfined` starts in under 30 s. On the real Harbor database, with the same volume, startup to "ready to accept connections" dropped from ~299 s to ~1.3 s with `Unconfined`.
- **Mitigations in this repo.**
  - MongoDB runs as uid/gid 999 so `gosu` is never called (see above).
  - The Harbor database container carries the pod annotation `container.apparmor.security.beta.kubernetes.io/database: unconfined` (`argocd/apps/harbor-app.yaml`, `database.podAnnotations`).
- **Trade-off.** `Unconfined` removes AppArmor confinement for that one container only; namespaces, cgroups and capabilities still apply. It is deliberately not used on workloads in a compliance-sensitive zone.
- **Caveats.** The annotation is deprecated since Kubernetes 1.30 (it works on the control-plane node's kubelet, v1.33.6; whether the worker's newer kubelet still honors it is untested here, and the Harbor database is pinned to the control-plane node). Remove it once a node-level fix (extending the profile to allow signals to the stacked label) or an upstream patch lands. Other pods may be affected: `DENIED` events so far only name `mongo` (probe processes) and `postgres`.

## Known issue: Harbor chart renders new random secrets

Observed 2026-11-28 (Harbor chart 1.19.2, ArgoCD `prune` + `selfHeal`):

- **Symptom.** `core`, `jobservice` and `registry` got new ReplicaSets and pods roughly every day (11 revisions of `core` in about 20 days; the last one at 14:30 CST on 2026-11-28), with no commit in this repo and no manual change. `portal`, `nginx`, `trivy`, `database` and `redis` were not affected, and the Application stayed `Synced` and `Healthy`.
- **Cause.** The chart generates random values when they are not given: the `core` internal secret, the CSRF key, the token-signing certificate and key, the `jobservice` secret, the `registry` HTTP secret and the htpasswd line (the chart itself notes that Helm's `htpasswd` adds a salt, so the line differs on each render). Those values feed the `checksum/*` annotations of the pod templates, so any new render changes the pods. Reproduced offline: rendering the chart twice with the same values (`helm template`) gave different `checksum/secret*` annotations on exactly those three Deployments, while the ConfigMap checksums were identical. This is reported upstream: [goharbor/harbor-helm#2263](https://github.com/goharbor/harbor-helm/issues/2263). Why the rollouts happened about once a day was not determined.
- **Change in this repo.** `argocd/apps/harbor-app.yaml` now points those values at Secrets that exist in the cluster, using options present in the 1.19.2 chart (`core.existingSecret`, `core.existingXsrfSecret`, `core.secretName`, `jobservice.existingSecret`, `registry.existingSecret`, `registry.credentials.existingSecret`). With those options set and the live values, two complete renders (`helm template`) were identical (0 differing lines, 2026-11-28). The change reached the cluster only after `kubectl apply -f argocd/apps/harbor-app.yaml` (see [How ArgoCD Applications are updated](#how-argocd-applications-are-updated)).
- **Secrets created by hand (not in Git).** In the `harbor` namespace:

  | Secret | Keys | Used by |
  | --- | --- | --- |
  | `harbor-core-internal` | `secret` | `core.existingSecret` |
  | `harbor-core-xsrf` | `CSRF_KEY` | `core.existingXsrfSecret` |
  | `harbor-core-token-tls` (type `kubernetes.io/tls`) | `tls.crt`, `tls.key` | `core.secretName` |
  | `harbor-jobservice-secret` | `JOBSERVICE_SECRET` | `jobservice.existingSecret` |
  | `harbor-registry-http-secret` | `REGISTRY_HTTP_SECRET` | `registry.existingSecret` |
  | `harbor-registry-credentials` | `REGISTRY_PASSWD`, `REGISTRY_HTPASSWD` | `registry.credentials.existingSecret` |

  The first values were copied from the Secrets the chart had generated on 2026-11-28, so tokens and credentials already in use stay valid. On a rebuilt cluster, create them with new values before ArgoCD syncs Harbor (the chart's `values.yaml` documents the expected lengths and key names).
- **Result so far.** Applied on 2026-11-28. That sync produced exactly one new ReplicaSet each for `core`, `jobservice` and `registry`; the new pods were `Running` with 0 restarts and the `database` pod was not restarted. Still to confirm: that `kubectl -n harbor get rs` shows no further new ReplicaSets over the following days, and that a Harbor login and an image push/pull work (that the stored htpasswd line matches `REGISTRY_PASSWD` was assumed, not checked).
- **Caveats.** These Secrets live only in the cluster, so a rebuild needs them recreated. No rotation procedure is defined yet, and the expiry date of the token certificate was not checked.

## Related projects

- [`networkpolicy-microsegmentation`](../networkpolicy-microsegmentation) — the default-deny `NetworkPolicy` design built on top of this platform.
- [`infection-monkey-validation`](../infection-monkey-validation) — adversarially validating that microsegmentation with an independent breach-and-attack-simulation tool.
- [`cloudflare-zero-trust`](../cloudflare-zero-trust) — perimeter-layer Zero Trust access control for this lab's observability dashboard.

## Credits

- [Open5GS](https://github.com/open5gs/open5gs) — open-source 5G/4G mobile core.
- [k3s](https://k3s.io/) — lightweight Kubernetes distribution.
- [Calico](https://www.tigera.io/project-calico/) — CNI and network policy enforcement.
- [ArgoCD](https://argo-cd.readthedocs.io/) — GitOps continuous delivery.
- [ArgoCD Cluster Bootstrapping](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/) — the app-of-apps pattern.
- [UERANSIM](https://github.com/aligungr/UERANSIM) — open-source 5G UE/RAN simulator.
- [Harbor](https://goharbor.io/) — self-hosted container registry.
- [Kubernetes AppArmor](https://kubernetes.io/docs/tutorials/security/apparmor/) and [gosu](https://github.com/tianon/gosu) — background for the AppArmor known issue above.
- [Harbor Helm chart](https://github.com/goharbor/harbor-helm) and its [issue #2263](https://github.com/goharbor/harbor-helm/issues/2263) — background for the stable-secrets change.
- [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts) and [Loki](https://grafana.com/oss/loki/) — observability.
