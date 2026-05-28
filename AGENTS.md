# AGENTS.md

## Stack

Plain Kubernetes YAML manifests (no Kustomize, Helm, or task runner).  
Backend image: `lucascuevas93/devops-portfolio:latest` (Flask on port 5000).  
Database: `postgres:16-alpine`.

## Apply order (namespace must exist first)

```sh
kubectl apply -f manifests/base/      # namespace
kubectl apply -f manifests/db/        # secret -> pvc -> deployment -> service
kubectl apply -f manifests/backend/   # configmap -> deployment -> service
```

Deployment order within `db/` and `backend/` matters because of the init container (busybox `nc -z postgres-service 5432`).

## Key conventions

- **ClusterIP only** — no Ingress, LoadBalancer, or NodePort. Backend is internal-only.
- **Secrets** are committed as plain base64 (not production-safe, but the repo ships them this way).
- **Comments** in YAML are in Spanish.
- **RollingUpdate**: `maxUnavailable: 0, maxSurge: 1` (zero-downtime).
- **ImagePullPolicy**: `IfNotPresent`.
- **Init container** (`busybox` + `nc`) blocks backend until Postgres is reachable.
- **Probes**: Backend uses HTTP `/health` on 5000; Postgres uses `pg_isready -U postgres`.
- **PVC**: `ReadWriteOnce`, 1Gi.
- No ResourceQuota, NetworkPolicy, or HPA configured.
- `manifests/frontend/` and `scripts/` are empty placeholders.
