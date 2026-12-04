# Kubernetes GitOps Lab

This repository contains Kubernetes manifests managed through Argo CD.

## Application

- Name: web-demo
- Tool: Kustomize
- Development namespace: web-demo-dev

## Repository structure

- `apps/web-demo/base`: shared Kubernetes resources
- `apps/web-demo/overlays/development`: development-specific configuration

## Render development manifests

```bash
kubectl kustomize apps/web-demo/overlays/development


The nested code fence above is part of the README content. When writing this README from a shell heredoc, use a delimiter that does not conflict with the Markdown code fences, or create it with your editor.

---

## 9. Step 5: Commit the GitOps Repository

Check the files:

```bash
find . -maxdepth 5 -type f | sort

