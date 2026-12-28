# AWS Fargate

`AWS Fargate is a serverless compute engine that runs containers without you managing EC2 instances or clusters of servers. You define CPU, memory, networking, and IAM for each task or pod while AWS provisions and scales the underlying compute. It is commonly used as the execution layer for Amazon ECS and Amazon EKS workloads inside a VPC.`

## 🗂 Resource Category

Compute • Containers

## 🧠 Exam Memory Hook

> **Think: "Run containers without managing servers or nodes = AWS Fargate"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying physical infrastructure, networking, and virtualization layer that provides compute capacity for Fargate tasks and pods. AWS manages the Fargate service control plane, capacity provisioning, and the container execution environment that runs on managed hosts. AWS is responsible for maintaining the Fargate platform software, including the host operating system on which customer containers execute and Fargate-specific agents and integrations.

**Customer responsibilities:** The customer defines and maintains task or pod definitions, container images, application code, and configuration such as CPU, memory, networking mode, and IAM roles. The customer secures and monitors workloads by configuring IAM policies, security groups, task roles, namespace and pod security (for EKS), and any application-level authentication and encryption. The customer is responsible for scanning and hardening container images, managing application logging and metrics, handling data protection requirements, and troubleshooting workload behavior.

**Patching responsibilities:** AWS patches the physical servers, networking, storage infrastructure, hypervisor, and the Fargate platform, including the host operating system and Fargate agents that run customer containers. The customer patches the container images they build, including the guest OS layer inside the image (if present), language runtimes, application frameworks, libraries, and the application itself. There is no customer-managed EC2 host to patch, but customers must still regularly rebuild and redeploy container images to apply security updates and dependency patches.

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
    U["User / Client"]
    LB["Application Load Balancer"]
    API["ECS Service (Fargate tasks)"]
    VPC["Amazon VPC"]
    SG["Security groups"]
    LOGS["Amazon CloudWatch (logs/metrics)"]
    DB["Amazon RDS or DynamoDB"]
    S3["Amazon S3 (assets or data)"]

    U --> LB
    LB --> API
    API --> VPC
    API --> DB
    API --> S3
    API --> LOGS
    LB --> SG
    API --> SG
```

## 💡 Top 5 Features

- Serverless container compute where AWS provisions and manages the underlying cluster capacity so you only define CPU and memory per task or pod.
- Per-task or per-pod resource sizing that lets you right-size compute for each workload without managing instance types.
- Tight integration with Amazon ECS and Amazon EKS to use the same orchestration features while changing only the compute launch type.
- Isolated tasks or pods running in your VPC using security groups and IAM roles for granular network and permissions control.
- Pay-as-you-go billing model based on requested vCPU and memory resources and task or pod running time, supporting bursty or variable workloads.

## ✅ Top 5 Use Cases

- Microservices APIs behind an Application Load Balancer where the team wants container orchestration but does not want to manage EC2 worker nodes.
- Event-driven background processing jobs that run as short-lived containers triggered through orchestration or scheduling and benefit from per-task billing.
- Migrating from on-premises containers to AWS while minimizing operations effort by avoiding management of EC2 clusters.
- Running periodic batch or data processing tasks in containers where resource needs vary and you want to avoid paying for idle EC2 capacity.
- Isolating multi-tenant workloads into separate tasks or pods with strict IAM roles and security groups for each tenant without operating dedicated nodes.

## 🏗 Architecture Placement

AWS Fargate sits as the compute layer underneath Amazon ECS services or Amazon EKS pods inside a VPC, replacing customer-managed EC2 worker nodes. Incoming traffic typically flows from clients through an Application Load Balancer or Network Load Balancer to ECS services whose tasks run on Fargate. Fargate tasks or pods then connect to downstream services such as databases, caches, or storage over VPC networking and are monitored via services like Amazon CloudWatch. It is regional and participates in the same VPC and security boundary design as other compute in that region.

## 🌍 5 Real-World Examples

- A retail platform runs its checkout and catalog microservices on ECS with Fargate to reduce node management and scale with seasonal traffic changes.
- A financial services team runs containerized risk calculation jobs on Fargate as scheduled tasks to avoid maintaining large batch compute clusters.
- A healthcare provider deploys an API on EKS using Fargate to simplify worker node operations while enforcing strict network segmentation for sensitive data access.
- A media company processes uploaded videos with containerized transcoding tasks on Fargate, scaling the number of concurrent jobs based on upload volume.
- A SaaS vendor isolates each customer into separate Fargate tasks with dedicated IAM roles and security groups to strengthen tenant isolation while keeping operations lean.

## 🎓 AWS Exam Clues

- Requirement to run containers for ECS or EKS without managing EC2 instances or Kubernetes worker nodes strongly points to Fargate as the compute choice.
- A scenario that emphasizes per-task or per-pod isolation with separate IAM roles and security groups often aligns with Fargate-backed workloads.
- If the question highlights minimizing operational overhead of cluster capacity management for container workloads, Fargate is a key candidate over EC2-based nodes.
- When variable or spiky container workloads need granular, usage-based compute billing instead of pre-provisioned instances, Fargate is often appropriate.
- If you must run privileged DaemonSets or need direct host-level control, Fargate is less suitable and EC2-based container nodes are more appropriate, which can appear as a contrasting clue.

## 📝 Quick Revision

> AWS Fargate provides serverless compute for containers so you run ECS tasks or EKS pods without managing EC2 worker nodes. Use it when you want container orchestration with minimal infrastructure operations and per-task or per-pod resource sizing. Consider trade-offs such as less host-level control compared to EC2, potential cost differences for steady workloads, and regional, VPC, and security group boundaries for resilience and security design.

## 🏷 Keywords

`serverless containers` • `ECS launch type` • `EKS Fargate profile` • `no worker nodes` • `per-task CPU and memory` • `task IAM role` • `pod IAM role` • `VPC networking` • `security groups` • `cluster capacity management` • `container images` • `usage-based compute billing`
