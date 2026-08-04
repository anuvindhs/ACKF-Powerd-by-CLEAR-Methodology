# Amazon EKS Anywhere

`Amazon EKS Anywhere is a customer-deployed Kubernetes distribution and tooling set that enables creation and lifecycle management of Kubernetes clusters on customer-managed infrastructure. It provides AWS-supported release bundles and CLI tooling to install, upgrade, and validate clusters while remaining under customer operational control. It fits where organisations need Kubernetes on-premises, at the edge, or in environments with data residency or offline requirements while keeping compatibility with AWS EKS tooling and APIs where applicable.`

## 🗂 Resource Category

Containers • Management and Governance

## 🧠 Exam Memory Hook

> **Think: On-prem Kubernetes lifecycle + AWS-compatible tooling = Amazon EKS Anywhere**

---

## 📖 Ownership

**Classification:** User Managed Service

**AWS responsibilities:** AWS publishes and maintains the EKS Anywhere software distribution, release bundles, installation tools, documentation, and security advisories, and provides support and updates for those artifacts; AWS does not operate, host, or manage customer clusters or the underlying customer infrastructure.

**Customer responsibilities:** The customer deploys and operates the cluster control plane and worker nodes on their infrastructure, configures networking, storage, authentication, monitoring, and backups, applies EKS Anywhere releases and upgrades, secures node operating systems and container runtimes, and integrates the cluster with registries and CI/CD pipelines.

**Patching responsibilities:** AWS is responsible for patching and releasing EKS Anywhere artifacts and validated bundles, while the customer is responsible for patching the physical infrastructure, hypervisor (if used), guest operating systems, container runtimes, installed libraries and dependencies, and applications running on the cluster; the customer also applies EKS Anywhere software updates to their clusters when desired.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Internet users"]
    DEV["Developer workstation"]
    CI["CI/CD system"]
    ECR["Amazon ECR"]
    S3["Amazon S3"]
    EKSANY["Amazon EKS Anywhere"]
    LB["On-prem Load Balancer"]
    APP["Application Pods"]
    DEV --> CI
    CI --> ECR
    CI --> S3
    ECR --> EKSANY
    CI --> EKSANY
    U --> LB
    LB --> APP
    EKSANY --> APP
```

## 💡 Top 5 Features

- Provides a validated Kubernetes distribution and release bundles for customer-managed infrastructure to ensure consistent installs.
- Includes CLI tooling and Cluster API integrations for cluster creation, upgrades, and lifecycle management on-premises.
- Delivers curated add-on manifests and configuration examples for networking, storage, and observability components.
- Supports integration with external container registries and CI/CD pipelines for image delivery and deployment automation.
- Publishes security advisories and versioned artifacts so customers can plan and apply updates on their schedule.

## ✅ Top 5 Use Cases

- Run Kubernetes workloads on-premises to meet data residency, regulatory, or latency requirements while using AWS-compatible tooling.
- Operate clusters at edge locations or in disconnected environments where native AWS-hosted EKS is not available.
- Provide a consistent Kubernetes platform across hybrid environments to simplify developer tooling and CI/CD pipelines.
- Test and validate migrations from on-premises Kubernetes to Amazon EKS by using compatible release bundles and APIs.
- Host latency-sensitive services that require direct access to on-premises systems such as industrial control or legacy databases.

## 🏗 Architecture Placement

Amazon EKS Anywhere is deployed on customer-managed infrastructure (on-premises, data centre, or supported edge platforms) and provides the Kubernetes control plane and worker nodes under customer operation. CI/CD systems and container registries push images and manifests to the cluster, while optional integrations send metrics/logs to AWS services or on-prem observability tooling. It does not provide a cloud-hosted control plane; networking, storage, and node lifecycle remain in the customer's environment. Placement depends on the chosen infrastructure provider and connectivity to AWS services if used.

## 🎯 Commonly Used With

```
- Amazon ECR
- Amazon S3
- Amazon CloudWatch
- AWS Identity and Access Management
- Amazon EKS
```

## 🌍 5 Real-World Examples

- A bank deploys EKS Anywhere in its datacenter to run core transaction services that must remain within regulated premises while using CI/CD pipelines that mirror cloud workflows.
- A healthcare provider runs image-processing workloads on hospital-site clusters to meet patient data residency rules and reduce transfer latency to centralized systems.
- A retail chain operates clusters at regional distribution centres to process inventory and point-of-sale integrations with minimal dependence on public cloud connectivity.
- A telecommunications operator deploys EKS Anywhere at edge sites to host network functions that require local packet processing and low-latency access to physical network equipment.
- A government agency uses EKS Anywhere in an air-gapped environment to run containerised applications with strict isolation while reusing standard Kubernetes tooling and manifests.

## 🎓 AWS Exam Clues

- Choose EKS Anywhere when you need Kubernetes on customer-managed or disconnected infrastructure with AWS-supported tooling.
- Operational responsibility for nodes, networking, storage, and OS patching remains primarily with the customer.
- EKS Anywhere provides compatibility and release bundles but does not equal the AWS-managed control plane of Amazon EKS.
- Consider integration complexity for external services (registries, monitoring, identity) since connectivity to AWS services may be optional or restricted.
- Cluster lifecycle and upgrade planning must account for validated bundle versions and the customer's maintenance windows.

## 📝 Quick Revision

> Amazon EKS Anywhere is a customer-deployed Kubernetes distribution for on-premises and edge environments that provides AWS-published release bundles and lifecycle tooling. Use it when control of infrastructure, data residency, or offline operation is required; plan for customer responsibility for node patching, networking, storage, and operational integration with CI/CD and monitoring.

## 🏷 Keywords

`eks-anywhere` • `cluster lifecycle` • `eksctl-anywhere` • `Cluster API` • `on-prem Kubernetes` • `validated bundles` • `add-ons` • `bare metal` • `vSphere` • `registry integration` • `hybrid deployments` • `offline environments`
