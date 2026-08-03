# AWS Artifact

`AWS Artifact is a self-service portal that provides on-demand access to AWS compliance reports, security and compliance documents, and contractual agreements. It operates as an account- and organization-level document repository that customers and auditors can use to retrieve AWS-generated artifacts and manage agreements. It typically sits alongside identity and governance controls to support audit and compliance workflows.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Need AWS-generated audit documents + account/organization access = AWS Artifact"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the AWS Artifact portal and the underlying service platform, stores and publishes AWS-generated compliance reports and agreement documents, and secures the service infrastructure and access endpoints. AWS is responsible for maintaining the integrity of the official documents it provides and for availability of the Artifact service according to its service model. AWS does not manage customer downloads, local storage, or customer-side handling of the documents.

**Customer responsibilities:** The customer configures access to AWS Artifact using AWS Identity and Access Management and AWS Organizations, requests or downloads required documents, retains and distributes artifacts to auditors or internal stakeholders, and uses collected documents as part of their compliance evidence. The customer must secure downloaded copies, monitor access through auditing services such as AWS CloudTrail, and ensure any customer-supplied evidence or attestations are managed and maintained within their environment.

**Patching responsibilities:** AWS patches and maintains the underlying physical infrastructure and the AWS Artifact service platform. There is no guest operating system or customer-managed runtime to patch for the Artifact portal; customers are responsible for patching their own systems, applications, and any storage where they retain downloaded artifacts.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Compliance officer"]
    IAM["AWS Identity and Access Management"]
    ART["AWS Artifact"]
    ORG["AWS Organizations"]
    S3["Amazon S3 (report storage)"]
    U --> IAM
    IAM --> ART
    ORG --> ART
    ART --> S3
```

## 💡 Top 5 Features

- Self-service access to AWS-generated compliance reports and security documentation.
- Management of contractual agreements and acceptance workflows between customer and AWS.
- Support for organization-level access when AWS Organizations is used.
- Downloadable artifacts for sharing with auditors and internal compliance teams.
- Access control integration with AWS Identity and Access Management.

## ✅ Top 5 Use Cases

- Provide auditors with downloadable AWS-generated compliance reports during an external audit engagement.
- Centralise retrieval of security and compliance documentation for an internal compliance program.
- Manage and accept contractual compliance agreements with AWS through a documented workflow.
- Enable security operations teams to collect official AWS artifacts and store them in secure customer storage for retention.
- Support regulatory assessments by supplying AWS evidence to third-party assessors or regulators.

## 🏗 Architecture Placement

AWS Artifact is an account- and organization-level service used by compliance or security teams; users and auditors access it through the AWS Management Console or APIs gated by IAM. It commonly integrates with AWS Organizations for centralized access and with CloudTrail or AWS Config for auditing access and actions. Artifact provides documents which customers typically download and store in their own systems such as Amazon S3 or internal repositories.

## 🎯 Commonly Used With

```
- AWS Identity and Access Management
- AWS Organizations
- AWS CloudTrail
- AWS Config
- Amazon S3
```

## 🌍 5 Real-World Examples

- A bank compliance team downloads AWS-generated audit reports to support a regulator's request for documentation.
- A healthcare provider retrieves contractual agreements and security documentation to evaluate data processing controls for patient data.
- A retail company centralises AWS compliance artifacts to share with an external PCI reviewer during an assessment.
- A government contractor collects official AWS evidence from Artifact to include in a supplier security package for procurement review.
- A technology company uses Artifact to gather AWS security documentation and then archives the documents in an internal records system for ongoing compliance.

## 🎓 AWS Exam Clues

- Used when the requirement is to obtain AWS-generated compliance documents or contractual agreements rather than runtime telemetry.
- Choose AWS Artifact for audit evidence retrieval and agreement management at the account or organization level.
- Remember to combine Artifact with IAM controls and CloudTrail for access governance and auditing of document access.
- Artifact provides documents to download; storing, retention, and distribution are customer responsibilities.
- Artifact is not a continuous monitoring tool; it supplies point-in-time or periodic compliance artifacts.

## 📝 Quick Revision

> AWS Artifact is a self-service portal for obtaining AWS-generated compliance reports and managing contractual agreements. Use it when auditors or compliance teams need official AWS documentation; ensure IAM controls, access logging, and customer-side storage and retention are configured.

## 🏷 Keywords

`compliance reports` • `audit artifacts` • `agreements` • `self-service portal` • `downloadable evidence` • `organization-level access` • `IAM access control` • `audit readiness` • `document repository` • `account-level access` • `access logging` • `report retention`
