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

# Create the SOPS age key Secret consumed by argocd-repo-server (KSOPS)
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl -n argocd create secret generic sops-age \
  --from-file=keys.txt="$HOME/.config/sops/age/keys.txt"
# Install ArgoCD with KSOPS (pinned manifest + SOPS patch)
kubectl apply --server-side -k bootstrap/argocd
# Expose the UI with MetalLB
kubectl apply -f bootstrap/argocd/argocd-server-service.yaml

# Update repoURL in bootstrap and apps manifests
# Then bootstrap the app-of-apps
kubectl apply -f bootstrap/argocd/app-of-apps.yaml
```

See `ansible/README.md` for full cluster provisioning details.

## Secrets (SOPS + KSOPS)

Encrypted `*.sops.yaml` files are decrypted by ArgoCD via KSOPS (see `bootstrap/argocd/kustomization.yaml` and `bootstrap/argocd/sops/`). Private age key lives at `~/.config/sops/age/keys.txt` locally and in the `sops-age` Secret in namespace `argocd`.

```bash
export SOPS_AGE_KEY_FILE="$HOME/.config/sops/age/keys.txt"
sops infrastructure/cloudflare-tunnel-ingress-controller/sops/cloudflare-api.sops.yaml
```

## Adding a new app

1. Add manifests under `apps/` or a new directory
2. Create an ArgoCD Application YAML in `apps/`
3. The app-of-apps will automatically pick it up via `recurse: true`
