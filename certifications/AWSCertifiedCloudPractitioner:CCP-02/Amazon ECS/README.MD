# Amazon ECS

`Amazon ECS is a fully managed container orchestration service that enables you to run and manage Docker containers at scale. It operates by helping deploy containerized applications across a cluster of compute resources, either on Amazon EC2 instances or using AWS Fargate. It usually fits into AWS architectures where containerized microservices and batch jobs require deployment, scaling, and management without manual cluster management.`

## 🗂 Resource Category

Containers • Compute

## 🧠 Exam Memory Hook

> **Think: "Container orchestration + Docker support + scalable deployment = Amazon ECS"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, maintains, and patches the underlying infrastructure, ECS control plane, and AWS managed features such as Fargate that run containers without requiring customer-managed servers.

**Customer responsibilities:** The customer configures container definitions, task scheduling, security settings such as IAM roles and network policies, monitors container performance, and maintains container images and the applications running inside containers.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisor, managed control plane, and runtime managed by Fargate. Customers patch the guest operating system and applications when running containers on EC2 instances and patch dependencies and application code inside the container images they deploy.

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
    U["User or Client"]
    API["Amazon ECS API"]
    S["ECS Scheduler"]
    CL["Compute Layer (EC2 or Fargate)"]
    C["Containers"]
    U --> API
    API --> S
    S --> CL
    CL --> C
```

## 💡 Top 5 Features

- Supports Docker container orchestration for deploying and managing containerized applications.
- Integrates with AWS Fargate for serverless container deployment without managing servers.
- Supports running containers on Amazon EC2 instances with full control over underlying infrastructure.
- Allows definition of task and service definitions to manage container lifecycle and scaling.
- Fully integrates with IAM for controlling access and security to containers and tasks.

## ✅ Top 5 Use Cases

- Running microservices architectures as containerized applications.
- Batch processing jobs that require containerized execution environments.
- Deploying scalable web applications in container tasks.
- Migrating legacy applications to containerized environments for easier management.
- Running API backends with container scalability and management.

## 🏗 Architecture Placement

Amazon ECS operates as a regional service that manages container orchestration and lifecycle, receiving API requests from developers, CI/CD pipelines, or other AWS services. It runs containers on either Amazon EC2 instances within a VPC or on AWS Fargate for serverless deployments. ECS interacts with networking components like Amazon VPC to isolate containers, IAM to control access, and CloudWatch for monitoring. It is placed centrally in application architectures that require container management and scaling.

## 🌍 5 Real-World Examples

- A financial services company runs containerized payment processing microservices managed by ECS for scalability.
- A healthcare provider uses ECS with Fargate to deploy batch jobs processing medical imaging workloads.
- An e-commerce retailer runs web application containers on ECS with EC2 instances to handle high traffic.
- A media company uses ECS to orchestrate video transcoding tasks in containers for efficient processing.
- A government agency deploys secure API backends with ECS services to control access and scale workloads.

## 🎓 AWS Exam Clues

- Requirement for container orchestration with Docker containers points to Amazon ECS.
- Use of task and service definitions for managing container lifecycle is an ECS characteristic.
- AWS Fargate integration for serverless containers distinguishes ECS from solely EC2 based solutions.
- Managing clusters with EC2 instances alongside containers indicates ECS usage.
- Container-level IAM roles is a specific security feature associated with ECS tasks.

## 📝 Quick Revision

> Amazon ECS is a container orchestration service that lets you deploy and manage containerized applications using Docker on EC2 or Fargate. It is appropriate when you need to run scalable container workloads with defined task management and IAM control. Costs depend on EC2 usage or Fargate pricing, and access is controlled using IAM policies.

## 🏷 Keywords

`Containers` • `Docker` • `Task Definitions` • `Service Definitions` • `AWS Fargate` • `Amazon EC2` • `IAM Roles` • `Container Orchestration` • `Cluster Management` • `Microservices` • `Batch Processing` • `CloudWatch`
