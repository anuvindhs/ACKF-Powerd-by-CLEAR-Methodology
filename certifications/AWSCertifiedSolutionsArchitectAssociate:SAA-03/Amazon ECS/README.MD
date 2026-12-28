# Amazon ECS

`Amazon ECS is a container orchestration service that runs Docker-compatible containers on AWS infrastructure. It lets you deploy services and batch tasks onto either AWS Fargate or Amazon EC2 instances. It commonly sits behind load balancers inside a VPC and integrates with IAM, networking, and observability services.`

## 🗂 Resource Category

Containers • Compute

## 🧠 Exam Memory Hook

> **Think: "AWS-native container orchestration + Fargate or EC2 launch types = Amazon ECS"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and patches the underlying Amazon ECS control plane, including the APIs, cluster management layer, and service scheduler. AWS secures and maintains the regional service endpoints, identity integration with AWS Identity and Access Management, and integrations with other AWS-managed services. When using AWS Fargate, AWS also manages and patches the underlying container hosts, operating systems, and virtualization layer for running tasks.

**Customer responsibilities:** The customer designs task definitions, container images, and services, and configures IAM roles, network placement, and scaling behaviour. The customer secures application code, secrets usage, and network policies such as security groups and VPC configuration. The customer monitors application health, configures alarms and logging, and performs incident response, capacity planning decisions, and lifecycle management of clusters or Fargate usage.

**Patching responsibilities:** AWS patches physical infrastructure and the virtualization layer across all ECS deployments. For ECS on EC2, AWS patches the hypervisor while the customer patches the EC2 instance operating systems, container runtimes on those instances, and all application images, libraries, and dependencies. For ECS on Fargate, AWS patches the underlying hosts, operating systems, and container runtime, while the customer remains responsible for updating container images, frameworks, and application code; there is no guest OS layer directly managed by the customer in Fargate.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Fargate
- Elastic Load Balancing
- Amazon VPC
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User"]
    DNS["Amazon Route 53 (DNS)"]
    ALB["Application Load Balancer"]
    ECS["Amazon ECS service"]
    TG["Target group (ECS tasks)"]
    VPC["Amazon VPC"]
    FARGATE["AWS Fargate or EC2 instances"]
    DB["Amazon RDS (database)"]
    LOGS["Amazon CloudWatch Logs"]

    U --> DNS
    DNS --> ALB
    ALB --> TG
    TG --> ECS
    ECS --> FARGATE
    ECS --> DB
    ECS --> LOGS
    ECS --> VPC
```

## 💡 Top 5 Features

- Runs containers using either AWS Fargate for serverless compute or Amazon EC2 instances for more control over the underlying hosts.
- Provides ECS services with desired count and deployment configuration so tasks are replaced when they fail, supporting resilient long-running applications.
- Supports task definitions that describe container images, CPU and memory requirements, environment variables, and IAM roles for clear, repeatable deployments.
- Integrates with Elastic Load Balancing target groups to register tasks dynamically, enabling load-balanced microservices inside a VPC.
- Supports Auto Scaling policies for services so the number of running tasks can increase or decrease based on metrics such as CPU usage or custom CloudWatch metrics.

## ✅ Top 5 Use Cases

- Running microservices-based applications where each service is packaged as one or more containers and exposed through an Application Load Balancer for HTTP traffic.
- Hosting internal line-of-business APIs inside a private VPC where security groups, IAM roles, and service-to-service networking policies are tightly controlled.
- Executing scheduled or event-driven batch workloads as short-lived tasks that start, process a job from a queue, and stop when complete to match bursty demand.
- Migrating existing containerized applications from self-managed orchestration to an AWS-native control plane while retaining control over EC2 worker nodes if needed.
- Running multi-tenant web applications that require isolated tasks, per-service scaling, and integration with AWS observability tools for operations teams.

## 🏗 Architecture Placement

Amazon ECS is a regional, VPC-integrated container orchestrator where tasks run on Fargate or EC2 capacity inside subnets. Traffic typically reaches ECS services through an Application Load Balancer or Network Load Balancer, with DNS often provided by Amazon Route 53. ECS tasks commonly call downstream services such as databases, caches, and queues, and emit logs and metrics to monitoring services. Failure boundaries include individual tasks, underlying container hosts when using EC2, and Availability Zones when designing cluster and load balancer placement.

## 🌍 5 Real-World Examples

- A retail platform runs its product catalog and checkout microservices on Amazon ECS with Fargate to handle variable traffic while operations teams avoid managing container hosts.
- A financial services firm deploys internal risk analysis APIs on Amazon ECS with EC2 launch type to align with strict host-level security controls and inspection tooling.
- A media company processes uploaded video files using ECS tasks triggered from a queue, allowing concurrent transcoding jobs without manual capacity management.
- A healthcare provider runs backend services for a patient portal on ECS behind an Application Load Balancer, distributing traffic across tasks in multiple Availability Zones.
- A logistics company uses ECS services to handle telemetry ingestion from vehicles, scaling tasks with demand and sending metrics and logs to centralized monitoring.

## 🎓 AWS Exam Clues

- Requirement to run Docker-compatible containers on AWS with choice between serverless Fargate and customer-managed EC2 worker nodes points to Amazon ECS.
- Scenario describing long-running containerized services behind an Application Load Balancer with desired task count and rolling deployments suggests using ECS services.
- Need for fine-grained IAM roles per task, with containers assuming roles without managing instance credentials, fits Amazon ECS task roles.
- When a question contrasts container orchestration options and emphasizes tight AWS integration without Kubernetes complexity, Amazon ECS is a likely candidate over Amazon EKS.
- A design where some workloads must be on EC2 for custom agents, while others should be serverless on Fargate, and both share one control plane, aligns with Amazon ECS.

## 📝 Quick Revision

> Amazon ECS is AWS’s native container orchestration service for running Docker-compatible workloads on either Fargate or EC2 capacity. Use it when you want tight AWS integration, flexible launch types, and managed scheduling for services or batch tasks. Consider trade-offs between Fargate and EC2 for cost, host control, failure domains, and operational responsibility.

## 🏷 Keywords

`Cluster` • `Task definition` • `Service scheduler` • `Task IAM role` • `Fargate launch type` • `EC2 launch type` • `Target group registration` • `Service Auto Scaling` • `Containerized microservices` • `Daemon or sidecar pattern` • `ECS agent` • `Capacity provider`
