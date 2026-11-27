# User Management GitOps

GitOps repository for deploying the User Management application on Amazon EKS.

## Technology Stack

- Kubernetes
- Helm
- Argo CD
- Amazon EKS
- Amazon ECR
- Amazon RDS PostgreSQL

## Repository Structure

- `kubernetes/backend/` — Backend Kubernetes manifests.
- `kubernetes/frontend/` — Frontend Kubernetes manifests.
- `helm/` — Planned Helm charts.
- `argocd/` — Planned Argo CD configurations.

## Security

Sensitive credentials and database passwords must not be committed to this repository.