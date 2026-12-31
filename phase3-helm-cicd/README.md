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