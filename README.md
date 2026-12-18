<<<<<<< HEAD
# hospital-app manifests (single source of truth)

Argo CD watches this repo. Whatever is on `main` is what runs in the cluster.
Database, backend and frontend each have their own self-contained folder and their own Argo CD app.

```
database/    statefulset.yaml  service.yaml  kustomization.yaml  secret.example.yaml
backend/     deployment.yaml  service.yaml  ingress.yaml  kustomization.yaml  secret.example.yaml
frontend/    deployment.yaml  service.yaml  ingress.yaml  kustomization.yaml
argocd/      database.yaml, backend.yaml, frontend.yaml   (Argo CD Application objects, applied once by hand)
```

- database: Postgres 16 StatefulSet, 1Gi volume, Service `postgres:5432`
- backend: port 5000, health check `/api/health`, ingress path `/api`
- frontend: nginx on port 80, ingress path `/`
- namespace `hospital-app` is created by Argo CD (`CreateNamespace=true`)

## First-time setup

1. Push this repo to GitHub as `nagaraju-thota/hospital-k8s-manifests` (or change `repoURL` in the 3 files in `argocd/`
   and `GITOPS_REPO` in both pipelines).
2. In each `kustomization.yaml`, check `newName` (your Docker Hub user). `newTag` is rewritten by the pipeline.
3. Create the secrets in the cluster (never stored in git):
   ```
   kubectl create namespace hospital-app
   kubectl -n hospital-app create secret generic postgres-secret \
     --from-literal=POSTGRES_USER=hospital --from-literal=POSTGRES_PASSWORD='YOUR_DB_PASSWORD' --from-literal=POSTGRES_DB=hospital_db
   kubectl -n hospital-app create secret generic backend-secret \
     --from-literal=DATABASE_URL='postgres://hospital:YOUR_DB_PASSWORD@postgres:5432/hospital_db' \
     --from-literal=JWT_SECRET='a-long-random-string'
   ```
4. Run the backend and frontend pipelines once so the images exist and `newTag` is set.
5. Deploy database first, then backend, then frontend:
   ```
   kubectl apply -f argocd/database.yaml
   kubectl -n hospital-app get pods -w                          # wait for postgres-0 to be Ready
   kubectl -n hospital-app exec -i postgres-0 -- psql -U hospital -d hospital_db < schema.sql   # schema from the database repo
   kubectl apply -f argocd/backend.yaml
   kubectl -n hospital-app port-forward svc/backend 5000:5000   # curl http://localhost:5000/api/health
   kubectl apply -f argocd/frontend.yaml
   ```
6. Open http://localhost (kind with ingress-nginx port 80 mapped) or the ingress address of your cluster.

## Releasing a new image

Run the pipeline: its last job edits `newTag` in `backend/kustomization.yaml` or `frontend/kustomization.yaml`
and pushes. Argo CD syncs automatically. (You can also edit `newTag` by hand.)

## Notes

- Build the frontend image with `VITE_API_URL=/api` (or `REACT_APP_API_URL=/api`) so it calls the backend through the ingress.
- Ingress class is `nginx`. On k3s (Traefik) change `ingressClassName` in both `ingress.yaml` files.
- Private registry images need an `imagePullSecret` (commented out in both deployments).
=======
# HMS-Argocd
>>>>>>> 30d0f4d57488eac70eb1a774102184fb3045dfbd
