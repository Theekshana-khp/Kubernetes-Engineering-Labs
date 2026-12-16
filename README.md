# Kubernetes Engineering Labs

A hands-on portfolio of small labs covering Kubernetes workloads, networking,
scaling, storage, scheduling, cluster administration, security, troubleshooting,
monitoring, Helm, GitOps and deployment strategies.

## Lab index

1. Multi-Pod Application
2. Self-Healing Application
3. Service Discovery
4. Ingress Routing
5. ConfigMaps and Secrets
6. Horizontal Pod Autoscaling
7. Network Policies
8. Persistent Storage
9. StatefulSet Application
10. Advanced Pod Scheduling
11. kubeadm Cluster Setup
12. Node Failure and Recovery
13. RBAC and ServiceAccounts
14. Pod Security Contexts
15. Kubernetes Troubleshooting
16. Prometheus and Grafana Monitoring
17. Helm Application Deployment
18. Argo CD GitOps Deployment
19. Zero-Downtime Deployments

## How to use this repository

Each numbered lab folder is a standalone mini-project. Add manifests, scripts,
test evidence and a lab-specific README inside the relevant folder.

### Suggested contents for each lab

```text
lab-name/
├── README.md
├── manifests/
├── scripts/
├── tests/
└── evidence/
```

Only create subfolders that are useful for that lab.

## Documentation checklist

For every lab, document:

- Goal and prerequisites
- Architecture and resources used
- Setup and deployment steps
- Commands used
- Validation and expected results
- Failure scenario and troubleshooting
- Cleanup steps
- Screenshots or terminal evidence

## Suggested environments

- Start with Kind or Minikube for local labs.
- Use a multi-node kubeadm cluster for cluster administration exercises.
- Optionally repeat selected workloads on a managed Kubernetes service such as
  Amazon EKS after the local implementation works.

## Important

Do not commit real credentials, kubeconfig files, private keys, tokens or
production secrets. Use placeholders and example files instead.
