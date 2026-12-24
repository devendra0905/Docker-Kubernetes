# DockerKubernetes

Docker and Kubernetes practice repository covering container commands, Docker Compose, Pod/manifest YAML files, definitions, and lab notes under `devendra0905`.

## Repository Structure

- **`.github/workflows/`** — Centralized CI/CD workflows (`central-gh-pages.yaml`, `lint.yaml`, `security-scan.yaml`)
- **`Docker-project/`** — Docker & Compose labs
  - `docker-and-compose-commands.md` — Everyday Docker and Docker Compose commands reference
  - `nginx-redis-docker-compose...` — Multi-container Nginx and Redis Compose setup
- **`Kubernetes-project/`** — Kubernetes manifest files and CLI references
  - `namespace.yaml`, `configmap.yaml`, `secret.yaml` — Core cluster config manifests
  - `pod.yaml`, `deployment.yaml`, `service.yaml`, `nginx-app.yaml` — Workload and networking manifests
  - `k8s-1pod-2container.yaml`, `k8s-2pod-2container.yaml` — Multi-container pod labs
  - `kubernetes-commands.txt` — Important `kubectl` commands reference
- **`README.md`** — Project overview and documentation
- **`releasenotes.md`** — Release notes and update history

## Branch Strategy

- `master` — protected production/main branch
- `release` — working branch for changes and Pull Requests
- `gh-pages` — auto-generated release notes site

## Quick Start

```bash
kubectl apply -f Kubernetes-project/namespace.yaml
kubectl apply -f Kubernetes-project/deployment.yaml
```

---

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
