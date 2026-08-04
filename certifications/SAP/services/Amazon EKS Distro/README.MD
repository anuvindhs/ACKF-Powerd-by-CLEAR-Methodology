# Amazon EKS Distro

`Amazon EKS Distro is a Kubernetes distribution that packages the same tested Kubernetes binaries and AWS-maintained add-ons used by Amazon EKS. It is distributed as downloadable artifacts that customers install and run on customer-managed infrastructure, on AWS compute such as Amazon EC2, or at edge locations. It is used to build EKS-compatible clusters outside the AWS managed control plane to achieve consistency with Amazon EKS.`

## 🗂 Resource Category

Containers • Migration and Transfer

## 🧠 Exam Memory Hook

> **Think: "EKS-compatible Kubernetes binaries + Customer-run clusters on-prem or edge = Amazon EKS Distro"**

---

## 📖 Ownership

**Classification:** User Managed Service

**AWS responsibilities:** AWS publishes, maintains, and provides Amazon EKS Distro release artifacts, security advisories for the distribution, and version alignment information with Amazon EKS; AWS hosts the public distribution repositories and documentation. AWS does not operate or run customers' EKS Distro clusters and does not apply updates to customer-managed clusters. When EKS Distro is deployed on AWS infrastructure such as Amazon EC2, AWS is responsible for the underlying AWS physical infrastructure and hypervisor according to normal EC2 responsibilities.

**Customer responsibilities:** The customer installs, configures, operates, scales, secures, monitors, and upgrades EKS Distro clusters and the underlying compute (physical servers, VMs, or EC2 instances). The customer is responsible for OS and node lifecycle management, container runtimes, networking configuration, RBAC and IAM integration, node patching, cluster backups, observability, and applying EKS Distro updates published by AWS.

**Patching responsibilities:** AWS publishes patched Kubernetes binaries, add-ons, and release artifacts for EKS Distro but does not apply those patches to customer clusters; customers must plan and apply updates. For deployments on Amazon EC2, AWS patches the physical infrastructure and hypervisor; the customer patches the guest operating system, container runtime, installed libraries and dependencies, and customer applications. For on-premises or third-party cloud hypervisors, the customer patches physical hardware and hypervisor. EKS Distro itself (the distribution artifacts) is maintained and released by AWS, while runtime, OS-level, library, and application patching is the customer's responsibility.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    ADMIN["Cluster admin / CI/CD"]
    CTRL["EKS Distro control plane components"]
    WORK["Worker nodes (kubelet)"]
    LB["External load balancer"]
    REG["Container registry"]
    ADMIN --> CTRL
    CTRL --> WORK
    LB --> WORK
    WORK --> REG
```

## 💡 Top 5 Features

- Provides the same Kubernetes binaries and AWS-maintained add-ons used by Amazon EKS for release alignment.
- Distributes downloadable artifacts suitable for online and air-gapped (offline) installations.
- Enables customers to run a self-managed control plane and worker nodes with EKS-compatible components.
- Offers versioned release bundles and security advisories to help platform teams plan upgrades.
- Supports deployment on multiple infrastructures including on-premises servers, cloud VMs, and edge devices.

## ✅ Top 5 Use Cases

- Run Kubernetes on-premises with binaries aligned to Amazon EKS to ease migration and testing before moving to a managed EKS cluster.
- Deploy Kubernetes at edge locations or disconnected sites using downloadable artifacts for air-gapped environments.
- Provide a standardized Kubernetes platform for an organisation’s internal platform team to ensure compatibility with Amazon EKS.
- Build a self-managed Kubernetes offering for regulated workloads that require full control over nodes and the control plane.
- Create development and CI environments that mirror Amazon EKS versions while keeping clusters within the customer network.

## 🏗 Architecture Placement

Amazon EKS Distro is a self-managed Kubernetes distribution installed on customer-controlled compute (on-prem, VMs, EC2, or edge devices). Cluster administrators, CI/CD systems, and operators interact with the distribution to deploy workloads, and container registries and load balancers are typical integrations. It is not a managed control plane service; networking, node lifecycle, monitoring, and storage integration are configured by the customer.

## 🎯 Commonly Used With

```
- Amazon EC2
- Amazon EKS
- Amazon ECR
- Amazon S3
- Amazon VPC
```

## 🌍 5 Real-World Examples

- A financial institution deploys EKS Distro on on-prem servers to run regulated workloads while keeping data inside the corporate network and maintaining Kubernetes compatibility with Amazon EKS.
- A telecommunications operator uses EKS Distro at edge sites to run network functions where connectivity to managed cloud services is intermittent.
- A healthcare provider installs EKS Distro in an air-gapped data center to meet strict data residency and compliance requirements while using EKS-compatible tooling.
- A retail company runs EKS Distro on EC2 instances in a private VPC to build a self-managed platform that mirrors their Amazon EKS production clusters for testing.
- A technology platform team uses EKS Distro to provide standardized Kubernetes clusters across development, QA, and on-prem production environments for consistent tooling and processes.

## 🎓 AWS Exam Clues

- Choose EKS Distro when you need EKS-compatible Kubernetes but must run the cluster control plane and nodes yourself.
- Consider EKS Distro for air-gapped or offline deployments where managed Amazon EKS cannot be used.
- Customer is responsible for node OS, container runtime, libraries, and application patching; EKS Distro releases must be applied by the customer.
- EKS Distro provides alignment with Amazon EKS binaries; use it when compatibility with EKS tooling or versioning matters.
- Selecting EKS Distro implies additional operational overhead for upgrades, scaling, and high availability compared with a managed control plane.

## 📝 Quick Revision

> Amazon EKS Distro is a downloadable, self-managed Kubernetes distribution matching the binaries used by Amazon EKS and is installed on customer-managed infrastructure. Use it when you need EKS compatibility outside the AWS managed control plane, and plan for customer responsibility for node lifecycle, OS and runtime patching, and cluster upgrades.

## 🏷 Keywords

`Kubernetes distribution` • `EKS-compatible` • `Control plane components` • `kubelet` • `kube-proxy` • `Cluster lifecycle` • `Air-gapped deployment` • `Offline artifacts` • `Amazon ECR` • `Self-managed nodes` • `On-premises Kubernetes` • `Platform team`
