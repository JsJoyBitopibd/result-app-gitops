# result-app-gitops

This repo decides what runs in the `result-app` namespace. Argo CD keeps the cluster equal to `apps/result-app/`. Day to day, the only thing that changes it is the CI pipeline in [JsJoyBitopibd/3-tire-app](https://github.com/JsJoyBitopibd/3-tire-app), which commits new image tags here.

Part of the Mastering DevOps (Batch 13) capstone by Joyanta Sarker Joy.

## Layout

```
result-app-gitops/
├── argocd/
│   └── result-app.yaml          Argo CD Application (applied once by hand)
└── apps/result-app/
    ├── kustomization.yaml       File list + image tags (CI changes newTag here)
    ├── namespace.yaml           Namespace result-app
    ├── configmap.yaml           backend-config and frontend-config (no secrets)
    ├── postgres.yaml            StatefulSet + headless Service + 1Gi PVC
    ├── redis.yaml               StatefulSet + headless Service + PVC, AOF on
    ├── backend.yaml             Deployment (init container for migrations) + ClusterIP Service :8000
    ├── frontend.yaml            Deployment + NodePort Service 30080
    └── secret.example.env       Template for the Secret, placeholder values only
```

## How Argo CD uses this repo

`argocd/result-app.yaml` tells Argo CD to watch branch `main`, path `apps/result-app`, and deploy it to namespace `result-app` in the same cluster. Its sync policy:

| Setting | Effect |
|---|---|
| `automated` | A new commit is deployed without anyone clicking Sync |
| `selfHeal: true` | A manual change in the cluster (for example `kubectl edit`) is undone |
| `prune: true` | A resource deleted from Git is deleted from the cluster |
| `CreateNamespace=true` | The namespace is created if it is missing |
| `retry` | A failed sync is retried up to 5 times, starting 10 s apart |

Argo CD checks the repo every 60 seconds (`timeout.reconciliation: 60s` in `argocd-cm`), plus a small random delay.

## How a new version arrives

After the Quality Gate passes and the images are on DockerHub, CI runs `kustomize edit set image` and commits:

```yaml
images:
- name: joyantasarkerjoy/result-backend
  newTag: b32e97b
- name: joyantasarkerjoy/result-frontend
  newTag: b32e97b
```

The tag is the first 7 characters of the app commit, so every running pod points back to one exact commit. Kustomize puts this tag on every container that uses the image, including the backend's `migrate` init container, so the `v1.0.0` written in `backend.yaml` and `frontend.yaml` is only a starting value.

## First-time setup

The Secret is the one piece Argo CD does not create, because real passwords never go into Git.

```bash
# 1. Copy the template OUTSIDE this repo and fill in real values
mkdir -p $HOME/secrets
cp apps/result-app/secret.example.env $HOME/secrets/result-app.env
nano $HOME/secrets/result-app.env

# 2. Create the namespace and the Secret
kubectl create namespace result-app
kubectl create secret generic result-app-secrets -n result-app \
  --from-env-file=$HOME/secrets/result-app.env

# 3. Hand the app to Argo CD
kubectl apply -f argocd/result-app.yaml
```

Also set `DJANGO_CSRF_TRUSTED_ORIGINS` in `configmap.yaml` to your own `http://<server-ip>:30080`.

## Roll back

```bash
git pull
git log --oneline -3          # find the commit that deployed the bad version
git revert --no-edit HEAD     # or: git revert --no-edit <commit>
git push
```

The revert is a new commit, so the history keeps both the bad deploy and its undo. Argo CD deploys the old tag at its next check. Use Git for this, not the Rollback button in Argo CD: with auto-sync on, Argo CD blocks that button.

## Rules for this repo

- Run `git pull` before editing. CI commits here after every successful build.
- Change the cluster only through a commit. Self-heal undoes direct `kubectl` changes.
- Never commit a real `.env` file. `.gitignore` blocks `*.env` and allows only `*.example.env`.
