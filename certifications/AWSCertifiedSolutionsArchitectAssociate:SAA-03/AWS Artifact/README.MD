# AWS Artifact

`AWS Artifact is a portal that provides on-demand access to select AWS compliance reports and security and compliance-related agreements. It delivers downloadable documents and self-service workflows rather than running application workloads. It typically sits alongside your AWS account and AWS Organizations governance processes to support audits and risk assessments.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Download AWS compliance reports and accept agreements = AWS Artifact"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the AWS Artifact service infrastructure, including the web portal, APIs, storage of provided compliance reports, and workflows for AWS-side agreements. AWS is responsible for the accuracy and lifecycle of the AWS-issued reports and documents that it publishes in Artifact. AWS maintains and patches the underlying hardware, networking, operating systems, and service platform that deliver the Artifact console and related APIs.

**Customer responsibilities:** The customer decides who in the account or organization can access AWS Artifact by configuring AWS Identity and Access Management (IAM) or AWS Organizations policies. The customer downloads, stores, and uses the Artifact documents appropriately within their own compliance program and is responsible for handling those documents according to internal security and regulatory requirements. The customer accepts or manages organization-level agreements (where supported), and must monitor Artifact for updated reports or documents needed for audits.

**Patching responsibilities:** AWS patches the physical infrastructure, network, operating systems, and AWS Artifact service code that runs the portal and APIs. There is no customer-managed operating system or runtime layer within AWS Artifact itself. The customer remains responsible for patching any systems, document repositories, or governance tools where downloaded Artifact reports are stored or integrated, and for updating their internal policies or controls based on the information contained in those documents.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS Organizations
- AWS Security Hub
- AWS Config
- Amazon S3

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Security/compliance officer"]
    C["AWS Management Console"]
    A1["AWS Artifact (Reports)"]
    A2["AWS Artifact (Agreements)"]
    S3["Amazon S3 (internal compliance repo)"]
    ORG["AWS Organizations"]
    IAM["AWS Identity and Access Management"]

    U --> C
    C --> A1
    C --> A2
    A1 --> S3
    U --> ORG
    U --> IAM

    U["Security/compliance officer"] --> C["AWS Management Console"]
    C --> A1
    C --> A2
    A1 --> S3
    U --> ORG
    U --> IAM
```

## 💡 Top 5 Features

- On-demand access to select AWS compliance reports helps audit and risk teams quickly obtain evidence without opening support cases.
- Centralized access to compliance documents for multiple AWS accounts in an organization supports consistent governance across environments when configured with AWS Organizations.
- Self-service workflows for certain AWS agreements, such as enterprise-level or compliance-related terms, reduce manual back-and-forth with AWS account teams.
- Fine-grained access control through IAM and, when applicable, AWS Organizations policies allows limiting who can view or download sensitive compliance reports.
- Versioned or updated documents within the portal allow customers to retrieve the latest available AWS-issued compliance materials when preparing for audits.

## ✅ Top 5 Use Cases

- Supporting internal or external audits where compliance teams need official AWS security and compliance reports to evidence the cloud provider's controls.
- Preparing regulatory submissions where risk and compliance staff must demonstrate how AWS manages parts of the infrastructure under the shared responsibility model.
- Centralizing AWS compliance documents in a secure internal repository by downloading reports from AWS Artifact into an organization-controlled storage location.
- Allowing a central governance team in a multi-account environment to review and manage AWS agreements at the organization level rather than on a per-account basis, where supported.
- Enabling security and compliance awareness training by providing staff with official AWS whitepapers or reports available through the Artifact portal as reference material.

## 🏗 Architecture Placement

AWS Artifact is an account- and organization-level portal that sits in the AWS control plane, accessed primarily through the AWS Management Console or APIs by humans or governance tooling. It does not run inside a VPC or process application traffic; instead, it provides documents and agreement workflows that support audits and compliance processes. Users typically download reports to internal repositories or document management systems and may control access using IAM and AWS Organizations. It interacts conceptually with security and governance services but is not in the runtime path of workloads.

## 🌍 5 Real-World Examples

- A financial services company’s risk team downloads AWS compliance reports from AWS Artifact to provide evidence to an external auditor assessing cloud-hosted trading systems.
- A healthcare provider’s compliance office uses AWS Artifact to access AWS security and compliance documentation required for internal risk assessments of patient data workloads.
- A government agency relies on AWS Artifact to retrieve updated AWS compliance reports before renewing authorization to operate for applications deployed on AWS.
- An online retailer’s central cloud governance team downloads AWS Artifact documents for multiple accounts, then stores them in a secure document management system to support periodic audits.
- A technology company’s security architecture group reviews AWS Artifact reports when designing new workloads to ensure alignment with the AWS side of the shared responsibility model.

## 🎓 AWS Exam Clues

- Scenario mentions auditors requesting official AWS compliance documentation or reports to evidence AWS controls rather than customer controls.
- Requirement focuses on understanding AWS responsibilities in the shared responsibility model for compliance, not on configuring runtime security controls or network settings.
- Need to centrally manage or access compliance reports across multiple AWS accounts in an organization using governance-oriented services.
- Use case is about downloading or referencing AWS compliance reports, not logging, monitoring, or enforcing security policies on workloads.
- Question distinguishes between tools that provide evidence and documents (AWS Artifact) versus tools that monitor or enforce security controls such as AWS Config or AWS Security Hub.

## 📝 Quick Revision

> AWS Artifact provides self-service access to select AWS compliance reports and certain security- and compliance-related agreements. Use it whenever auditors or compliance teams need official AWS documentation to support assessments or regulatory requirements. Design considerations include controlling access via IAM or AWS Organizations and planning how downloaded documents are stored, protected, and kept up to date in internal repositories.

## 🏷 Keywords

`compliance reports` • `audit evidence` • `security documentation` • `agreements management` • `governance portal` • `shared responsibility reference` • `regulatory support` • `risk assessments` • `control plane service` • `IAM access control` • `organization-wide governance` • `document download`
