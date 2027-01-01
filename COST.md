# Cost Estimation — churn-api (AI381 Lab 5)

## Resource Footprint (per replica)
- **CPU Request / Limit:** 100m / 500m
- **Memory Request / Limit:** 128Mi / 512Mi
- **Replicas (HPA):** 1 min – 5 max (target CPU: 70%)

## Estimated Monthly Cost (Reference: Local Minikube vs Cloud)
| Environment | Compute | Monitoring (Prom/Grafana) | Container Registry (GHCR) | Total / Month |
| :--- | :--- | :--- | :--- | :--- |
| **Local (Minikube on WSL2)** | $0 | $0 | $0 (public package) | **$0** |
| **Cloud (Small Container App / AKS)** | ~$10–$25 (1–2 replicas) | ~$5–$15 | $0 (free tier) | **~$15–$40** |
