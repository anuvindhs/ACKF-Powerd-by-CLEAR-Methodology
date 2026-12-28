# Amazon ECR

`Amazon ECR (Elastic Container Registry) is a fully managed container image registry that stores, manages, and deploys Docker container images. It operates by allowing developers to push, pull, and manage container images easily within AWS infrastructure. Amazon ECR fits into the AWS architecture as a central repository for container images used by container orchestration services like Amazon ECS and Amazon EKS.`

## 🗂 Resource Category

Containers • Storage

## 🧠 Exam Memory Hook

> **Think: "Container image storage + integration with AWS container services = Amazon ECR"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, manages, maintains, and patches the underlying infrastructure, service platform, and registry system that powers Amazon ECR, ensuring availability and security of the container images storage environment.

**Customer responsibilities:** Customers configure repositories, manage image tags and permissions, secure access through IAM policies, monitor usage, and manage container image lifecycle and vulnerability scanning configurations if enabled.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed service platform. The customer is responsible for patching container images and any software running inside containers, including libraries and dependencies.

## 🎯 Commonly Used With

- Amazon ECS
- Amazon EKS
- AWS Lambda
- AWS Identity and Access Management
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DEV["Developer Workstation"]
    ECR["Amazon ECR"]
    ECS["Amazon ECS Cluster"]
    EKS["Amazon EKS Cluster"]
    LAMBDA["AWS Lambda"]
    DEV --> ECR
    ECS --> ECR
    EKS --> ECR
    LAMBDA --> ECR
```

## 💡 Top 5 Features

- Fully managed container image registry service integrated with AWS container orchestration systems.
- Supports image versioning and tagging for efficient management and deployment.
- Offers integration with IAM for fine-grained access control and security.
- Supports vulnerability scanning of container images to detect security issues.
- Provides high availability and scalable storage for container images across AWS regions.

## ✅ Top 5 Use Cases

- Storing Docker container images for applications deployed on Amazon ECS.
- Managing container images for Kubernetes workloads running on Amazon EKS.
- Deploying container images for serverless applications using AWS Lambda with container support.
- Centralizing container image storage for multi-team development environments.
- Automating container image lifecycle and vulnerability scans as part of CI/CD pipelines.

## 🏗 Architecture Placement

Amazon ECR acts as a centralized container image repository within AWS, where developers push images from development environments or CI/CD tools. Container orchestration services like Amazon ECS and Amazon EKS pull images from ECR to deploy containers. It is a regional service that securely stores container images and integrates closely with AWS identity and monitoring services.

## 🌍 5 Real-World Examples

- A financial services firm stores and manages Docker images of its microservices to deploy on Amazon ECS clusters, ensuring rapid scaling and updates.
- A healthcare software company uses Amazon ECR to manage container images for Kubernetes deployments on Amazon EKS, maintaining compliance and security scanning.
- A retail company deploys containerized web applications using AWS Lambda with container image support pulled from Amazon ECR to handle seasonal traffic spikes.
- A media company centralizes its container image repository for multiple development teams to streamline container deployments across different AWS accounts.
- A logistics provider automates vulnerability scanning on Amazon ECR images to ensure security before deployment into production environments.

## 🎓 AWS Exam Clues

- Requirement to store and manage Docker container images for AWS container services.
- Need for integration with Amazon ECS or Amazon EKS for container orchestration.
- Requirement to securely control access to container images using IAM policies.
- Usage of container image vulnerability scanning to improve security posture.
- Regional service for storing container images used by multiple AWS services and teams.

## 📝 Quick Revision

> Amazon ECR is a managed container image registry integrated with AWS container services like ECS and EKS. Use it to securely store, manage, and deploy container images with IAM-based access control. Charges depend on storage size and data transfer, and scanning helps identify security vulnerabilities in images.

## 🏷 Keywords

`Container registry` • `Docker images` • `Image repository` • `Amazon ECS` • `Amazon EKS` • `IAM integration` • `Vulnerability scanning` • `Container lifecycle` • `Managed storage` • `Image tagging` • `Scalable storage` • `CI/CD integration`
