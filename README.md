# k8s-llm-eval-harness-manifests

GitOps manifests for the [k8s-llm-eval-harness](https://github.com/knickkennedy/k8s-llm-eval-harness) LLM evaluation pipeline.

Manages deployment of the eval runner CronJob, benchmark ConfigMaps, and RBAC onto a Kubernetes cluster via ArgoCD and Kustomize.

## Repository Structure
```
base/                  # Base Kubernetes manifests
environments/          # Kustomize overlays per environment
argocd/                # ArgoCD Application definitions
bootstrap/             # Instructions for fresh cluster setup
```

## Related Repositories

| Repository | Description |
|------------|-------------|
| [k8s-llm-eval-harness](https://github.com/knickkennedy/k8s-llm-eval-harness) | Go source code and Containerfile |
| [k8s-llm-inference-stack](https://github.com/knickkennedy/k8s-llm-inference-stack) | Ollama inference stack this evaluates against |

## Getting Started

See [Bootstrap Guide](bootstrap/README.md) for setup instructions.
