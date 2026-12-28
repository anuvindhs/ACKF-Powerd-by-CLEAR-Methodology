# AWS Audit Manager

`AWS Audit Manager is a managed service that automates collection and organization of evidence from AWS accounts and supported services to assess compliance against frameworks. It operates by mapping evidence to controls in prebuilt or custom frameworks and producing assessment reports. It typically fits into an AWS architecture as an account- or organization-level compliance and auditing tool that ingests data from logging and configuration services.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Evidence collection and framework-based assessments across accounts = AWS Audit Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Audit Manager control plane and the underlying AWS infrastructure, secures and patches the service platform and managed runtime, and provides integrations with other AWS services; AWS is responsible for the availability and security of the managed service infrastructure.

**Customer responsibilities:** The customer configures assessment frameworks and controls, grants IAM permissions and service-linked roles, configures and maintains the data sources (for example AWS Config and AWS CloudTrail), reviews and approves assessment findings and reports, stores or exports evidence, and implements remediation for noncompliant resources.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisor, and the managed Audit Manager service platform and runtime; guest operating system patching is not applicable to the managed service control plane; the customer patches any guest operating systems, runtimes, libraries, dependencies, and applications on resources that produce evidence (for example EC2 instances or on-premises systems).

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    SEC["Security team (reviewers)"]
    ORG["AWS Organizations"]
    IAM["AWS Identity and Access Management"]
    CFG["AWS Config"]
    CT["AWS CloudTrail"]
    AM["AWS Audit Manager"]
    S3["Amazon S3 (reports & evidence)"]
    SEC --> AM
    ORG --> AM
    IAM --> AM
    CFG --> AM
    CT --> AM
    AM --> S3
```

## 💡 Top 5 Features

- Automated evidence collection from supported AWS services and account resources for configured controls.
- Prebuilt audit frameworks with the ability to create and map custom frameworks and controls.
- Scheduled and continuous assessments that organize evidence against controls.
- Assessment report generation with evidence grouping and export capabilities.
- Integration with AWS Organizations to manage assessments across multiple accounts.

## ✅ Top 5 Use Cases

- Automating collection and organization of audit evidence to prepare for external compliance assessments.
- Running continuous control assessments across multiple AWS accounts using AWS Organizations.
- Mapping customer or industry compliance requirements to cloud resources and stored evidence.
- Providing auditors with compiled assessment reports and downloadable evidence packages.
- Correlating configuration and activity logs from AWS Config and CloudTrail into control evidence for reviews.

## 🏗 Architecture Placement

AWS Audit Manager is an account- or organization-level compliance service that runs within an AWS region and receives data from logging and configuration services. It normally ingests evidence from services such as AWS Config and AWS CloudTrail, is granted permissions via IAM or service-linked roles, and generates assessment reports that can be exported or stored in customer accounts. Depending on configuration it can operate across accounts using AWS Organizations. It does not directly remediate resources; remediation is performed by the customer or other automation.

## 🎯 Commonly Used With

```
- AWS Identity and Access Management
- AWS Organizations
- AWS Config
- AWS CloudTrail
- AWS Security Hub
```

## 🌍 5 Real-World Examples

- A financial services security team uses Audit Manager to collect and organize evidence for external auditors during a SOC 2 assessment, simplifying auditor access to evidence.
- A healthcare provider centralizes collection of control evidence across multiple AWS accounts to demonstrate alignment with internal HIPAA readiness processes.
- A government technology team maps configuration and logging data to controls and produces audit-ready reports for compliance reviews.
- A retail company consolidates evidence from AWS Config and CloudTrail to support PCI-related control assessments for payment systems.
- A software platform operator runs continuous assessments across development and production accounts to detect drift from defined security controls.

## 🎓 AWS Exam Clues

- Use when you need automated evidence collection and mapping to compliance controls rather than active remediation.
- Consider Audit Manager for organization-level assessments that require data from multiple accounts via AWS Organizations.
- Audit Manager integrates with AWS Config and CloudTrail to collect configuration and activity evidence for controls.
- Audit Manager produces assessment reports and evidence packages for reviewer download or export to storage.
- Audit Manager does not itself remediate noncompliant resources; remediation requires separate processes or automation.

## 📝 Quick Revision

> AWS Audit Manager automates collection and organization of compliance evidence and maps it to prebuilt or custom frameworks for assessments. Use it when you need centralized evidence collection across accounts and integrations with AWS Config and CloudTrail; ensure IAM permissions, organization setup, and evidence storage are configured and reviewed.

## 🏷 Keywords

`evidence collection` • `assessment` • `compliance frameworks` • `control mapping` • `assessment reports` • `AWS Organizations` • `AWS Config` • `AWS CloudTrail` • `service-linked role` • `evidence export` • `continuous assessment` • `audit evidence packages`
