# AWS Outposts

`AWS Outposts is a managed service that delivers AWS-designed racks or servers to customer premises so selected AWS services and APIs can run locally. It extends the AWS control plane and networking constructs to on‑premises infrastructure, enabling consistent operations with the AWS Region. It is used at the edge of a hybrid architecture for workloads requiring local processing, low latency, or data residency.`

## 🗂 Resource Category

Compute • Storage

## 🧠 Exam Memory Hook

> **Think: "Low-latency on-premises AWS APIs + managed racks = AWS Outposts"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, delivers, installs, monitors, and maintains the Outposts hardware and the AWS-managed software components that implement the Outposts service and its integration with the AWS control plane; AWS is responsible for the physical infrastructure lifecycle, hardware replacement, and patching of AWS-owned firmware and managed Outposts software and service platform.

**Customer responsibilities:** The customer provides and secures the physical site (power, space, cooling), local network connectivity, and on‑premises connectivity to the selected AWS Region; the customer configures VPCs, subnets, security groups, IAM policies, EC2 instance images, storage configuration, application deployments, monitoring, and backups for resources they deploy on the Outpost, and is responsible for guest OS, application, and third‑party software maintenance and patching.

**Patching responsibilities:** AWS patches and maintains the Outposts physical infrastructure, firmware, and the AWS-managed service software that enables Outposts integration with the AWS Region; for EC2 on Outposts, AWS is responsible for the underlying infrastructure and hypervisor management, while the customer is responsible for patching guest operating systems, application runtimes, libraries, dependencies, and customer-deployed applications; any customer-managed appliances or third‑party software on site are patched by the customer.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["On-prem users"]
    LN["Customer network"]
    OP["AWS Outposts"]
    VPC["Amazon VPC (subnet on Outpost)"]
    EC2["Amazon EC2 (on Outpost)"]
    REG["AWS Region services"]
    U --> LN
    LN --> OP
    OP --> VPC
    VPC --> EC2
    OP --> REG
```

## 💡 Top 5 Features

- Delivers AWS-managed compute and storage hardware to customer premises for running supported AWS services locally.
- Extends Amazon VPC to on-premises subnets so VPC networking constructs and security groups can be used locally.
- Enables running EC2 instances and attaching EBS block storage on the Outpost when the service is configured and supported.
- AWS performs hardware lifecycle operations, monitoring, and maintenance for Outposts infrastructure.
- Integrates with IAM and AWS monitoring and management tools for centralized control and visibility.

## ✅ Top 5 Use Cases

- Run latency-sensitive applications that must execute close to on‑premises systems or devices while using familiar AWS APIs.
- Support data-residency or local-data-processing requirements by keeping data and compute on customer premises under AWS management.
- Migrate or extend existing AWS workloads to on‑premises hardware to maintain consistent tooling and IAM controls.
- Process large inbound data streams locally (for example from manufacturing or sensors) before sending selected data to the AWS Region.
- Host applications that require local network integration with on‑premises services while retaining central AWS management and monitoring.

## 🏗 Architecture Placement

AWS Outposts is deployed on customer premises and appears as on‑premises extension of an Amazon VPC; local clients and devices send traffic to resources hosted on the Outpost, while the Outpost maintains connectivity to an AWS Region control plane for management, updates, and optional regional services integration. Placement depends on available rack space, power, and network connectivity and is used where running supported AWS services locally is required.

## 🎯 Commonly Used With

```
- Amazon EC2
- Amazon EBS
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A financial institution runs trading analysis engines on Outposts to meet strict latency and regulatory data locality requirements while using existing AWS tooling for operations.
- A hospital processes medical imaging on Outposts to keep patient data on premises for compliance while sending summarized results to regional analytics services.
- A manufacturing plant runs control-plane-connected automation workloads on Outposts to reduce round-trip latency to on‑floor equipment while keeping centralized monitoring in AWS.
- A media production facility uses Outposts for local high-performance rendering and stores raw footage locally before transferring selected assets to the AWS Region for long-term storage.
- A telecommunications operator deploys network functions on Outposts at customer sites to provide managed compute close to subscriber equipment while integrating with the operator’s AWS-based management systems.

## 🎓 AWS Exam Clues

- Choose Outposts when you need AWS-managed hardware on customer premises for low latency or data residency with AWS API parity.
- Requirement for local VPC subnets and use of AWS networking constructs often indicates Outposts over a pure cloud solution.
- Strong dependence on reliable connectivity to an AWS Region is a key operational consideration for Outposts deployments.
- When the exam mentions AWS installing and physically maintaining racks or servers at customer sites, consider Outposts.
- Operational responsibility split (AWS manages hardware; customer manages guest OS and apps) is important when Outposts is an option.

## 📝 Quick Revision

> AWS Outposts delivers AWS-managed racks or servers to customer premises to run supported AWS compute and storage services locally. Use it for low-latency or data-residency workloads; ensure site readiness, reliable connectivity to the Region, and clear patching responsibilities between AWS and the customer.

## 🏷 Keywords

`hybrid cloud` • `on-premises` • `managed hardware` • `local EC2` • `EBS on Outpost` • `VPC extension` • `low latency` • `data residency` • `AWS control plane` • `physical installation` • `site readiness` • `AWS-managed infrastructure`
