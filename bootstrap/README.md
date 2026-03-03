# Bootstrap Guide

## Prerequisites

This project evaluates against a running Ollama inference stack.
Ensure [k8s-llm-inference-stack](https://github.com/knickkennedy/k8s-llm-inference-stack)
is deployed and healthy before proceeding.

## Deploy via ArgoCD

Add the eval-harness application to your existing ArgoCD app-of-apps:
```bash
kubectl apply -f argocd/applications/eval-harness.yaml
```

ArgoCD will automatically sync and deploy the eval runner CronJob.

## Verify Deployment
```bash
# Check CronJob is created
kubectl get cronjob -n eval-harness

# Manually trigger a run for testing
kubectl create job -n eval-harness --from=cronjob/eval-runner eval-runner-manual

# Watch the job
kubectl logs -n eval-harness -l app=eval-runner -f
```

## Updating Benchmarks

Benchmarks are defined in `base/eval-harness/configmap.yaml`.
Updating and pushing triggers an ArgoCD sync — no container rebuild required.
