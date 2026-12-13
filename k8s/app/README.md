# Plain Kubernetes manifests (no Helm)

These are the same resources as `helm/bankapp/`, written as plain YAML: namespace, StorageClass,
MySQL StatefulSet, Ollama, BankApp Deployment + Service + HPA + PodDisruptionBudget.

- **Argo CD on EKS deploys the Helm chart** (`helm/bankapp/`), not this folder.
- Use this folder when you want to deploy without Helm, for example on a local kind or minikube cluster:
  ```bash
  kubectl create namespace bankapp
  kubectl -n bankapp create secret generic bankapp-secrets \
    --from-literal=MYSQL_ROOT_PASSWORD=... --from-literal=MYSQL_PASSWORD=...
  kubectl apply -k k8s/app
  ```
- The CI `gitops-bump` job updates the image line here as well as in the chart's `values.yaml`, so both stay on the same tag.
- If you change a resource in one place, change it in the other.
- The Service is an AWS network load balancer. On kind or minikube, change `type: LoadBalancer` to `NodePort`
  or use `kubectl port-forward`.
