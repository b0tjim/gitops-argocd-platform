# How this project was built, and why

A step-by-step walkthrough of the decisions behind `gitops-argocd-platform`,
in the order the [ROADMAP](ROADMAP.md) built it. The goal is that every file in
this repo can be explained in an interview: what it does, why it exists, and
what the alternative would have been.

## The big picture

The earlier projects each answered one question:

- [bakery-orders-api](https://github.com/b0tjim/bakery-orders-api): *what is the app?*
- [k8s-observability-lab](https://github.com/b0tjim/k8s-observability-lab): *how does it run on Kubernetes, and how do you watch it?*

This repo answers the next one: **how do changes get into the cluster?**
The answer is GitOps. Nobody runs `kubectl apply` or `helm install` against
the cluster by hand. Instead:

1. The desired state of the cluster lives in this git repo.
2. ArgoCD, running inside the cluster, keeps comparing the cluster to git.
3. When they differ, ArgoCD shows it as **OutOfSync** and (where allowed)
   fixes it by applying what git says.

So a deploy is a merged pull request, a rollback is `git revert`, and the git
log is the audit trail of who changed what in which environment.

| Choice | Why |
|---|---|
| ArgoCD | The most widely used GitOps tool; it has a UI that makes "is the cluster matching git?" visible |
| App-of-apps | One Application to apply by hand; everything else is added by committing a file |
| Kustomize overlays for dev/prod | The same base, with small, readable per-environment differences |
| Sealed Secrets | Lets the DB password live in git *encrypted*, so git really is the whole source of truth |
| kind | Free, local, and runs inside GitHub Actions, so CI can test the real thing |

```
bootstrap/   applied once by hand: ArgoCD itself, the project, the root app
apps/        one ArgoCD Application per component (the root app syncs this folder)
platform/    notes on the shared add-ons (sealed-secrets, monitoring)
workloads/   the bakery-orders-api Kustomize base and dev/prod overlays
```

---

## Step 1: Repo scaffolding

**What:** README stub, MIT `LICENSE`, `.gitignore`, `.editorconfig`.

**Why:** same starting point as every other repo in the portfolio. The
`.gitignore` matters more here than usual: it ignores `.env` (real DB
credentials), `*.unsealed.yaml`, and the `charts/` folders Kustomize downloads
(except the vendored app chart), so none of them can be committed by accident.

## Step 2: Directory layout

**What:** `bootstrap/`, `apps/`, `platform/`, `workloads/`, each with a short
README.

**Why:** in a GitOps repo, *where a file lives decides who applies it*.
Splitting by role makes that obvious:

- `bootstrap/` is the chicken-and-egg part. ArgoCD can't install itself, so a
  person applies this once.
- `apps/` holds only ArgoCD `Application` objects, small pointers that say
  "deploy *this* path or chart into *that* namespace".
- `workloads/` holds the actual Kubernetes manifests for our own app.

## Step 3: kind cluster and Makefile (`kind/cluster.yaml`, `Makefile`)

**What:** a one-node cluster named `bakery-gitops`, with `make cluster-up`
and `make cluster-down`.

**Why one node and no port mappings:** a laptop or CI runner has limited RAM,
and every UI here (ArgoCD, Grafana, the API) is reached with
`kubectl port-forward`, which needs no extra cluster config.

**Why a Makefile:** the README, your laptop and CI all run the *same*
commands (`make argocd-install`, `make root-app`), so they can't drift apart.
`make help` lists the targets from their `##` comments.

## Step 4: Installing a pinned ArgoCD (`bootstrap/argocd/`)

**What:** a Kustomization that pulls ArgoCD's official `install.yaml` for a
fixed version (`v3.5.8`) and puts it in the `argocd` namespace.

**Why pin the version:** pointing at `stable` means the same commit could
install a different ArgoCD next week. A pinned URL makes the install
repeatable, and upgrading becomes a reviewed one-line change.

**Why Kustomize and not Helm for ArgoCD itself:** the upstream manifest is
the officially supported install, and Kustomize lets us patch it (step 13)
without forking it.

## Step 5: `argocd-install` and `argocd-password` targets

**What:** `make argocd-install` applies the bootstrap, waits for
`argocd-server` to roll out, then applies the project. `make argocd-password`
prints the generated admin password.

**Why `--server-side --force-conflicts`:** ArgoCD's CRDs are larger than the
256 KiB annotation that client-side `kubectl apply` stores. Server-side apply
doesn't store that annotation, so the install works.

**Why wait:** applying the AppProject before ArgoCD's CRDs are ready would
fail. `rollout status` is the simplest way to wait.

## Step 6: The `bakery` AppProject (`bootstrap/projects/bakery.yaml`)

**What:** an ArgoCD project that every Application belongs to.

**Why:** the default project allows anything from anywhere. This one lists the
four allowed sources (this repo, the observability lab, the sealed-secrets
repo, the Prometheus chart repo) and the five allowed namespaces. A typo in an
Application can't deploy a random repo, or land in the wrong namespace.

**The honest trade-off:** `clusterResourceWhitelist` allows all
cluster-scoped kinds, because the add-on charts install CRDs, ClusterRoles and
webhooks. The namespace list is the real guard rail; a stricter setup would
list exactly which cluster kinds each chart needs.

## Step 7: The root app-of-apps (`bootstrap/root-app.yaml`)

**What:** one Application, named `root`, that syncs every `*.yaml` in `apps/`.

**Why app-of-apps:** without it, every component would need its own
`kubectl apply`. With it, you apply `root` once (`make root-app`), and from
then on adding a component is just adding a file to `apps/` and merging.

**`prune: true`:** deleting a file from `apps/` removes that component from
the cluster. Git stays the full description of what runs.

**`selfHeal: true`:** if someone edits an Application by hand, ArgoCD puts it
back the way git says.

## Step 8: Sealed Secrets controller (`apps/sealed-secrets.yaml`)

**What:** the Sealed Secrets controller, installed from its Helm chart into
`kube-system`.

**Why:** GitOps means "everything is in git", but a plain Kubernetes Secret is
only base64, not encrypted. Sealed Secrets fixes that: you encrypt a Secret
with the controller's *public* key, commit the result (a `SealedSecret`), and
only the controller (which holds the private key) can turn it back into a
real Secret inside the cluster.

**`fullnameOverride: sealed-secrets-controller`:** that is the name the
`kubeseal` CLI looks for by default, so no extra flags are needed.

**A real-world fix (later, commit `139623d`):** the chart was first installed
from `bitnami-labs.github.io/sealed-secrets`, which started returning 404. The
Application now installs the chart straight from the project's git repo at a
pinned tag (`helm-v2.17.2`). The end-to-end CI job (step 18) is what caught
this.

## Step 9: kube-prometheus-stack (`apps/kube-prometheus-stack.yaml`)

**What:** Prometheus and Grafana, at the same pinned chart version and with
the same slim values as the observability lab.

**Why inline the values (`valuesObject`) instead of pointing at the lab's
values file:** it keeps the Application to a single source. Multi-source
Applications work but are harder to read and debug.

**The values, briefly:**

- `*SelectorNilUsesHelmValues: false`: Prometheus picks up ServiceMonitors and
  rules from *any* release, including our app's.
- `sidecar.dashboards.searchNamespaces: ALL`: Grafana loads the app's
  dashboard ConfigMap from `bakery-dev`/`bakery-prod`.
- Alertmanager and the kind control-plane scrapers are off to save memory and
  avoid targets that are always down on kind.
- `adminPassword: admin` is a local-only placeholder and is commented as such.

**`ServerSideApply=true`:** the same CRD-size problem as step 5, solved the
same way.

## Step 10: The workload base (`workloads/bakery-orders-api/base`)

**What:** a Kustomization that renders the app's Helm chart via `helmCharts`.

**Why a vendored copy of the chart:** the chart lives in the observability
lab and isn't published to a Helm repository, and Kustomize's `helmCharts`
can only render a chart that's local or in a Helm repo. So the chart is copied
into `base/charts/`, and the comment records which lab commit it came from
(`0594355`). Publishing the chart to GHCR as an OCI artifact would remove the
copy; that's the production answer.

**Why Helm *inside* Kustomize:** Helm is good at templating a whole app;
Kustomize is good at small, explicit per-environment patches. This gets both:
the base renders the chart once, and the overlays patch the output.

**Values set here:** ServiceMonitor and PrometheusRule on, because
kube-prometheus-stack (step 9) provides their CRDs.

## Step 11: Dev overlay (`overlays/dev`)

**What:** `bakery-dev` namespace, one replica, debug logging.

**How debug logging works:** the image runs the `uvicorn` CLI, which reads
`UVICORN_*` environment variables as flags. A JSON patch appends
`UVICORN_LOG_LEVEL=debug` to the container's env, with no app code change.

**Why patches instead of changing chart values:** the overlay shows exactly
what is different about dev in a few lines, which is the point of Kustomize.

## Step 12: Prod overlay (`overlays/prod`)

**What:** `bakery-prod` namespace, two replicas, explicit requests/limits,
and a PodDisruptionBudget.

**Why two replicas plus a PDB:** with `minAvailable: 1`, a node drain or
cluster upgrade can't take down both pods at once. On one kind node this is a
demonstration, but it's the habit that matters in a real cluster.

**Requests vs limits:** requests (200m CPU / 256Mi) are what the scheduler
reserves; limits (500m / 512Mi) are the ceiling before throttling (CPU) or
an OOM kill (memory).

## Step 13: Dev and prod Applications (`apps/bakery-orders-api-*.yaml`)

**What:** one Application per environment, both tracking `main`.

**The key difference:**

| | dev | prod |
|---|---|---|
| Sync | automated, prune, self-heal | manual |
| Effect | merges to `main` roll out by themselves | ArgoCD shows OutOfSync; a person clicks Sync |

That gives fast feedback in dev and a deliberate human step for prod.

**The retry block on dev:** on a fresh cluster, the dev app can sync before
kube-prometheus-stack has installed the ServiceMonitor CRD. Instead of staying
Failed, it retries with backoff until the CRD exists.

**Enabling Helm in ArgoCD:** ArgoCD runs `kustomize build`, which ignores
`helmCharts` unless it gets `--enable-helm`. `bootstrap/argocd/argocd-cm-patch.yaml`
sets `kustomize.buildOptions: --enable-helm` in the `argocd-cm` ConfigMap.

## Step 14: Sealing the DB secret (`scripts/seal-db-secret.sh`, `.env.example`)

**What:** a script that reads credentials from `.env`, builds the same Secret
the chart would, encrypts it with `kubeseal` for one namespace and writes only
the SealedSecret into that overlay.

**Choices worth explaining:**

- **The plain Secret never touches disk.** It's built in a heredoc and piped
  straight into `kubeseal`.
- **Sealed per namespace.** A SealedSecret for `bakery-dev` can't be
  decrypted in `bakery-prod`, so a leaked dev file can't unlock prod.
- **`set -euo pipefail` and `:?` checks:** the script stops on the first error
  or missing variable instead of writing a half-empty secret.
- **JSON-quoting values:** passwords with `"` or `\` still produce valid YAML.
- **Removing `creationTimestamp: null`:** `kubeseal` emits it, but the
  SealedSecret schema rejects it, so the script strips it with `sed`.
- **`SEALED_SECRETS_CERT`:** lets you seal offline with a saved public cert,
  without talking to the cluster.

`.env.example` holds placeholders only; `.env` is git-ignored.

## Step 15: Wiring the sealed secret into the overlays

**What:** each overlay adds its `postgresql-sealedsecret.yaml` and *deletes*
the chart's plain Secret with a `$patch: delete`.

**Why delete it:** otherwise ArgoCD would apply the chart's placeholder Secret
*and* the controller would create one from the SealedSecret, with the same
name, and they would fight. Now only the sealed version exists in git.

**Honest note:** the committed SealedSecrets were sealed with a throwaway key
that no running cluster has. Someone running this locally re-seals with their
own cluster (`scripts/seal-db-secret.sh dev`). CI works around it (step 18).

## Step 16: CI: yamllint and `kustomize build`

**What:** two jobs on every push: `yamllint --strict` and
`kustomize build --enable-helm` for the ArgoCD bootstrap and both overlays.

**Why:** most GitOps mistakes are "the YAML doesn't render". Catching that in
CI means a broken overlay never reaches `main`, where ArgoCD would try to sync it.

**A fix along the way (commit `40a12b2`):** the runner's default Helm 4
dropped a flag that Kustomize 5.4 calls (`helm version -c`). CI now pins Helm
3 with `azure/setup-helm`, with a comment explaining why.

## Step 17: CI: kubeconform

**What:** the rendered output, the `apps/` Applications and the project are
validated against Kubernetes JSON schemas, plus CRD schemas from the
community CRDs-catalog for Application, AppProject, SealedSecret,
ServiceMonitor and so on.

**Why:** `kustomize build` only proves the YAML is *well-formed*. kubeconform
proves it's *valid Kubernetes*: right field names, right types, no typos like
`replica:`. `-strict` also rejects unknown fields.

**Why skip CustomResourceDefinition:** the CRD objects themselves (from the
ArgoCD install) have no published schema to check against.

## Step 18: CI: real end-to-end deploy on kind

**What:** on pushes to `main`, CI creates a kind cluster, installs ArgoCD,
applies the root app, and waits until `bakery-orders-api-dev` is **Synced**
and its Deployment has rolled out.

**Why only on `main`:** ArgoCD in the cluster pulls from `main` on GitHub, not
from the CI checkout. Running it on another branch would test `main`, not the
change.

**Two workarounds, both commented in the workflow:**

1. **The image.** No `0.1.0` image is on GHCR yet (the app's tag push is
   pending), so CI builds the app from its repo and loads it into kind under
   the tag the overlay expects.
2. **The secret.** The committed SealedSecret can't be decrypted by the fresh
   controller, so CI creates the plain DB Secret itself, with a CI-only
   password. The app still proves it can start and connect.

**The failure step (commit `556a392`):** when the job fails it prints every
Application's conditions, the dev app's full status, and pod descriptions.
This is how the sealed-secrets 404 (step 8) was diagnosed without a local
cluster.

## Step 19: Dependabot and pinned actions

**What:** every action is pinned to a full commit SHA (with the version in a
comment), and Dependabot opens weekly PRs to bump them.

**Why SHAs instead of `@v4`:** a tag can be moved to point at different code;
a commit SHA can't. That protects CI from a compromised action, and
Dependabot keeps the pins from going stale.

## Step 20: Promotion guide (`docs/promotion.md`)

**What:** how a new image tag moves from dev to prod.

**The flow:** release the app (tag in bakery-orders-api, CI publishes the
image) → PR that bumps `newTag` in the dev overlay → dev auto-syncs → check it
→ a *second* PR for prod → someone syncs prod.

**Why the tag is pinned in each overlay (`images: newTag`):** "which version
runs in prod?" is answered by reading one line in git. Using `latest` would
make that impossible.

**Why rollback is `git revert`, not `argocd app rollback`:** on dev,
self-heal would undo a manual rollback; on prod, it would leave the cluster
different from git. Reverting the commit keeps git as the source of truth.

## Step 21: README

**What:** a Mermaid architecture diagram, a "what this demonstrates" list, a
quick start and the CI badge.

**Why the diagram matters:** in an interview, the flow (git → ArgoCD → root
app → child apps → namespaces) is easier to explain from one picture than from
YAML.

## Step 22: Polish and `v0.1.0`

**What:** README tidy-up. Pushing tags is denied from the automation sandbox,
so the tag is left to push by hand:

```bash
git tag -a v0.1.0 -m "v0.1.0" && git push origin v0.1.0
```

---

## Things deliberately left out (and what to say if asked)

| Left out | Why | Production answer |
|---|---|---|
| Image Updater / automatic promotion | Manual PRs are easier to explain and review | Argo CD Image Updater or Renovate opening the bump PRs |
| ApplicationSets | Two environments don't need a generator | An ApplicationSet with a list/git generator once there are many envs or clusters |
| Multiple clusters | One kind node is free | Register prod as a separate cluster in ArgoCD; dev and prod never share a cluster |
| SSO and RBAC for ArgoCD | Local admin password is enough on kind | SSO (OIDC) plus ArgoCD RBAC so only some people can sync prod |
| Backing up the sealing key | Throwaway cluster | Back up the controller's private key; losing it means re-sealing every secret |
| External Secrets / Key Vault | No cloud account | External Secrets Operator reading from Azure Key Vault (see azure-terraform-platform) |
| Published Helm chart | Vendored copy is simpler | Push the chart to GHCR as an OCI artifact and reference it by version |
| Managed database | Lab must be self-contained | In-cluster PostgreSQL off; point `DATABASE_URL` at Azure Database for PostgreSQL |

## Likely interview questions

**"What is GitOps, in one sentence?"** The cluster's desired state lives in
git, and an agent in the cluster keeps the cluster matching it, so changes
happen through pull requests instead of `kubectl`.

**"Push vs pull deployment?"** In push-based CD, the CI pipeline holds cluster
credentials and runs `kubectl apply`. In pull-based GitOps, ArgoCD inside the
cluster pulls from git, so CI never needs cluster credentials, and drift is
detected continuously, not just at deploy time.

**"What happens if someone runs `kubectl scale` in dev?"** Self-heal notices
the drift and scales it back to what the overlay says. In prod, ArgoCD shows
OutOfSync but doesn't change anything until someone syncs.

**"Why app-of-apps?"** One manual apply bootstraps everything. After that,
adding, changing or removing a component is a commit to `apps/`.

**"How do you keep secrets in git safely?"** Sealed Secrets: encrypt with the
controller's public key, commit the SealedSecret, and only the controller can
decrypt it, and only in the namespace it was sealed for. The risk to manage is
the controller's private key: back it up, and rotate it if it leaks.

**"How does a release get to prod?"** Tag the app → CI publishes the image →
PR bumps the dev tag → dev auto-syncs → verify → PR bumps the prod tag →
someone syncs prod. Rollback is reverting the PR.

**"Why Helm and Kustomize together?"** The chart already describes the app
well; Kustomize adds small per-environment patches on top without forking the
chart or maintaining two values files full of copied settings.

**"Does CI really deploy it?"** Yes, on `main`: kind cluster, real ArgoCD,
root app applied, and the job waits until the dev Application is Synced and
its pods are ready.
