# Phase 2: Orchestration – Kubernetes Basics & Advanced
## Cluster Setup

Docker Desktop built-in Kubernetes (v1.34.3), a single node `desktop-control-plane` running in kind mode.
All `kubectl` commands run from PowerShell, inside this folder:
`cd \\wsl.localhost\Ubuntu\home\yelena\QuakeWatch\phase2-kubernetes`

```bash
kubectl config current-context   # docker-desktop
kubectl get nodes                # STATUS: Ready
```

### Namespace

A separate namespace isolates the project from the other course exercises.
The manifest was generated with `--dry-run=client -o yaml`, which prints the YAML without creating anything in the cluster. The empty `spec: {}` and `status: {}` lines were then removed.

```bash
kubectl create ns quakewatch --dry-run=client -o yaml > namespace.yaml
kubectl apply -f namespace.yaml                    # namespace/quakewatch created
kubectl config set-context --current --namespace=quakewatch
kubectl config view --minify | Select-String namespace        # namespace: quakewatch
```

Manifest: [namespace.yaml](namespace.yaml)

---

## Task 1: Deploy the application as a Pod

Image from Phase 1: `yelenazamansky/quakewatch:1.0.0`. Flask listens on port 5000.

```bash
kubectl run quakewatch --image=yelenazamansky/quakewatch:1.0.0 --port=5000
kubectl get pods                                  # quakewatch  1/1  Running
kubectl port-forward pod/quakewatch 5000:5000     # http://localhost:5000 opens the app
```

A standalone Pod has no controller, so if it is deleted, nothing recreates it. Task 2 solves this with a Deployment.

---

## Task 2: Deployment, ReplicaSet and Service

### Deployment and ReplicaSet

The dry-run printed the YAML to the screen. I wrote `deployment.yaml` in VS Code based on it, and later added probes, ConfigMap/Secret env and resources.

```bash
kubectl create deployment quakewatch --image=yelenazamansky/quakewatch:1.0.0 --port=5000 --replicas=2 --dry-run=client -o yaml
kubectl apply -f deployment.yaml                  # deployment.apps/quakewatch created
kubectl get deployment,replicaset,pods
```

- Deployment `quakewatch`: 2/2 ready
- ReplicaSet `quakewatch-58c5fc9b7b`: created automatically by the Deployment
- 2 Pods: `quakewatch-58c5fc9b7b-xxxxx`

The Deployment manages the ReplicaSet, and the ReplicaSet keeps the desired number of Pods running. The Pods belong to the ReplicaSet because `selector.matchLabels` matches the Pod template label `app: quakewatch`.

**Self-healing test:**
```bash
kubectl delete pod quakewatch-58c5fc9b7b-6v7n7
kubectl get pods            # new Pod quakewatch-58c5fc9b7b-5bqsz created automatically
```

Manifest: [deployment.yaml](deployment.yaml)

### Service

The Service gives the Pods one stable address and routes traffic to the Pods selected by `app: quakewatch`.
- `port: 80` is the Service port inside the cluster.
- `targetPort: 5000` is the Flask port in the container.

```bash
kubectl expose deploy/quakewatch --type LoadBalancer --port 80 --target-port 5000
kubectl get svc        # quakewatch  LoadBalancer  10.96.162.70  172.21.0.x  80:31359/TCP
```

The manifest was then exported and applied declaratively:
```bash
kubectl expose deployment quakewatch --type=LoadBalancer --port=80 --target-port=5000 --dry-run=client -o yaml > service.yaml
kubectl apply -f service.yaml     # configured (warning: missing last-applied-configuration, patched automatically)
kubectl apply -f service.yaml     # unchanged
```
Then edited in VS Code (`status` removed, `namespace` added) and applied again.

**Access from the browser:**
```bash
kubectl port-forward svc/quakewatch 8081:80       # http://localhost:8081
```
`port-forward` opens a tunnel from a local port to the Service, through the API server.

Manifest: [service.yaml](service.yaml)

---

## Task 3: Advanced Kubernetes Concepts

### Liveness and Readiness Probes

Added to [deployment.yaml](deployment.yaml), under the container. Both endpoints were checked first:

```bash
curl.exe -i http://localhost:8081/ping      # 200 OK, pong
curl.exe -i http://localhost:8081/health    # 200 OK, {"status": "ok"}
```

| Probe | Endpoint | If it fails |
|---|---|---|
| Liveness | `/ping`, delay 15s | The container is restarted |
| Readiness | `/health`, delay 5s | The Pod is removed from the Service endpoints |

- `/telaviv-earthquakes` is not used for probes, because it depends on the external USGS API.
- Rolling update after `apply`: the new Pod showed `0/1 Running` until readiness passed. Only then was the old Pod removed, so there was no downtime.

```bash
kubectl describe pod <pod-name> | Select-String -Pattern "Liveness|Readiness"
```
### CronJob: health check from inside the cluster

[cronjob.yaml](cronjob.yaml) runs every minute. A small Pod (`curlimages/curl`) calls the Service by its name:

```
curl -sSf http://quakewatch/health
```

- `quakewatch` is the Service name, resolved by the cluster's internal DNS. Port 80 is the HTTP default.
- `-f` makes curl fail on HTTP errors, so the Job is marked as failed. `-sS` hides the progress bar but still shows errors.
- Structure: CronJob (schedule) → Job (one run) → Pod (runs curl).

Manual test of the same check before writing the CronJob:
```bash
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never -- curl -f http://quakewatch/health
```

Verify:
```bash
kubectl get cronjob,jobs,pods
kubectl logs pod/<healthcheck-pod>       # {"message": "Application is healthy", "status": "ok"}
```

**Failure test:** `kubectl scale deployment quakewatch --replicas=0`
- Jobs failed, and the healthcheck Pods went to `CrashLoopBackOff` (`restartPolicy: OnFailure` retries).
- The log showed `curl: (7) Failed to connect to quakewatch:80`. DNS worked, but the Service had no endpoints.
- After `--replicas=2`, the next runs were `Completed` again.

---
## ConfigMap and Secret

Both manifests were written in VS Code, based on the class examples. The Secret value is base64 of `CHANGE_ME`.

[configmap.yaml](configmap.yaml) holds `APP_ENV=production` and `LOG_LEVEL=info`. [secret.yaml](secret.yaml) holds `API_KEY` with a placeholder value, because the repo is public.

```bash
kubectl apply -f configmap.yaml       # configmap/quakewatch-config created
kubectl apply -f secret.yaml          # secret/quakewatch-secret created
kubectl get configmap,secret
```

Connected in [deployment.yaml](deployment.yaml): `envFrom` + `configMapRef` for the ConfigMap, and `env` + `secretKeyRef` for the Secret.

```bash
kubectl exec deployment/quakewatch -- printenv APP_ENV LOG_LEVEL API_KEY
# production / info / CHANGE_ME
```

- A Secret is base64-encoded, not encrypted. Inside the container the value is plain text. Access is controlled with RBAC.
- The current app does not read these variables, because its settings are in the code. The manifests show how configuration is injected without rebuilding the image.

---
## HPA (Horizontal Pod Autoscaler)

[hpa.yaml](hpa.yaml) scales the Deployment between 2 and 5 Pods, targeting 50% average CPU.

**Requirements:**
1. `resources.requests` in [deployment.yaml](deployment.yaml) (CPU 100m, memory 128Mi). HPA calculates utilization relative to requests. Limits: CPU 500m, memory 256Mi. The values are based on `kubectl top pods` (about 2m CPU and 116Mi memory).
2. `metrics-server`, installed cluster-wide in `kube-system`:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json --patch-file=metrics-server-patch.json
kubectl top pods
```

```bash
kubectl apply -f hpa.yaml
kubectl get hpa          # cpu: 2%/50%, REPLICAS 2
```
**Load test:** a temporary Pod sends requests to the Service in a loop:
```powershell
kubectl run load-generator --image=busybox --rm -it --restart=Never -- /bin/sh -c "while true; do wget -q -O /dev/null http://quakewatch/health; done"
kubectl get hpa -w        # second window
kubectl top pods          # third window
```

| Stage | CPU (of request) | Replicas |
|---|---|---|
| Idle | 2% | 2 |
| Load starts | 194% | 2 → 4 → 5 (max) |
| Under load, 5 Pods | ~45–85% | 5 |
| Load stopped (Ctrl+C) | 2% | 5 → 2 after ~5 minutes |

- HPA only changes `replicas`. All 5 Pods kept the same ReplicaSet hash, because the template did not change.
- Scale-up is limited (at most double per step), so 2 → 4 → 5 and not straight to 8.
- At `maxReplicas` the CPU stayed above target. In production this would be an alert to raise `max`, add nodes, or optimize the app.
- Scale-down waits about 5 minutes (stabilization window), so the Pod count doesn't swing up and down with short traffic spikes.
---

## Issues & fixes

- **Port 8080 already in use:** `docker ps` showed another container (`proj-web`) mapped to port 8080. I used port 8081 for `port-forward` instead.
- **EXTERNAL-IP not reachable:** Docker Desktop runs the cluster in kind mode, so the LoadBalancer IP (`172.21.0.x`) is on Docker's internal network and can't be reached from Windows. Access is through `kubectl port-forward svc/quakewatch 8081:80`. In a cloud cluster, the LoadBalancer would get a public IP.
- **Standalone Pod vs Deployment Pods:** the Task 1 Pod has the label `run=quakewatch`, so the Service, which selects `app=quakewatch`, does not route traffic to it.
- **`metrics-server` stuck at `0/1`, and `kubectl top` returned `Metrics API not available`:** the logs showed `x509: cannot validate certificate ... doesn't contain any IP SANs`. The Docker Desktop kubelet uses a self-signed certificate. Fixed by adding `--kubelet-insecure-tls` with [metrics-server-patch.json](metrics-server-patch.json). This is fine for a local cluster, not for production.
- **`kubectl edit` change was not saved:** I applied the same change with `kubectl patch` and a patch file instead.
- **`unknown field ... envFrom[0].configmap`:** the field name is case-sensitive. The correct name is `configMapRef`.
- **`cronjob.yaml` showed `unchanged` after editing:** the change had already been applied. Jobs created before an `apply` still use the old version.

## Deploy from scratch

```bash
kubectl apply -f namespace.yaml
kubectl config set-context --current --namespace=quakewatch
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json --patch-file=metrics-server-patch.json
kubectl apply -f configmap.yaml -f secret.yaml
kubectl apply -f deployment.yaml -f service.yaml
kubectl apply -f hpa.yaml -f cronjob.yaml
kubectl get all
kubectl port-forward svc/quakewatch 8081:80     # http://localhost:8081
```

ConfigMap and Secret are applied before the Deployment because the containers read them at startup.

**Cleanup:** the Task 1 Pod was removed after testing with `kubectl delete pod quakewatch`.