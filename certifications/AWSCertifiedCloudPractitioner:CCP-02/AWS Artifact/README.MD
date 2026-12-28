# AWS Artifact

`AWS Artifact is a portal that provides on-demand access to AWS compliance reports and certain security and compliance documentation. It lets customers download audit artifacts such as reports and certificates, and manage some agreements with AWS. It mainly supports governance, risk, and compliance processes rather than running application workloads.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "On-demand AWS compliance reports and agreements = AWS Artifact"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and maintains the AWS Artifact web portal, backend services, storage of reports, and the infrastructure that generates and hosts the compliance artifacts. AWS manages IAM integration for accessing Artifact, service availability, and applies patches to the underlying hardware, networking, operating systems, and service platform. AWS is also responsible for producing and publishing its own compliance reports and attestation documents into AWS Artifact.

**Customer responsibilities:** The customer is responsible for configuring IAM identities and permissions that control who can access AWS Artifact and which documents they can download. The customer decides which reports to retrieve, how to store them after download, and how to use them in their own audit, risk, and compliance processes. Customers must ensure downloaded artifacts are handled, shared, encrypted, and retained in line with their internal security, legal, and regulatory policies.

**Patching responsibilities:** AWS patches the physical infrastructure, networking equipment, host operating systems, and managed service components that deliver the AWS Artifact console and APIs. There is no customer-managed operating system or runtime layer within AWS Artifact itself. Customers remain responsible for patching any systems, document repositories, governance tools, or applications where they store or process downloaded artifacts, as well as securing endpoints used to access the AWS Management Console.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS Organizations
- AWS Config
- AWS CloudTrail
- AWS Security Hub

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Compliance officer"]
    C["AWS Management Console"]
    A["AWS Artifact"]
    O["AWS Organizations (management account)"]
    S3["Amazon S3 (internal document store)"]

    U --> C
    C --> A
    A --> O
    A --> S3

    note over U,S3[User signs in to the AWS Management Console, accesses AWS Artifact to download audit reports, then stores them in an internal repository for audits]
```

## 💡 Top 5 Features

- Provides on-demand access to a curated set of AWS compliance reports such as audit certificates and assessment documents.
- Enables customers to review and accept certain AWS agreements and terms through a self-service interface when available for their account type.
- Integrates with AWS Identity and Access Management so access to sensitive compliance documents can be restricted by roles and policies.
- Centralises many AWS security and compliance artifacts in one place, reducing manual contact with AWS sales or support for standard documentation.
- Supports governance and audit workflows by allowing repeatable, self-service retrieval of updated AWS compliance documentation over time.

## ✅ Top 5 Use Cases

- Internal audit teams download AWS compliance reports to support annual IT audits and demonstrate AWS control coverage to auditors.
- Risk and compliance teams use AWS Artifact documents to perform vendor risk assessments and understand AWS security controls.
- Legal or procurement teams access agreements in AWS Artifact to review and accept updated AWS terms relevant to regulated workloads when provided.
- Security governance teams retrieve AWS compliance certifications to support regulatory filings or evidence packages for regulators.
- Consultants supporting cloud assessments use AWS Artifact reports as part of due diligence when evaluating AWS as a hosting environment for clients.

## 🏗 Architecture Placement

AWS Artifact operates at the account level and is accessed through the AWS Management Console or APIs as part of an organisation's governance and compliance tooling. Human users such as auditors or compliance officers typically sign in via IAM or AWS Single Sign-On (IAM Identity Center) and then navigate to AWS Artifact to retrieve documents. Downloaded artifacts are often stored in separate repositories or document management systems such as internal storage or Amazon S3, but Artifact itself does not host customer applications. It sits alongside other security and governance services, supporting evidence gathering rather than being in the runtime path of application traffic.

## 🌍 5 Real-World Examples

- A bank's compliance team downloads AWS audit reports from AWS Artifact to provide evidence to internal auditors reviewing the bank's cloud-hosted systems.
- A healthcare provider retrieves AWS compliance certifications from AWS Artifact to help justify using AWS for storing protected health information, in combination with their own controls.
- A retail company stores AWS Artifact reports in an internal governance repository so risk managers can reference them during periodic third-party risk assessments.
- A government agency's IT security office accesses AWS Artifact to review AWS control descriptions as part of a broader accreditation or authorization process for new cloud workloads.
- An education institution's procurement team uses AWS Artifact to obtain standard AWS compliance documentation requested in vendor due diligence questionnaires.

## 🎓 AWS Exam Clues

- Scenario mentions downloading AWS compliance reports or certificates directly from AWS without contacting support or sales.
- Requirement is to self-service access to AWS audit artifacts for internal or external auditors.
- Question focuses on governance, risk, and compliance documentation about AWS itself rather than monitoring customer resources.
- Need to support auditors who frequently request evidence of AWS certifications and assessments in a consistent format.
- Mention of accepting or managing certain AWS agreements in a compliance or legal context points toward AWS Artifact instead of operational services.

## 📝 Quick Revision

> AWS Artifact is a self-service portal for accessing AWS security and compliance reports and some agreements. Use it when auditors, regulators, or governance teams need official AWS documentation about AWS controls. Access is controlled by IAM, and costs are driven by the AWS services you use, not by simply downloading artifacts.

## 🏷 Keywords

`compliance reports` • `audit artifacts` • `certifications` • `attestation documents` • `agreements` • `governance` • `risk and compliance` • `evidence for auditors` • `self-service portal` • `AWS documentation` • `account-level access` • `IAM-controlled access`
