# AWS Fargate

`AWS Fargate is a serverless compute engine for running containers without managing virtual machines or physical servers. It works with services such as Amazon ECS and Amazon EKS to launch and run containers based on task or pod definitions. It typically sits inside your Amazon VPC, providing isolated compute capacity for microservices, batch jobs, and other containerized workloads.`

## 🗂 Resource Category

Compute • Containers

## 🧠 Exam Memory Hook

> **Think: "Run containers without managing servers or clusters = AWS Fargate"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying physical infrastructure, networking hardware, and data center facilities for Fargate. AWS manages and patches the Fargate compute platform, including the cluster capacity, host operating systems, container runtime layer, and the control plane components that schedule Fargate tasks and pods. AWS is responsible for ensuring that the Fargate platform can integrate with supported services such as Amazon ECS and Amazon EKS and that the platform scales according to the configured service or task requirements.

**Customer responsibilities:** The customer defines and maintains container images, including application code, libraries, and dependencies, and is responsible for building and updating those images. The customer configures Amazon ECS task definitions or Amazon EKS pod specifications, networking (such as VPC, subnets, and security groups), IAM roles and permissions, environment variables, and secrets integration for workloads running on Fargate. The customer monitors application performance and logs, configures scaling behaviour in the orchestrator (such as ECS service auto scaling), and is responsible for securing data in transit and at rest at the application level and for overall workload compliance.

**Patching responsibilities:** AWS patches the physical hosts, network devices, Fargate platform software, host operating systems, and the container runtime stack that underpins Fargate tasks and pods. The customer updates and patches the container images they build, including the guest OS image within the container (if present), application runtimes, frameworks, and libraries included in the container. There is no direct access for the customer to patch the underlying host OS or hypervisor; those layers remain under AWS control, while application and image-level patching remain a customer responsibility.

## 🎯 Commonly Used With

- Amazon ECS
- Amazon EKS
- Amazon VPC
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or client app"]
    APIGW["Amazon API Gateway"]
    ALB["Application Load Balancer"]
    ECS["Amazon ECS (control plane)"]
    FG["AWS Fargate (tasks)"]
    VPC["Amazon VPC (subnets, security groups)"]
    DB["Amazon RDS (database)"]
    LOGS["Amazon CloudWatch (logs/metrics)"]

    U --> APIGW
    APIGW --> ALB
    ALB --> ECS
    ECS --> FG
    FG --> DB
    FG --> LOGS
    FG --> VPC
```

## 💡 Top 5 Features

- Runs containers without requiring you to provision or manage EC2 instances or container host clusters.
- Integrates with Amazon ECS and Amazon EKS so you can use familiar orchestration concepts like tasks, services, and pods while offloading infrastructure management.
- Provides task-level isolation by running each task or pod with its own compute capacity within your VPC, helping separate workloads from each other.
- Supports defining CPU and memory requirements per task or pod, allowing you to allocate resources per workload rather than per server.
- Works with AWS networking, logging, and security services so you can use security groups, IAM roles, and Amazon CloudWatch for running containerized applications.

## ✅ Top 5 Use Cases

- Running microservices-based applications where teams want container benefits without operating servers or container clusters.
- Hosting internal or external APIs in containers behind a load balancer, with compute capacity handled by Fargate.
- Processing batch or scheduled jobs in containers, where tasks run for a period and then stop without leaving idle servers.
- Running event-driven workloads where containers are started by messages, events, or queues via ECS or EKS integrations.
- Supporting proof-of-concept and development environments where teams want to focus on application containers instead of infrastructure setup.

## 🏗 Architecture Placement

AWS Fargate sits in the compute layer inside your Amazon VPC and provides the runtime environment for containers defined through Amazon ECS or Amazon EKS. Requests typically reach Fargate tasks through an Application Load Balancer, API Gateway, or service-to-service calls within the VPC. Fargate tasks or pods usually connect to data stores such as Amazon RDS, Amazon DynamoDB, or Amazon S3 and send logs and metrics to monitoring services such as Amazon CloudWatch. It is used when you want containerized workloads but do not want to manage or scale underlying servers or worker nodes.

## 🌍 5 Real-World Examples

- A retail company runs its product catalog and pricing microservices on AWS Fargate behind an Application Load Balancer, reducing the need to manage web servers.
- A financial services organisation processes daily risk calculations in containers on scheduled Fargate tasks, so compute capacity is only used during the processing window.
- A healthcare provider exposes a patient appointment API on Fargate through Amazon API Gateway, relying on container isolation and IAM roles for security controls.
- A media streaming platform runs a metadata processing pipeline on Fargate, where containers transcode thumbnails and update a database as new content is uploaded.
- A logistics company deploys small internal tools as containerized web apps on Fargate, allowing teams to roll out updates by pushing new container images without touching servers.

## 🎓 AWS Exam Clues

- Requirement to run containers without managing EC2 instances or Kubernetes worker nodes points to AWS Fargate instead of self-managed clusters.
- Scenario mentions Amazon ECS or Amazon EKS with a desire to avoid managing the underlying compute infrastructure, indicating the Fargate launch type.
- Need for per-task or per-pod CPU and memory sizing with containers, rather than sizing entire servers, is a common Fargate indicator.
- If the question highlights reducing operational overhead of patching container hosts while still using containers, Fargate is a likely option.
- When the organisation wants container isolation at the task or pod level inside a VPC but does not want direct access to the host operating system, Fargate fits well.

## 📝 Quick Revision

> AWS Fargate is a serverless compute engine for containers that works with Amazon ECS and Amazon EKS so you do not manage underlying servers or worker nodes. Use it when you want to run containerized applications with minimal infrastructure management and pay based on requested CPU, memory, and running time. Access control is handled with IAM roles and VPC networking, while you remain responsible for building and updating secure container images and application code.

## 🏷 Keywords

`serverless containers` • `ECS launch type` • `EKS Fargate profile` • `task-level isolation` • `no EC2 management` • `container runtime` • `VPC networking` • `task definitions` • `pod specifications` • `per-task CPU and memory` • `container images` • `orchestrator integration`
