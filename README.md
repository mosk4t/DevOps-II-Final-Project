# Kubernetes Final Project — DevOps 2

## Architecture
- **Cloud:** Azure (eastus2)
- **Provisioning:** Kubespray (Ansible-based)
- **Nodes:** 1 master (10.0.0.4) + 1 worker (10.0.0.5)
- **CRI:** containerd
- **CNI:** Calico
- **GitOps:** ArgoCD
- **Business App:** Todo App (Node.js) + PostgreSQL
- **Monitoring:** Prometheus + Grafana + Loki
- **Rollout:** Argo Rollouts (Blue/Green)
- **Storage:** local-path provisioner + PVC

## Project Structure
.
├── ansible/          # Ansible playbooks for infra setup
├── manifests/        # Kubernetes manifests
│   ├── namespaces/
│   ├── network-policies/
│   ├── rbac/
│   └── security/
├── helm/             # Helm charts
│   ├── app/          # Business application
│   └── postgres/     # PostgreSQL
├── argocd/           # ArgoCD Application manifests
└── docs/             # Documentation & screenshots

## How to deploy
See [docs/deployment.md](docs/deployment.md)
