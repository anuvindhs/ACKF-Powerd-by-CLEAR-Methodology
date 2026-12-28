# Amazon EKS Distro

`Amazon EKS Distro is a curated Kubernetes distribution built from the same open-source Kubernetes components used by Amazon EKS. It provides versioned Kubernetes builds that customers can run on their own infrastructure, including on-premises and other environments. It is typically used when organisations want Kubernetes consistency with Amazon EKS while retaining full control of the cluster environment.`

## 🗂 Resource Category

Containers

## 🧠 Exam Memory Hook

> **Think: "Run EKS-compatible Kubernetes yourself, outside AWS control plane = Amazon EKS Distro"**

---

## 📖 Ownership

**Classification:** User Managed Service

**AWS responsibilities:** AWS builds, tests, and publishes Amazon EKS Distro Kubernetes binaries and container images based on the same open-source components used by Amazon EKS. AWS provides versioned releases, documentation, and security advisories for the distribution artifacts. AWS maintains and patches the infrastructure hosting the public download repositories and image registries where EKS Distro artifacts are published.

**Customer responsibilities:** The customer is responsible for deploying Amazon EKS Distro onto their chosen compute infrastructure, configuring the control plane and worker nodes, and operating the full Kubernetes environment. The customer must design networking, storage, identity integration, and security controls, and is responsible for configuring backups, upgrades, monitoring, and cluster lifecycle. The customer must validate compatibility with workloads, manage cluster scaling, and handle incident response and recovery for their EKS Distro clusters.

**Patching responsibilities:** AWS is responsible for patching the infrastructure that hosts and serves Amazon EKS Distro artifacts and for releasing patched builds of the Kubernetes distribution. The customer is responsible for applying those patches by upgrading control-plane components, worker node images, and any supporting infrastructure where EKS Distro runs, including operating systems and container runtimes. Physical infrastructure, hypervisors, and guest operating systems underlying an EKS Distro deployment are patched by the party that owns or operates that environment, which is typically the customer or their on-premises or cloud provider.

## 🎯 Commonly Used With

- Amazon EKS
- Amazon EC2
- AWS Identity and Access Management
- Amazon VPC
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Developers and CI/CD"]
    G["Git repository"]
    P["CI/CD pipeline"]
    CP["Amazon EKS Distro (Kubernetes control plane)"]
    WN["Worker nodes (on-premises or cloud)"]
    SVC["Kubernetes services / applications"]
    NET["Network infrastructure (e.g., Amazon VPC or data center network)"]

    U --> G
    G --> P
    P --> CP
    CP --> WN
    WN --> SVC
    SVC --> NET

    U --> SVC
```

## 💡 Top 5 Features

- Provides a Kubernetes distribution built from the same open-source components used by Amazon EKS to support consistent behavior across self-managed and EKS clusters.
- Offers versioned and tested Kubernetes builds so platform teams can standardize on predictable cluster versions in multiple environments.
- Publishes artifacts as container images and binaries, allowing integration with existing provisioning, automation, and configuration tools.
- Includes cluster components aligned with Amazon EKS defaults, helping reduce divergence between on-premises and AWS-hosted Kubernetes environments.
- Supports running in customer-controlled environments, enabling Kubernetes use where a fully managed control plane like Amazon EKS is not feasible.

## ✅ Top 5 Use Cases

- Running Kubernetes clusters in on-premises data centers while keeping Kubernetes behavior closely aligned with Amazon EKS for hybrid deployments.
- Standardizing Kubernetes versions across multiple environments where some clusters use managed Amazon EKS and others must be self-managed.
- Meeting regulatory or data residency requirements that require workloads to run on infrastructure the customer fully controls while keeping Kubernetes aligned with AWS defaults.
- Building a Kubernetes platform for edge or remote locations where managed Amazon EKS is not available but operational consistency with AWS environments is desired.
- Testing Kubernetes upgrades and changes in a self-managed environment that mirrors Amazon EKS behavior before rolling changes to managed EKS clusters.

## 🏗 Architecture Placement

Amazon EKS Distro runs as the Kubernetes control plane and related components on infrastructure that the customer provisions, such as on-premises servers or cloud compute instances. Application traffic is sent to Kubernetes services and pods running on worker nodes that are joined to an EKS Distro cluster. It typically connects to networking, storage, identity, and observability systems chosen by the customer, including Amazon VPC and AWS services when deployed on AWS compute. It sits at the platform layer between the underlying infrastructure and containerized applications, forming a core part of the runtime environment for workloads.

## 🌍 5 Real-World Examples

- A financial services organisation runs trading risk analysis workloads on Amazon EKS Distro in its own data centers to keep data on-premises while aligning with its cloud EKS clusters.
- A healthcare provider uses Amazon EKS Distro on hospital data center servers to run clinical applications where local processing is required but Kubernetes standardisation is important.
- A retailer deploys Amazon EKS Distro on edge servers in large stores to run inventory and point-of-sale microservices where low-latency local processing is needed.
- A telecommunications company operates network function workloads on Amazon EKS Distro in regional facilities while using managed Amazon EKS in AWS Regions for management components.
- An education provider runs lab and research platforms on Amazon EKS Distro in campus data centers while using similar tooling and manifests as their Amazon EKS clusters in the cloud.

## 🎓 AWS Exam Clues

- Requirement mentions Kubernetes compatibility with Amazon EKS but running on customer-controlled or on-premises infrastructure, pointing toward Amazon EKS Distro rather than managed Amazon EKS.
- Scenario highlights the need to standardize Kubernetes versions and behavior across both AWS and non-AWS environments, suggesting EKS-aligned distributions instead of generic Kubernetes installs.
- Workload must run in locations where AWS managed Kubernetes control planes are not available, but exam text emphasizes consistency with EKS configuration defaults.
- Question distinguishes between using a fully managed Kubernetes control plane service and installing Kubernetes yourself; Amazon EKS Distro aligns with the self-managed option.
- Design discussion focuses on who manages control plane availability, upgrades, and patching; if the customer owns these for Kubernetes while still aligning with EKS, Amazon EKS Distro is relevant background knowledge.

## 📝 Quick Revision

> Amazon EKS Distro is a Kubernetes distribution built from the same open-source components used by Amazon EKS, intended for customer-managed clusters on their own infrastructure. It is appropriate when you need Kubernetes consistency with EKS in on-premises, edge, or other non-managed environments while retaining full operational responsibility. Consider who manages control planes and upgrades, how to integrate with networking and storage, and how failures in your underlying infrastructure affect cluster availability.

## 🏷 Keywords

`Kubernetes distribution` • `EKS compatible` • `self-managed control plane` • `on-premises Kubernetes` • `hybrid Kubernetes` • `cluster consistency` • `customer-operated clusters` • `Kubernetes binaries` • `container platform` • `infrastructure control` • `versioned releases` • `open-source components`
