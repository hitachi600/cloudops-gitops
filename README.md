# CloudOps GitOps Repository (`cloudops-gitops`)

Declarative Kubernetes state for the CloudOps platform, separated from application source code (`cloudops-app`).

## Structure

- `helm/cloudops-app/` — Reusable Helm chart with non-root `securityContext`, `readOnlyRootFilesystem`, liveness/readiness probes, and resource limits.
- `environments/dev/` — Local Kind / dev values (`NodePort 30080`).
- `environments/eks-dev/` — AWS EKS demo values (`ClusterIP`, ECR image repository).
- `argocd/` — ArgoCD `AppProject` and `Application` definitions with automated drift self-healing and pruning.

## Manual Helm Verification (Local Kind)

```bash
helm lint helm/cloudops-app -f environments/dev/values.yaml
helm upgrade --install cloudops-app helm/cloudops-app \
  --namespace cloudops-dev --create-namespace \
  -f environments/dev/values.yaml
```
