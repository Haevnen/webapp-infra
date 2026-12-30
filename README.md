# Webapp infra used for GitOps demo

This repository contains the Kubernetes manifests for the `webapp` demo.
Argo CD can track this repository and apply the manifests when they change.

## What gets deployed

- `deployment.yaml` runs two replicas of `haevnen/gitops-demo:1.0.0` on port 80.
- `service.yaml` exposes those pods inside the cluster as `webapp-svc` on port 8080.

## An example of image update

- [argocd-app](https://github.com/Haevnen/argocd-infra/tree/main/argocd-app-config/01-simple-gitops)
