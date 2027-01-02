# Phase 3: Automation – Package Management, Version Control & CI/CD
## Task 1: Package Management with Helm
The Phase 2 manifests were converted into a Helm chart: [quakewatch-chart](quakewatch-chart/).

- `values.yaml` holds the settings: image, ports, probes, resources, HPA, ConfigMap and CronJob values.
- The image tag comes from `appVersion` in `Chart.yaml`.
- `replicas` is not rendered when autoscaling is enabled, because the HPA manages the number of Pods.
- The namespace is not part of the templates. It is set at install time.
- The Secret contains only a placeholder (`CHANGE_ME`), because the repo is public.

**Check and install** (PowerShell, in `phase3-helm-cicd`):
```bash
helm lint ./quakewatch-chart
helm template quakewatch ./quakewatch-chart
kubectl create ns quakewatch-helm
kubectl config set-context --current --namespace=quakewatch-helm
helm install quakewatch ./quakewatch-chart
kubectl get all            # 2 Pods Running, HPA 2%/50%, healthcheck Completed
kubectl port-forward svc/quakewatch 8082:80                     # http://localhost:8082
```

**Publish the Helm chart to Docker Hub (OCI):**
```bash
helm package ./quakewatch-chart
helm registry login registry-1.docker.io -u yelenazamansky    # access token entered interactively
helm push quakewatch-chart-0.1.0.tgz oci://registry-1.docker.io/yelenazamansky
helm pull --untar oci://registry-1.docker.io/yelenazamansky/quakewatch-chart --version 0.1.0
```
## Task 2: Git and GitHub Actions

The repository already contains the application code (`app/`) and the Dockerfile (`phase1-docker/`) from the previous phases.

**Branching strategy:** `main` is the stable branch. Each change is made on a `feature/*` branch and merged to `main` through a pull request.

Workflows are in [.github/workflows](../.github/workflows/), because GitHub only runs workflows from the repository root.

| Workflow | Runs on | What it does |
|---|---|---|
| [ci.yaml](../.github/workflows/ci.yaml) | push to any branch except `main` | installs and runs pylint, builds the Docker image |
| [cd.yaml](../.github/workflows/cd.yaml) | push to `main` (pull request merge) | builds the image and pushes it to Docker Hub |

- **pylint:** the first run failed, because the default threshold is 10/10 and the course code scored 7.45. I did not change the application code. The job now fails on a score below 7 (`--fail-under=7`) or on any real error (`--fail-on=E`).
- **Image tags:** `latest` and the commit SHA, so each image can be traced to its commit.
- **Credentials:** `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` are stored in GitHub Secrets.

## Task 3: GitOps with ArgoCD

The Helm chart is in a dedicated folder: [quakewatch-chart](quakewatch-chart/).

### ArgoCD Application

[argocd-app.yaml](argocd-app.yaml) points to the chart folder on the `main` branch and deploys it to the `quakewatch-argocd` namespace.

```bash
kubectl apply -f argocd-app.yaml               # application.argoproj.io/quakewatch created
kubectl get applications -n argocd             # quakewatch   Synced   Healthy
kubectl get all -n quakewatch-argocd           # 2 Pods Running
kubectl port-forward svc/argocd-server -n argocd 8081:443    # https://localhost:8081
```

- Automated sync with `prune` and `selfHeal`: the cluster is kept identical to Git.
- A separate namespace is used, because `quakewatch-helm` already contains a release managed by Helm.


### Change in the chart

I changed `minReplicas` from 2 to 3 in `values.yaml` and bumped the chart version to `0.1.1` (also published to Docker Hub).

- After the push to `feature/argocd`, nothing changed in ArgoCD, because the Application follows `main`.
- After the merge to `main`, ArgoCD synced the new commit and a rolling update started.

Before the change (2 Pods):

![Before the change](images/argocd-before.png)

During the sync (new ReplicaSet, the old Pods are still running):

![During the sync](images/argocd-sync.png)

```bash
kubectl get hpa -n quakewatch-argocd     # MINPODS 3, REPLICAS 3
kubectl get pods -n quakewatch-argocd    # 3 Pods Running
```