# ☁️ Kubernetes Cloud Architecture Labs

🌍 **Erasmus+ Project | University of Salerno (Italy) & AWS Cloud Extension**

This repository showcases a collection of hands-on Kubernetes labs completed during my **Erasmus+ academic mobility at the University of Salerno**—extended with production deployment patterns for **Amazon Elastic Kubernetes Service (Amazon EKS)**—focusing on container orchestration, cloud-native application deployment, multi-container architectures, workload resilience, namespace isolation, and Kubernetes networking.

The project is organized into six modules, progressing from fundamental Kubernetes deployments to cloud-native AWS EKS integration scenarios.

---

# 🚀 Project Overview

The repository contains practical Kubernetes exercises exploring different approaches to deploying, organizing, and managing containerized applications.

Topics covered include:

- Single-container application deployments
- Multi-container Pod architectures and sidecar patterns
- Namespace organization and workload isolation
- Replica management and resilient deployments
- Host-based and path-based application routing
- Cloud-native AWS integration with Amazon EKS, ALB Ingress, and IAM Roles for Service Accounts (IRSA)
- Kubernetes YAML manifests and declarative configuration
- Application logging and service communication

Each module introduces different Kubernetes resources and configuration patterns, building on concepts explored in previous exercises.

---

# 📚 Repository Structure

| **Module** | **Focus** | **Concepts & Examples** |
|---|---|---|
| **01 - Single Container Apps** | Individual application deployments | Pods, Deployments, Services |
| **02 - Multi-Container Apps** | Multi-container workloads | Sidecar patterns, logging, log adapters |
| **03 - Namespace Isolation** | Workload organization | Namespaces, resource isolation |
| **04 - Resilient Deployments** | Workload resilience | Replicas, NGINX and Podinfo deployments |
| **05 - Internet-Facing Deployments** | External application routing | Host-based and path-based routing |
| **06 - Amazon EKS Deployment** | AWS managed Kubernetes patterns | AWS Load Balancer Controller (ALB), IRSA, Amazon ECR Public |

Each module contains its own Kubernetes YAML manifests, supporting documentation, and visual resources illustrating the exercises.

---

# ☁️ Mapping These Labs to Amazon EKS (AWS)

Each core Kubernetes pattern explored in this repository translates directly to production architectures on **Amazon Elastic Kubernetes Service (Amazon EKS)**:

- **01 & 02 (Sidecar Pattern) → AWS Observability:** On Amazon EKS, multi-container Pods pair application containers with sidecars like **Fluent Bit** or **AWS Distro for OpenTelemetry (ADOT)** to stream logs and metrics directly to **Amazon CloudWatch**.
- **03 (Namespace Isolation) → Least-Privilege Cloud Permissions:** In multi-tenant EKS clusters, Namespaces are combined with **IAM Roles for Service Accounts (IRSA)** or **EKS Pod Identity** so each workload receives scoped AWS IAM permissions.
- **04 (Resilient Deployments) → Multi-AZ & Autoscaling:** Production resilience on EKS spreads Pods across multiple **AWS Availability Zones** and pairs probes/ReplicaSets with **Karpenter** or **Cluster Autoscaler**.
- **05 & 06 (Internet-Facing & EKS Deployment) → AWS Load Balancer Controller:** Exposing services externally on AWS uses the **AWS Load Balancer Controller** to automatically provision internet-facing **Application Load Balancers (ALBs)** for Kubernetes `Ingress` resources.

---

# ☁️ Kubernetes & Cloud Concepts Covered

- Pods & Deployments
- Services & Ingress Routing
- Container orchestration
- Multi-container Pod architectures & Sidecar Containers
- Application logging
- Namespace isolation
- Replica management & Workload resilience
- Host-based and path-based routing
- IAM Roles for Service Accounts (IRSA)
- AWS Application Load Balancer (ALB) Ingress
- Declarative infrastructure & Kubernetes YAML configuration

---

# 💼 Skills Demonstrated

- Designing and configuring Kubernetes workloads
- Creating Kubernetes Deployment, Service, ServiceAccount, and Ingress manifests
- Working with multi-container Pod architectures and sidecar logging patterns
- Organizing workloads using Kubernetes Namespaces
- Configuring host-based, path-based, and AWS ALB Ingress routing
- Applying least-privilege IAM permissions to Kubernetes workloads on Amazon EKS
- Working with declarative infrastructure using YAML
- Understanding cloud-native application architecture

---

# 🎯 What I Worked On

Throughout these exercises, I worked on multiple Kubernetes configurations and application scenarios, including:

- Deploying applications such as NGINX, Podinfo, Whoami, Echo Service, and Amazon Linux 2023 containers
- Configuring sidecar logging containers and log adapters
- Working with HTTP error monitoring and application access logs
- Organizing applications across different Kubernetes namespaces
- Configuring resilient application deployments
- Exploring host-based, path-based, and AWS ALB routing scenarios
- Binding AWS IAM Roles to Kubernetes ServiceAccounts for secure S3 access
- Documenting configurations with supporting screenshots and explanations

---

# 🛠️ Technologies

**Kubernetes • Amazon EKS • Docker • AWS IAM • AWS Load Balancer Controller • Amazon ECR • YAML • kubectl • Containerization • Cloud-Native Architecture**

---

# 🚀 Learning Outcomes

This project strengthened my practical understanding of Kubernetes and cloud-native application architecture through hands-on configuration exercises and AWS EKS deployment patterns.

It provided experience with container orchestration, multi-container workloads, namespace isolation, cloud identity integration, application networking, routing, logging, and workload resilience.

These exercises also helped develop a stronger foundation in technologies and architectural concepts used in modern Cloud, DevOps, and Platform Engineering environments.

---

**Academic Context:** Erasmus+ Academic Mobility | University of Salerno, Italy & AWS Cloud Extension
