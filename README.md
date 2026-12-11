# Group 6 GitOps

Argo CD deploys everything in this repository to our OpenShift environment (`env-group6`) on https://inholland-minor.openshift.eu/.

**This repository must stay public** (Argo CD reads it without credentials). Never commit secrets or tokens.

## How it works

1. The `argocd` capability in [`cluster/env-group6.yaml`](https://github.com/InHolland-Cloud-Minor-2627/bhr-paas/blob/main/cluster/env-group6.yaml) (bhr-paas repo) points our Argo CD at this repository.
2. Argo CD applies the root `kustomization.yaml`, which lists our Argo CD `Application`s in `argocd/`.
3. Each `Application` deploys one folder under `apps/` to one OpenShift project, and keeps it in sync with `main`.

| Application  | Folder       | OpenShift project  | URL |
| ------------ | ------------ | ------------------ | --- |
| `scheduler-backend-test` | `apps/scheduler-backend` | `env-group6-test`  | https://scheduler-backend-env-group6-test.apps.inholland-minor.openshift.eu |

`apps/scheduler-backend` is a placeholder (Microsoft's .NET sample page) until our own services have container images.

## Adding something

1. Put its manifests in a new folder under `apps/` (with a `kustomization.yaml`).
2. Add an `Application` for it in `argocd/` (copy `scheduler-backend-test.yaml`; keep `namespace: env-group6-argocd` and `project: paas-env-group6`).
3. List that file in the root `kustomization.yaml`.
4. Push to `main`. Argo CD picks it up within a few minutes.
