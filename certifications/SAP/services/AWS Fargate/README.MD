# AWS Fargate

`A serverless compute engine for running containers that removes the need to provision or manage servers; it runs container tasks launched through Amazon ECS or Amazon EKS. Fargate provides per-task resource allocation and executes containers inside the customer VPC when configured. It fits as the compute layer for containerized applications, typically fronted by load balancers or API gateways and connecting to storage and databases.`

## 🗂 Resource Category

Containers • Compute

## 🧠 Exam Memory Hook

> **Think: "Run containers without servers + ECS/EKS integration = AWS Fargate"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the underlying physical infrastructure, the service platform that schedules and runs tasks, the network virtualization needed to attach ENIs, and the platform components that provide isolation and lifecycle for Fargate tasks. AWS secures, maintains, and patches the infrastructure, hypervisor, and the managed execution platform used to run tasks. AWS does not operate or patch container images, application code, or customer-managed runtimes inside those images.

**Customer responsibilities:** The customer configures task definitions, container images, environment variables, task IAM roles, security groups, subnets, logging, monitoring, and scaling policies; the customer provides and secures container images (for example in Amazon ECR or another registry) and manages secrets and access controls used by tasks. The customer monitors application health, metrics, and logs, and is responsible for patching and updating the operating system components, runtimes, libraries, and dependencies that are packaged inside their container images as well as the application code and configuration.

**Patching responsibilities:** AWS patches the physical hosts, hypervisor, and the managed runtime and platform components that implement the Fargate execution environment. The customer patches and maintains everything packaged inside container images: guest OS layers within the image, language runtimes, libraries, dependencies, and customer-deployed application code. If using integrations (for example ECS agent in EKS), the customer is responsible for those control-plane components when they run under customer responsibility.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Internet users"]
    R53["Amazon Route 53"]
    ALB["Application Load Balancer"]
    FGT["AWS Fargate (tasks)"]
    RDS["Amazon RDS"]
    S3["Amazon S3"]
    U --> R53
    R53 --> ALB
    ALB --> FGT
    FGT --> RDS
    FGT --> S3
```

## 💡 Top 5 Features

- Serverless container compute that removes host provisioning and instance management from the customer operational scope.
- Per-task CPU and memory resource configuration so each task requests the resources it requires.
- Integration with Amazon ECS and Amazon EKS for task scheduling and orchestration.
- Launches tasks into the customer VPC with ENI-based networking and configurable security groups.
- Supports task IAM roles so containers can obtain scoped AWS credentials without node-level credentials.

## ✅ Top 5 Use Cases

- Run containerised microservices where teams do not want to manage EC2 instances or node lifecycle.
- Execute short-lived or scheduled batch jobs and workers that consume events from queues or streams without server management.
- Migrate container workloads off EC2 to a serverless execution model to reduce infrastructure operational tasks.
- Host multi-service APIs behind an Application Load Balancer using ECS service auto scaling with Fargate tasks.
- Run CI/CD build or test jobs in containers that require ephemeral, isolated compute without maintaining runner fleets.

## 🏗 Architecture Placement

AWS Fargate sits as the compute execution layer for container workloads and is invoked by the orchestration control plane (Amazon ECS or Amazon EKS). It runs tasks inside the customer's VPC and typically receives traffic from load balancers or API Gateway and connects to databases, caches, and object storage. Configuration (task definitions, subnets, security groups, and IAM roles) determines networking and access. The service and its runtime are regional and operate at the account and VPC level when tasks are launched.

## 🎯 Commonly Used With

```
- Amazon ECS
- Amazon EKS
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A retail application runs frontend and backend microservices on Fargate tasks behind an ALB, removing the need to manage container host fleets and simplifying deployments.
- A fintech firm processes asynchronous transaction validation jobs in Fargate tasks that pull messages from a queue, providing isolated, short-lived compute for event-driven workloads.
- A media company encodes uploaded video files using containerised workers on Fargate, allowing scaling of concurrent encoding tasks without managing instances.
- A healthcare analytics pipeline runs scheduled data transformation containers on Fargate to process batch reports and write outputs to object storage.
- A logistics provider deploys event-driven worker services on Fargate to consume streaming events, reducing operational overhead for host maintenance.

## 🎓 AWS Exam Clues

- No host management required and per-task resource control often indicates Fargate is appropriate.
- Requiring full OS-level control, custom kernel modules, or privileged host access suggests EC2-based containers instead of Fargate.
- Integration with ECS task definitions or EKS pod support is required to run containers on Fargate.
- Network configuration that needs ENI attachment per task and VPC-based routing is a consideration for Fargate deployments.
- Customers remain responsible for patching container images and application dependencies even when using Fargate.

## 📝 Quick Revision

> Fargate is a serverless container compute engine used with Amazon ECS or EKS to run containers without managing hosts. Use it when you want per-task resources and reduced infrastructure operations; remember to manage and patch your container images, IAM roles, networking, and logging configuration.

## 🏷 Keywords

`Serverless containers` • `Per-task CPU/memory` • `Task definition` • `Task role` • `ENI networking` • `Amazon ECS` • `Amazon EKS` • `Amazon ECR` • `Fargate launch type` • `Fargate Spot` • `Service auto scaling` • `Container image patching`
