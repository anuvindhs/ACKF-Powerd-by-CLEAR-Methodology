# Amazon EKS

`Amazon EKS is a managed Kubernetes service that simplifies running Kubernetes clusters on AWS. It manages the Kubernetes control plane, allowing customers to deploy and manage containerized applications without managing the infrastructure. It fits into AWS architectures as the container orchestration layer for deploying scalable container workloads.`

## 🗂 Resource Category

Containers • Compute

## 🧠 Exam Memory Hook

> **Think: "Managed Kubernetes + container orchestration + AWS integration = Amazon EKS"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, maintains, and patches the Kubernetes control plane components including the API server, etcd, and scheduler. AWS manages the underlying infrastructure resources that run the control plane.

**Customer responsibilities:** Customers configure, deploy, and manage worker nodes or use AWS Fargate to run containers. They secure cluster access, manage applications, configure networking, scale workloads, and monitor cluster health.

**Patching responsibilities:** AWS patches the control plane infrastructure and Kubernetes control plane software. Customers are responsible for patching and updating worker nodes, container images, application code, and dependencies.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Fargate
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C1["Developer Workstation"]
    EKS["Amazon EKS Cluster"]
    EC2["Amazon EC2 Worker Nodes"]
    Fargate["AWS Fargate"]
    VPC["Amazon VPC"]
    IAM["AWS IAM"]
    CW["Amazon CloudWatch"]
    C1 --> EKS
    EKS --> EC2
    EKS --> Fargate
    EC2 --> VPC
    Fargate --> VPC
    EKS --> IAM
    EKS --> CW
```

## 💡 Top 5 Features

- Managed Kubernetes control plane reduces operational overhead for cluster management.
- Supports both Amazon EC2 worker nodes and AWS Fargate for running containers.
- Integrated with AWS Identity and Access Management for secure access control.
- Includes automatic scalability options when combined with other AWS services.
- Provides logging and monitoring integration with Amazon CloudWatch.

## ✅ Top 5 Use Cases

- Running containerized microservices architectures with Kubernetes orchestration.
- Migrating existing Kubernetes workloads to AWS with managed control plane.
- Deploying scalable batch processing jobs in containers.
- Building serverless container applications using AWS Fargate with EKS.
- Implementing hybrid or multi-cloud Kubernetes clusters with on-premises integration.

## 🏗 Architecture Placement

Amazon EKS sits as the managed Kubernetes control plane within a VPC, handling orchestration and scheduling of containers. Developers and CI/CD pipelines send deployment requests to EKS, which manages workloads on EC2 instances or Fargate. It integrates with IAM for security, VPC for networking, and CloudWatch for monitoring cluster health and performance.

## 🌍 5 Real-World Examples

- A financial services firm runs microservices for transaction processing on Amazon EKS to securely orchestrate containers and scale workloads.
- A healthcare provider deploys containerized applications on EKS clusters to manage patient data processing workloads compliantly.
- An e-commerce company uses Amazon EKS to host scalable web application backend services specific to seasonal demand.
- A media company manages video transcoding jobs with batch containers on Amazon EKS for cost-effective processing.
- A logistics enterprise operates multi-cluster EKS environments to support hybrid cloud deployments with centralized control.

## 🎓 AWS Exam Clues

- Managed Kubernetes control plane—AWS handles the control plane, customers manage worker nodes or Fargate usage.
- Integration with IAM is required to control access to the Kubernetes API.
- Supports container orchestration for microservices and batch workloads.
- Not for managing traditional virtual machines; focuses on containerized applications.
- Cost depends on the number of worker nodes or Fargate vCPU and memory use.

## 📝 Quick Revision

> Amazon EKS is a managed Kubernetes service for deploying and scaling containerized applications. It is suitable for teams needing Kubernetes control plane management with integrated AWS security and networking. Charges depend on worker nodes or Fargate compute resources and IAM controls access.

## 🏷 Keywords

`Kubernetes` • `Container orchestration` • `Managed control plane` • `Worker nodes` • `AWS Fargate` • `Amazon VPC` • `IAM integration` • `Cluster scaling` • `CloudWatch monitoring` • `Microservices` • `Batch processing` • `Hybrid cloud`
