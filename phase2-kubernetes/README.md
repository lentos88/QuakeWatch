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
kubectl apply -f namespace.yaml                            # namespace/quakewatch created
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

The manifest was generated with a dry-run and then edited: `strategy`, `resources` and `status` removed, `namespace: quakewatch` added.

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

**Access from the browser:**
```bash
kubectl port-forward svc/quakewatch 8081:80       # http://localhost:8081
```
`port-forward` opens a tunnel from a local port to the Service, through the API server.

Manifest: [service.yaml](service.yaml)

---

## Issues & fixes

- **Port 8080 already in use:** `docker ps` showed another container (`proj-web`) mapped to port 8080. I used port 8081 for `port-forward` instead.
- **EXTERNAL-IP not reachable:** Docker Desktop runs the cluster in kind mode, so the LoadBalancer IP (`172.21.0.x`) is on Docker's internal network and can't be reached from Windows. Access is through `kubectl port-forward svc/quakewatch 8081:80`. In a cloud cluster, the LoadBalancer would get a public IP.
- **Standalone Pod vs Deployment Pods:** the Task 1 Pod has the label `run=quakewatch`, so the Service, which selects `app=quakewatch`, does not route traffic to it.
