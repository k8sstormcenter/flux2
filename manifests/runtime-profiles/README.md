# Flux runtime profiles (SBoBs)

Runtime behaviour profiles for the six Flux controllers, in the same spirit as
`manifests/policies/`: those constrain what the controllers may reach on the
network, these constrain what they may *do* — which binaries they execute, which
files they open, which peers they talk to.

A profile is a `ContainerProfile` (SBoB — Software Bill of Behaviour) consumed by
[kubescape node-agent](https://github.com/kubescape/node-agent). Bound to a
workload, anything outside the profile raises an alert: an unexpected binary
(R0001), a read of a sensitive path (R0010), egress to an undeclared peer
(R0011).

## Install

```
kubectl apply -k manifests/runtime-profiles
```

Then bind each controller by adding one label to its pod template:

```
kubectl -n flux-system patch deploy source-controller --type merge \
  -p '{"spec":{"template":{"metadata":{"labels":{"kubescape.io/user-defined-profile":"flux-source-controller"}}}}}'
```

Repeat per controller, or apply the whole set with the `bind` component. The
label takes effect when the container starts, so the patch rolls the workload.

If your controllers pull from GitHub, add the upstream egress:

```
components:
  - manifests/runtime-profiles/components/git-upstream
```

That component is opt-in on purpose — see "what is not shipped" below.

**Requires** the `spdx.softwarecomposition.kubescape.io` API from node-agent's
storage component. It is deliberately NOT wired into `manifests/install`, so a
plain `flux install` on a cluster without kubescape does not fail on an unknown
kind.

## Layout, and why it is split

```
base/        execs, opens, capabilities, rulePolicies   — what the image does
network/     ingress, egress                            — who it talks to
components/  git-upstream                               — the one site decision
```

The split is not cosmetic. node-agent's signed-bundle trust policy assigns
different spec fields to different signing classes:

| class | signer | may carry |
|---|---|---|
| `base` | vendor | `execs`, `opens`, `capabilities`, `rulePolicies`, … |
| `admission` | operator | `ingress`, `egress` |
| `overlay` | operator | `execs`, `opens` |

`base/` is determined by the image alone: `source-controller` opens the same
files on every cluster in the world running that tag. It is byte-identical
everywhere, so it can be signed once by whoever builds Flux and verified at
ingest by everyone.

`network/` cannot be. A peer is a fact about *your* cluster. So it ships as a
separate `admission`-class fragment, signed locally if you sign at all. The
files carry the `signature.kubescape.io/fragment-class` label already, so
signing is a step you add, not a restructure.

This is the answer to "we would have to template it, and then we cannot sign
it": **do not template the part you sign.** Only the network needs to vary, and
the network was never in the signable class.

## What is shipped in `network/`, and what is not

Shipped, because they are the same on every Flux install:

| peer | why |
|---|---|
| `kube-apiserver` | every controller reconciles through it |
| `kube-dns` | every controller resolves |
| `source-controller`, `notification-controller` | controllers call each other |
| `kubelet-probes` (`entity: host`) | liveness/readiness are httpGet, so they arrive over the network from the node — which carries no pod identity, so no `podSelector` can ever match them |

Not shipped:

- **The Git/OCI upstream.** A GitHub default is a lie on a cluster syncing from
  GitLab. It is a component you opt into and edit.
- **Anything from the environment it was recorded in.** No metrics backends, no
  test registries, no addresses from the cluster it was captured on.

## Namespace

Both halves assume `flux-system`. For a different namespace, kustomize handles
it in one line — no templating engine required:

```yaml
namespace: my-flux-ns
```

Note this rewrites the profile objects' namespace. Peers declared by
`serviceRefNamespace` (`kube-system/kube-dns`, `default/kubernetes`) are
absolute and stay correct.

## Options that were considered

| option | false positives | install | signable |
|---|---|---|---|
| Static YAML, no split | 0 on a default cluster | `kubectl apply` | yes, but pins the namespace and one forge into a signed artifact |
| Helm chart, fully templated | 0 | `helm install` | **no** — the render differs per cluster, so no signature can be issued ahead of time |
| Helm chart, sign at install | 0 | helm + a key + the signer binary | operator only; nobody attests the image-determined surface |
| **base + admission split (this)** | **0** | `kubectl apply -k` | **yes for `base/`**, operator-signed for `network/` |

The first three trade away either portability or attestation. The split gives up
neither, because it stops pretending the two halves are the same kind of fact.

A note on the middle two: Helm and signing are not incompatible in general —
they are incompatible for a *vendor-issued* signature, because the vendor cannot
know the rendered bytes. Signing after rendering only ever attests the operator,
which is precisely what `admission`-class fragments already express.

## Applying `base/` alone

Don't, unless you mean to. `base/` declares no egress, and an undeclared egress
is an unexpected one: every apiserver call raises R0011. Both halves together
are the quiet configuration. This is why the top-level kustomization lists both
and why `base/` is not the default entry point.

## Provenance

Recorded from Flux running under real reconcile load — Git and OCI sources,
Kustomizations and HelmReleases — then generalised: per-PID and per-reconcile
paths reduced to wildcards, volatile temp files collapsed, the controller's own
binary allowed its arguments while shells stay literal.

Measured with all six bound:

| controller | benign false positives | attack alerts | distinct rules |
|---|---|---|---|
| source-controller | 0 | 42 | 11 |
| kustomize-controller | 0 | 43 | 11 |
| helm-controller | 0 | 41 | 10 |
| notification-controller | 0 | 42 | 11 |
| image-reflector-controller | 0 | 43 | 11 |
| image-automation-controller | 0 | 57 | 11 |

Rules raised under attack: R0001, R0002, R0004, R0005, R0006, R0008, R0010,
R0011, R1004, R1010, R1012.

### Known gap

R0012 (unexpected ingress) has never fired on these controllers in our testing,
while R0011 fires on the same pods in the same window and R0012 fires normally
on other workloads. The `kubelet-probes` ingress entry is therefore correct by
construction but **unverified on Flux specifically** — nothing here exercises it,
because no ingress rule fires at all. Tracked upstream; stated here rather than
implied to be proven.

## What the detection can render into
<img width="1918" height="1123" alt="Screenshot 2026-08-29 at 19 10 33" src="https://github.com/user-attachments/assets/4e041bac-866d-490a-880b-f8700dd69c8d" />

