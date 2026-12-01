# Self-Healing FastAPI Service on 【entity-Amazon¦canonical_name=Amazon】 EKS

I made this project to run a FastAPI app on 【entity-Amazon¦canonical_name=Amazon】 EKS. I wanted to see how a real app stays alive, scales on its own, and fixes itself when something breaks.

I built a small Python FastAPI service and deployed it in EKS in us-east-1, in a namespace called production-app.

---

## What I used

Python, FastAPI
Docker
Kubernetes, 【entity-Amazon¦canonical_name=Amazon】 EKS
AWS EBS gp3 for storage
HPA for autoscaling
Prometheus, Grafana for monitoring
Metrics Server
Python Kubernetes API for self-healing
GitHub Actions for CI/CD
YAML

---

## What I did in this project

First I made a FastAPI app with 3 endpoints:
- /healthz - to check if app is alive
- /ready - to check if app is ready
- /metrics - for Prometheus

Then I put it in Docker and deployed it to EKS.

In Kubernetes I used:
- Deployment with multiple replicas
- Liveness and readiness probes
- ClusterIP Service
- ConfigMap for normal config
- Secret for sensitive config
- PVC of 5Gi with EBS gp3 storage
- RBAC for healer

For scaling, I used HPA:
- Minimum 2 replicas
- Maximum 5 replicas
- Target CPU 70%
So when CPU goes high, it adds pods on its own.

For monitoring, I used Prometheus and Grafana. Prometheus collects metrics from /metrics. Grafana shows them in dashboards.

---

## My self-healing controller - healer.py

Normal Kubernetes liveness probe restarts a container inside the same pod. But sometimes a pod keeps failing again and again, and it needs to be deleted.

So I made my own healer in Python - healer/healer.py

What it does:
1. It watches pods in production-app namespace
2. It checks container waiting reasons
3. It checks restart count
4. If restarts go above 5, it treats that pod as broken
5. It deletes that broken pod using Kubernetes API
6. Then ReplicaSet creates a new fresh pod

For safety, I used a separate ServiceAccount with limited RBAC. It does dry-run checks first. I tested it with a fake failing pod called healer-sim-crash, not with real healthy pods.

---

## CI/CD

I used GitHub Actions - .github/workflows/ci-cd.yaml

When I push code to main branch, it builds the Docker image and deploys it to EKS automatically.

---

## Files

    project3-eks-selfhealing/
    app/main.py
    healer/healer.py
    k8s/ - namespace, configmap, secret, pvc, deployment, service, hpa, rbac
    monitoring/ - servicemonitor, grafana dashboard
    Dockerfile
    requirements.txt

---

## Before and after - Time and Cost

Before, if a pod crashed, I had to check it manually, delete it, and wait. If traffic went high, I had to add replicas manually. If I didn't check, app could stay down for a long time.

After this project, HPA adds pods on its own when CPU is high, and healer deletes broken pods on its own. Prometheus and Grafana show me what is happening, so I don't have to guess.

Time saved: I don't have to sit and watch pods all the time. Fixing a broken pod now takes seconds, not manual checking.
Cost saved: This is a learning project, so I can't say an exact cost number. But HPA only adds pods when needed, and removes them when load is low. So I don't pay for extra pods all the time. Also because problems get fixed fast, downtime is less.

---

## What I learnt

- How to deploy an app on EKS in real life
- How Deployments, Services, Pods, Probes actually work
- How to use EBS gp3 storage in Kubernetes
- How HPA works with CPU
- How to monitor with Prometheus and Grafana
- How to write my own Python controller using Kubernetes API
- How to use ServiceAccount and RBAC safely
- How to automate deploy with GitHub Actions

---

## About me

I am Govindu Uppara from Hyderabad.
I am looking for a DevOps Intern / Junior DevOps role.
I can join immediately.

LinkedIn: linkedin.com/in/govindu-uppara-771a5822a
GitHub: github.com/UpparaGovindu119
