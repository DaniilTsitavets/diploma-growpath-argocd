# CI/CD of the GrowPath GitOps repository

How the Kubernetes manifests, the Helm chart and the platform configuration in this repository are validated and how Argo CD delivers them to the cluster. This repository is the **CD** side of the project: other repositories open pull requests here, and the cluster applies what is merged.

Markers: **[fact]** confirmed by the files of this repository as of 2026-12-04; **[verify]** the value lives in GitHub settings and cannot be seen from the files; **[gap]** a requirement of the criterion that is not met yet (section 9).

## 1. Scope and tools

- Tools: **GitHub Actions** for validation (`.github/workflows/ci.yml`, `.github/scripts/validate.sh`, `.github/scripts/install-kubeconform.sh`, `.github/dependabot.yml`) and **Argo CD** for delivery (pull model).
- GitHub cannot reach the cluster (the EKS API is private and reachable only through Tailscale), so nothing is pushed into it from CI. Everything inside the cluster comes from `main` of this repository and is applied by Argo CD.
- Content: the unified Helm chart `charts/growpath` (one release per service), values in `apps/`, the platform Applications and values in `platform/`, Argo CD objects in `argocd/` and `bootstrap/`.

## 2. Pipeline diagram

```mermaid
flowchart LR
  A["PR: Bump image (bot) or a change"] --> B["yamllint"]
  A --> C["helm lint --strict + helm template + kubeconform"]
  A --> D["kubeconform of Argo CD and platform manifests"]
  B --> E["ci gate"]
  C --> E
  D --> E
  E --> F["squash-merge to main"]
  F --> G["Argo CD sync: prune, selfHeal"]
  G --> H["migration Job, wave -1"]
  H --> I["Deployment, rolling update"]
  I --> J["readiness probes, Healthy"]
```

Text version:

```
PR -> yamllint, helm lint --strict, helm template + kubeconform (every service x environment), kubeconform (platform) -> ci gate
squash-merge to main -> Argo CD (automated sync, prune, selfHeal) -> migration Job (wave -1) -> Deployment (maxUnavailable 0) -> probes -> Healthy
```

## 3. CI (`ci.yml`) [fact]

Triggers: `pull_request` and `workflow_call`. A new run of the same branch cancels the previous one on a PR. It also runs on every "Bump image" pull request opened by the backend pipeline, so a new image tag is validated before it is merged. The versions of `helm` (v4.3.2), `yamllint` (1.38.0) and `kubeconform` (v0.8.0, the downloaded archive is checked against a SHA-256) are pinned; each job has a 10-minute timeout.

| Job | Check |
|---|---|
| `yaml` | `yamllint` over `apps`, `bootstrap`, `argocd`, `platform`, `.github` and the chart files |
| `chart` | `helm lint --strict` for every test values file in `charts/growpath/ci/`; then `helm template` and `kubeconform -strict` for the test values and for **every service in every environment** (base + common + service values) |
| `manifests` | `kubeconform` over `bootstrap/root-app.yaml`, `argocd/`, `platform/apps`, `platform/karpenter` and `platform/external-secrets`; Kubernetes 1.36.0 schemas plus the CRD catalog |
| `ci` | Final gate with `if: always()`: fails on `failure` or `cancelled`, skipped jobs are fine |

The chart has a `values.schema.json`, so wrong values fail at lint time and not in the cluster. The same checks run locally with `.github/scripts/validate.sh all` (or `yaml`, `chart`, `manifests`).

## 4. CD with Argo CD [fact]

- **App-of-apps.** `bootstrap/` is applied by hand once (`scripts/bootstrap.sh`: Argo CD install plus the root Application). It creates the AppProjects, the `services` ApplicationSet (a matrix of environment x service, one Application per service) and the `platform` Application (Karpenter, AWS Load Balancer Controller, External Secrets, Reloader, Argo CD itself).
- **Automatic sync.** `automated: {prune: true, selfHeal: true}` with an exponential `retry` (up to 5 attempts). Argo CD polls the repository; there is no webhook [verify the polling period]. Karpenter resources are not pruned automatically (a prune would terminate nodes).
- **Order.** Sync waves: Karpenter CRDs, Karpenter, NodePool and EC2NodeClass, Load Balancer Controller, External Secrets, Reloader (waves 10-70 in steps of ten), then the services (wave 10 of the ApplicationSet).
- **Automatic database migrations.** Each service release has a `<service>-migrate` Job (a Sync hook in wave `-1`, `alembic upgrade head`, for commerce then `python -m app.seed`). The Deployment (wave `0`) is not updated until the Job completes; if a migration fails, the sync stops and the old pods keep serving.
- **Zero-downtime rollout.** `RollingUpdate` with `maxUnavailable: 0` and `maxSurge: 1`; `preStop: sleep` and `terminationGracePeriodSeconds` let the load balancer drain a pod; a PodDisruptionBudget `minAvailable: 1` when there are two or more replicas; startup, liveness and readiness probes (`/health/live`, `/health/ready`). A new pod gets no traffic until its probe passes, so "the container has started" is checked automatically; the result is the Healthy status of the Application.
- **Rollback.** `git revert` of the commit that changed the tag or the values, then a merge: Argo CD applies the previous state. Migrations are not rolled back automatically.
- **Manual one-off.** `plant-care-ingestion` is a separate Application without automated sync; the knowledge-base import runs only when Sync is pressed in the UI.
- **Secrets.** External Secrets Operator reads AWS Secrets Manager into Kubernetes Secrets; the repository has none. Reloader restarts pods when a Secret changes (the `last-reloaded-from` annotation is ignored in the diff).
- **Access to AWS.** Pods use EKS Pod Identity; there are no keys in manifests.

## 5. Environments [fact]

| Environment | What it is |
|---|---|
| Validation | The CI jobs render every service for every environment and validate the manifests offline; nothing is applied |
| Production | The one cloud environment: namespace `growpath-services` of the EKS cluster `growpath`. Values of an environment live in `apps/prod/`; the layout (`apps/base`, `apps/<env>/common.yaml`, `apps/<env>/<service>.yaml`) and the matrix of the ApplicationSet make adding `apps/<env>/` and an environment entry enough to add another environment |

There is no separate Dev or Staging environment because the AWS budget is limited.

## 6. Artifacts

| Artifact | Created by | Stored in | Version |
|---|---|---|---|
| Image tag in `apps/prod/<service>*.yaml` | the backend pipeline (PR by the GitHub App `growpath-ci`) | Git | first 12 chars of the commit SHA |
| Helm chart `charts/growpath` | developers | Git (`version` in `Chart.yaml`) | commit |
| Rendered manifests | Argo CD at sync time (not stored) | the cluster | commit of `main` |

## 7. Security [fact]

- No secrets in the repository; secrets come from AWS Secrets Manager through External Secrets. AWS access of pods is by Pod Identity, with no keys.
- Workflows use `permissions: contents: read`; the actions are pinned by commit SHA; `kubeconform` is pinned and verified by SHA-256; Dependabot updates the actions weekly with a 7-day cooldown.
- AppProjects restrict sources, destinations and the allowed resource kinds (`argocd/*-project.yaml`); the services project can only create the namespace-scoped kinds the chart needs.
- Pod security in the chart: non-root, `readOnlyRootFilesystem`, `drop: [ALL]`, `seccompProfile: RuntimeDefault`.
- `main` is protected: a direct push was rejected by GitHub (GH006); changes go through a pull request, squash-merged [verify the required checks and the review rule].
- There is no policy or vulnerability scan of the manifests and images (`trivy`, `kube-linter`, `kyverno` or similar): [gap].

## 8. Mapping to the criterion

| Requirement | Where it is implemented | How to check |
|---|---|---|
| Pipeline diagram | section 2 | this file |
| Tool description | section 1 | |
| What is automated and why | sections 3-4 | |
| List of artifacts | section 6 | |
| Environments | section 5 | |
| CI: code checks (lint, formatting) | `yamllint`, `helm lint --strict` | Actions > CI > `yaml`, `chart` |
| CI: build | `helm template` renders every service in every environment | job `chart` |
| CI: tests | schema validation with `kubeconform -strict` and `values.schema.json`; there are no unit tests of the chart (a decision recorded in `CLAUDE.md`) | jobs `chart`, `manifests` |
| CD (at least one type) | Kubernetes: Argo CD automatic sync from `main` | Argo CD UI; `argocd/` |
| Automatic triggers | `pull_request`; sync starts on every merge | Actions tab; Argo CD |
| Dependency cache | none: the jobs install small pinned tools [gap, low impact] | |
| Artifacts | image tags and chart in Git | |
| Fails on errors | every step stops the job; the `ci` gate fails on `failure` | a PR with an invalid manifest |
| Logs and reports | `kubeconform -summary` lists resources valid, invalid and skipped | any `chart` job |
| Deployment cancelled when checks fail | a failed CI blocks the merge [verify the required check]; a failed migration Job stops the sync | |
| Check that the container started | readiness probes, rolling update with `maxUnavailable: 0`, Healthy status | Argo CD application page |
| Secrets outside the code | section 7 | `grep` over the repository |
| Static security analysis | **[gap]** | section 9 |
| No manual deployment | deployment is automatic after a merge | |
| Pipeline documentation | this file, `README.md`, `CLAUDE.md` | |

Directions of the maximum covered by this repository: **Advanced CD** (automatic database migrations in CD, zero-downtime rollout, rollback by `git revert`), **containers and orchestration** (Kubernetes Deployments, Services, Ingress, Jobs, PodDisruptionBudgets; automatic deployment through Argo CD) and automatic image tagging by commit SHA (done by the backend pipeline). Blue/green and canary are not implemented.

## 9. Known gaps [gap]

1. **Static security analysis** (required by the minimum): no `trivy`, `kube-linter`, `kyverno`, Sonar or similar step on the manifests.
2. **Branch rules**: confirm the required `ci` check and the review rule in Settings > Branches [verify].
3. **README** of this repository still says that there are no manifests and names the old values path `apps/values/<service>.yaml`; the current layout is `apps/<env>/<service>.yaml`.
4. No notifications about pipeline or sync status (Argo CD notifications are switched off) and no separate Dev or Staging environment.
5. No post-deployment smoke test beyond the probes and the Healthy status.

## 10. Evidence for the reviewer

| What to show | Where to find it |
|---|---|
| A successful CI on a pull request | Actions > CI > a green run (jobs `yaml`, `chart`, `manifests`) |
| A failed run | a PR with a deliberately invalid manifest, or an earlier red run |
| A bump pull request by the bot with checks | pull requests titled `Bump <service> image to <tag>` |
| Argo CD: Synced and Healthy, the migration Job | a screenshot of the Argo CD UI (reachable only through Tailscale) |
| Pipeline files and history | `.github/` and the commit history |
