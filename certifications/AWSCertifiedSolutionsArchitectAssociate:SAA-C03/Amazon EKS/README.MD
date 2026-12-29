# Amazon EKS

`Amazon EKS is a managed Kubernetes control plane that runs Kubernetes API servers and related components across multiple Availability Zones. It lets you run standard Kubernetes clusters on AWS using either self-managed EC2 worker nodes or AWS Fargate for serverless pods. It fits where you need orchestrated containers with Kubernetes APIs while offloading control plane operations to AWS.`

## 🗂 Resource Category

Containers • Compute

## 🧠 Exam Memory Hook

> **Think: "Managed Kubernetes control plane on AWS with EC2 or Fargate worker choice = Amazon EKS"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and patches the Amazon EKS control plane, including Kubernetes API servers, etcd storage, and related control plane components running on AWS-managed infrastructure. AWS manages the control plane’s underlying physical hardware, networking, and hypervisors, and performs control plane upgrades and security patches according to the selected Kubernetes version and support policy. AWS secures the control plane endpoints at the infrastructure level and integrates with AWS Identity and Access Management for cluster access when configured.

**Customer responsibilities:** The customer designs the cluster architecture, including VPC, subnets, security groups, and node placement, and decides whether to use self-managed EC2 worker nodes, managed node groups, or AWS Fargate profiles. The customer configures Kubernetes objects such as namespaces, Deployments, Services, Ingress, ConfigMaps, Secrets, and Role-Based Access Control (RBAC), and is responsible for application container images, registry usage, and image security. The customer must secure the workload and data by configuring IAM roles for service accounts, network policies when used, encryption options for cluster secrets where supported, and monitoring, logging, and backup strategies using integrated services.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, networking, and hypervisors hosting the EKS control plane, and applies patches and upgrades to the EKS-managed Kubernetes control plane components. For worker nodes running on Amazon EC2, AWS patches only the underlying host infrastructure and hypervisor while the customer remains responsible for the EC2 instance operating system, container runtime, installed packages, and node-level configuration. For AWS Fargate-based pods, AWS manages the underlying compute infrastructure and runtime platform while the customer is responsible for the container images, application code, libraries, and dependencies inside the containers. In all cases, the customer patches application-level components, container base images, and any additional software deployed in the cluster, and must plan cluster version upgrades and corresponding application compatibility testing.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Fargate
- Amazon VPC
- Amazon Elastic Container Registry
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User / Client"]
    DNS["Amazon Route 53 (DNS)"]
    ALB["Application Load Balancer"]
    EKS["Amazon EKS (control plane)"]
    NODES["EC2 worker nodes or AWS Fargate pods"]
    SVC["Kubernetes Service (ClusterIP/LoadBalancer)"]
    APP["Containerized application"]
    VPC["Amazon VPC"]

    U --> DNS
    DNS --> ALB
    ALB --> SVC
    SVC --> EKS
    EKS --> NODES
    NODES --> APP
    EKS --> VPC
    ALB --> VPC
    NODES --> VPC
```

## 💡 Top 5 Features

- Managed Kubernetes control plane that removes the need to install, scale, and operate Kubernetes masters, helping teams focus on workloads instead of cluster internals.
- Support for multiple compute options, including self-managed EC2 nodes, managed node groups, and AWS Fargate, so you can match cost and operational effort to workload needs.
- Deep integration with AWS Identity and Access Management for authentication and with IAM roles for service accounts to provide fine-grained permissions per Kubernetes workload.
- Multi-AZ control plane deployment to increase availability of Kubernetes APIs and cluster management functions within a Region when configured.
- Native support for standard upstream Kubernetes tooling and APIs, allowing portability of manifests and skills across environments and simplifying migration of existing Kubernetes workloads to AWS.

## ✅ Top 5 Use Cases

- Running microservices-based applications where Kubernetes features like Deployments, Services, and Ingress are required and traffic patterns are variable across multiple microservices.
- Hosting internal platforms or developer self-service clusters where teams need Kubernetes namespaces, RBAC, and common tooling without managing the control plane infrastructure.
- Migrating existing on-premises Kubernetes workloads to AWS while preserving Kubernetes APIs and deployment manifests but offloading control plane management to a managed service.
- Running stateful or latency-sensitive applications that need close control of node types, storage, and networking using EC2 worker nodes and Kubernetes storage integrations.
- Running spiky or smaller workloads on AWS Fargate-backed EKS pods to reduce node management overhead when right-sizing EC2 capacity would be complex.

## 🏗 Architecture Placement

Amazon EKS sits inside a VPC as the managed Kubernetes control plane that schedules and coordinates containers running on EC2 worker nodes or AWS Fargate. Traffic typically reaches applications through an external load balancer such as an Application Load Balancer or Network Load Balancer, which then routes to Kubernetes Services and Pods. EKS integrates with IAM for access control, with networking defined by VPC, subnets, and security groups, and often with CloudWatch or other tools for logging and metrics. Failure boundaries include the distinction between the regional EKS control plane, worker node groups, and individual pods or deployments, each of which can fail or scale independently when designed correctly.

## 🌍 5 Real-World Examples

- A retail company runs its checkout and catalog microservices on Amazon EKS with managed node groups, improving deployment consistency while offloading control plane operations to AWS.
- A financial services organization uses Amazon EKS with AWS Fargate for internal APIs, reducing node management while meeting security requirements through IAM roles for service accounts.
- A media streaming provider runs latency-sensitive streaming backends on Amazon EKS with EC2 worker nodes tuned for high network performance and fault isolation across Availability Zones.
- A healthcare analytics team uses Amazon EKS to orchestrate batch data-processing containers on EC2 Spot Instances, improving infrastructure utilization while keeping job coordination centralized.
- A telecommunications provider operates a multi-tenant internal platform on Amazon EKS where separate namespaces and RBAC isolate teams, and logging is aggregated through CloudWatch and other tools.

## 🎓 AWS Exam Clues

- Requirement for Kubernetes APIs and objects such as Deployments, Pods, and Services, combined with a desire to avoid managing Kubernetes control plane servers, points to Amazon EKS.
- Scenario mentioning choice between EC2 worker nodes and serverless pods for Kubernetes workloads, or integration with AWS Fargate for pods, strongly suggests Amazon EKS.
- Need to apply IAM roles directly to Kubernetes service accounts for fine-grained pod-level permissions within a cluster aligns with Amazon EKS features.
- When the question describes migrating existing Kubernetes clusters or manifests to AWS without rewriting them for a non-Kubernetes container platform, Amazon EKS is a likely fit.
- If the scenario emphasizes Kubernetes plus deep VPC integration and control over node types, security groups, and storage while offloading master node operations, consider Amazon EKS over other container services.

## 📝 Quick Revision

> Amazon EKS is the managed Kubernetes control plane service on AWS, letting you run Kubernetes workloads on EC2 worker nodes or AWS Fargate. Use it when you need standard Kubernetes APIs and orchestration but do not want to operate the Kubernetes masters yourself. Design considerations include how you provision worker compute (EC2 vs Fargate) and how you handle networking, security, and cluster and node failure domains across multiple Availability Zones.

## 🏷 Keywords

`Kubernetes control plane` • `Worker nodes` • `Managed node groups` • `AWS Fargate pods` • `Kubernetes API server` • `etcd storage` • `Kubernetes Ingress` • `Kubernetes Service` • `Cluster autoscaling` • `IAM roles for service accounts` • `Multi-AZ control plane` • `VPC CNI plugin`
