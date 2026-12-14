# Cloudflare Tunnel Ingress Controller

Installed via ArgoCD Application `apps/cloudflare-tunnel-ingress-controller.yaml` using the upstream Helm chart from `https://helm.strrl.dev` (pinned to `0.1.0`).

## Prerequisites

Cloudflare API token permissions:

- `Zone:Zone:Read`
- `Zone:DNS:Edit`
- `Account:Cloudflare Tunnel:Edit`

Plus the Cloudflare Account ID and a tunnel name (created automatically if it does not exist).

## 1. Set the credentials Secret

`sops/cloudflare-api.sops.yaml` is encrypted with SOPS (age) and committed to Git. ArgoCD Application `apps/cloudflare-api-secret.yaml` decrypts it via KSOPS and applies it in namespace `cloudflare-tunnel-ingress-controller` (sync-wave 2).

The committed file currently contains placeholders. Set the real values (SOPS opens `$EDITOR`; the age key is at `~/.config/sops/age/keys.txt`):

```bash
export SOPS_AGE_KEY_FILE="$HOME/.config/sops/age/keys.txt"
sops infrastructure/cloudflare-tunnel-ingress-controller/sops/cloudflare-api.sops.yaml
```

Keys required: `api-token`, `cloudflare-account-id`, `cloudflare-tunnel-name`. Commit/push the re-encrypted file, then let ArgoCD sync `cloudflare-api-secret` (wave 2) and `cloudflare-tunnel-ingress-controller` (wave 3).

The private age key is stored outside Git (`~/.config/sops/age/keys.txt`) and as Secret `sops-age` (key `keys.txt`) in namespace `argocd`; `argocd-repo-server` mounts it at `/etc/sops/age/keys.txt`. Back it up: without it the encrypted secrets cannot be decrypted or edited.

Verify:

```bash
kubectl -n cloudflare-tunnel-ingress-controller get pods
kubectl get ingressclass cloudflare-tunnel
```

## 2. Expose an app with an Ingress

The controller watches `Ingress` resources with `ingressClassName: cloudflare-tunnel` and provisions the DNS record + tunnel route automatically. Replace `dozzle.example.com` with a hostname in your Cloudflare zone.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dozzle
  namespace: monitoring
spec:
  ingressClassName: cloudflare-tunnel
  rules:
    - host: dozzle.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: dozzle
                port:
                  number: 8080
```

Grafana (`grafana/grafana-service`, port `3000`) and ArgoCD (`argocd/argocd-server`, port `80`) follow the same pattern.

Notes:

- Only `pathType: Prefix` and `ImplementationSpecific` are supported; `Exact` is not.
- TLS is terminated at Cloudflare; no `tls` block or cert-manager certificate is needed for these Ingresses.
- Deleting the Ingress removes the Cloudflare DNS record. Uninstalling the controller keeps the tunnel; reuse the same `cloudflare-tunnel-name` to adopt it again.
