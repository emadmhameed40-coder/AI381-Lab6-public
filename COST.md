# AI381 Lab 6 - Cost Analysis & Reflection

## Setup
- Local model: qwen2.5:3b via Docker Compose on http://localhost:8001/v1
- Cloud target (Option B): 2 vCPU, 4 GiB RAM, $0.216/hr
- Orchestration & tracking: churn-api on minikube (port 8080), MLflow UI on port 5000

## Reflection
- Why: Local 3B serving with minikube and MLflow lets us test the full loop before cloud scaling.
- Trade-offs: WSL 2 RAM limits favor smaller models and CPU speed over heavy reasoning or strict multilingual filtering.
- Failure modes: WinError 10061 when stopped, rollout hang on imagePullPolicy, missing Grafana in cluster, and unguarded Arabic input on 8001.
