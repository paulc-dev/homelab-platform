# homelab-platform

The **GitOps desired-state repo (Layer 1)** for the Kind homelab. ArgoCD watches
this repo and continuously reconciles the cluster to match what's declared here —
no manual `kubectl apply`, no triggered pipelines. You `git push`; the cluster
converges.

This repo is one half of a deliberately clean seam:

```
kind-cluster-bootstrap          homelab-platform (this repo)
────────────────────            ────────────────────────────
bootstrap.sh (imperative)       apps/  (declarative)
  creates the cluster             child Application manifests
  installs ingress + ArgoCD       ArgoCD reconciles these from Git
  applies ONE root app  ───────►  ▲
  (the "seed")                    │
                                  └── the root app points at apps/
```

- **`kind-cluster-bootstrap`** does the one imperative "seed" step: stand up the
  cluster and install ArgoCD, then apply a single root **app-of-apps**
  `Application` that points back at this repo's [`apps/`](./apps) directory.
- **This repo** holds everything ArgoCD manages. The root app treats every
  `Application` manifest under `apps/` as a child, and ArgoCD keeps each one
  synced to its source.

## The app-of-apps model

The root app is an ArgoCD `Application` whose source is the [`apps/`](./apps)
directory of *this* repo. Everything in there is itself an `Application`, each
pointing at the real manifests it should deploy (in this repo or another). One
object at the top expands into the whole platform — that's "app of apps."

## Layout

```
.
├── apps/                 # app-of-apps children — one Application per component/workload
│   └── k8s-podinfo.yaml  # smoke-test workload: deploys the public k8s-podinfo repo
└── README.md
```

## Adding an app

1. Drop a new `Application` manifest into [`apps/`](./apps) (copy
   [`k8s-podinfo.yaml`](./apps/k8s-podinfo.yaml) as a template).
2. Point its `source.repoURL` / `path` at the manifests to deploy.
3. Commit and push. The root app notices the new child and ArgoCD syncs it —
   watch it appear in the ArgoCD UI at
   [argocd.localtest.me](http://argocd.localtest.me).

## Roadmap

- Real platform components: Postgres (CloudNativePG), sealed-secrets, a local
  image registry.
- A `platform/` vs `workloads/` split as the number of apps grows.
- Per-app on/off toggling (ApplicationSet) to run only the 1–2 apps in active
  development at a time.
