# 06 - Amazon EKS Cloud Deployment Patterns

This module extends the previous Kubernetes exercises into a managed **Amazon Elastic Kubernetes Service (Amazon EKS)** environment, demonstrating two essential AWS cloud-native integration patterns:

## Contents
* **`eks-ingress-alb.yaml`** — Configures a Kubernetes `Ingress` resource using the **AWS Load Balancer Controller** to automatically provision an internet-facing **Application Load Balancer (ALB)** with IP-mode routing and health checks.
* **`eks-pod-identity-sa.yaml`** — Demonstrates **IAM Roles for Service Accounts (IRSA)** by binding a least-privilege AWS IAM role (`eks-s3-readonly-role`) to a Kubernetes `ServiceAccount` used by a multi-replica `Deployment` running an Amazon Linux 2023 container from Amazon ECR Public.

## Apply Manifests
```bash
kubectl create namespace production
kubectl apply -f eks-pod-identity-sa.yaml
kubectl apply -f eks-ingress-alb.yaml
```
