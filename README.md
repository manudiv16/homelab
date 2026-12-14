# Homelab

Kubernetes homelab managed with ArgoCD (App of Apps pattern) on k3s.

## Structure

```
├── ansible/              # Ansible inventory + config (cluster provisioning)
├── bootstrap/
│   └── argocd/          # ArgoCD installation + app-of-apps bootstrap
├── apps/                # ArgoCD Application definitions (app-of-apps)
│   └── infrastructure-base.yaml
└── infrastructure/
    └── base/            # Infrastructure-level manifests (namespaces, CRDs, etc.)
```

## Quick Start

### 1. Cluster provisioning (Ansible)

```bash
cd ansible
ansible-playbook k3s-ansible/site.yml
```

### 2. Bootstrap ArgoCD

```bash
# Set kubeconfig
export KUBECONFIG=~/.kube/config.k3s-homelab

# Install ArgoCD (pinned manifest vendored in repo)
kubectl apply -f bootstrap/argocd/install.yaml
# Expose the UI with MetalLB
kubectl apply -f bootstrap/argocd/argocd-server-service.yaml

# Update repoURL in bootstrap and apps manifests
# Then bootstrap the app-of-apps
kubectl apply -f bootstrap/argocd/app-of-apps.yaml
```

See `ansible/README.md` for full cluster provisioning details.

## Adding a new app

1. Add manifests under `apps/` or a new directory
2. Create an ArgoCD Application YAML in `apps/`
3. The app-of-apps will automatically pick it up via `recurse: true`
