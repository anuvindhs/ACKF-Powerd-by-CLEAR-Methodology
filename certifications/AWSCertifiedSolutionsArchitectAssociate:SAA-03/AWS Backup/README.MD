# AWS Backup

`AWS Backup is a centralized backup orchestration service for AWS resources and certain on-premises workloads. It lets you define backup plans, retention, and lifecycle policies and then applies them consistently across supported services. It focuses on policy-based backup management rather than storing data itself, relying on each underlying service’s native backup mechanisms.`

## 🗂 Resource Category

Management and Governance • Storage

## 🧠 Exam Memory Hook

> **Think: "Central policy-based backups across AWS services and accounts = AWS Backup"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the AWS Backup control plane, including APIs, consoles, schedulers, and policy engines. AWS manages the underlying infrastructure that runs the service and integrates with supported resources such as Amazon EBS snapshots, Amazon RDS backups, Amazon DynamoDB backups, and Amazon EFS backups according to each service’s model. AWS ensures that backup jobs initiated by AWS Backup use the appropriate native backup capabilities of each integrated service.

**Customer responsibilities:** The customer defines backup plans, schedules, retention, lifecycle rules, and vault access policies, and selects which resources are protected. The customer configures IAM permissions, tagging strategies, backup vault encryption settings, and cross-account or cross-Region copy settings where used. The customer monitors backup and restore jobs, validates that backups meet recovery objectives, tests restores, and responds to backup failures or configuration drift.

**Patching responsibilities:** AWS patches the physical infrastructure, network, and hypervisor layers used by AWS Backup, along with the managed service platform that executes backup policies and jobs. For underlying protected resources, AWS handles platform patching for managed services (for example, RDS engines according to its maintenance model), while the customer patches operating systems, runtimes, libraries, and applications running on resources such as Amazon EC2 instances. The customer is responsible for updating any automation, scripts, or workflows that invoke AWS Backup APIs, as well as client-side tools used on-premises with AWS Backup-integrated gateways, where applicable.

## 🎯 Commonly Used With

- Amazon RDS
- Amazon EBS
- Amazon DynamoDB
- Amazon EFS
- AWS Organizations

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS Organizations (management account)"]
    O1["AWS account A"]
    O2["AWS account B"]
    B["AWS Backup (backup plans)"]
    V1["Backup vault (primary Region)"]
    V2["Backup vault (copy in secondary Region)"]
    EC2A["Amazon EC2 (EBS volumes)"]
    RDSA["Amazon RDS (databases)"]
    DFSA["Amazon EFS (file systems)"]
    DDBA["Amazon DynamoDB (tables)"]
    EC2B["Amazon EC2 (EBS volumes)"]

    A --> B
    A --> O1
    A --> O2
    O1 --> EC2A
    O1 --> RDSA
    O1 --> DFSA
    O1 --> DDBA
    O2 --> EC2B

    B --> EC2A
    B --> RDSA
    B --> DFSA
    B --> DDBA
    B --> EC2B

    EC2A --> V1
    RDSA --> V1
    DFSA --> V1
    DDBA --> V1
    EC2B --> V1

    V1 --> V2
```

## 💡 Top 5 Features

- Centralized, policy-based backup plans let you schedule, retain, and lifecycle backups for multiple AWS services from a single place, reducing configuration drift across accounts.
- Tag-based resource selection allows you to automatically include newly created resources in existing backup plans, addressing scalability and governance constraints.
- Backup vaults with access policies and encryption settings provide isolation and security boundaries for backup data, helping meet compliance and least-privilege requirements.
- Cross-Region and cross-account backup copy capabilities support disaster recovery designs that require separation of duties and resilience across failure domains.
- Backup monitoring and job status reporting through the service and integrations with AWS monitoring services help operations teams detect failed or missed backups for critical workloads.

## ✅ Top 5 Use Cases

- Enforcing organization-wide backup policies for EC2, RDS, EFS, and DynamoDB in multiple accounts when a central platform team must prove consistent protection and retention.
- Designing disaster recovery for critical databases where backups need to be copied to a secondary Region and separate account to reduce blast radius concerns.
- Automatically protecting new production resources using tag-based plans when DevOps teams continuously create and terminate instances or databases.
- Implementing governance for backup access by placing backups in dedicated vaults with restrictive policies so operations staff cannot modify production resources directly.
- Standardizing backup schedules and retention for shared services environments where different applications share infrastructure but must follow common compliance rules.

## 🏗 Architecture Placement

AWS Backup operates at the account and, when configured, organization level as a control-plane service that orchestrates backups of supported resources in each Region. It receives configuration from administrators through APIs or the console to define backup plans, then calls underlying services such as EBS, RDS, EFS, and DynamoDB to create or restore backups. Backup data resides in service-specific storage locations such as snapshots or service-managed backups and is logically grouped in backup vaults for access control and lifecycle. It commonly interacts with AWS Organizations for policy propagation and with monitoring and logging services for visibility and auditing.

## 🌍 5 Real-World Examples

- A financial services platform uses AWS Backup to apply strict nightly backup and monthly retention policies across all production RDS databases in multiple accounts, simplifying audit reporting.
- A healthcare records system configures AWS Backup to create regular EBS volume backups of application servers and copy them to another Region, supporting disaster recovery planning.
- A retail analytics team uses AWS Backup to protect DynamoDB tables holding sales data, ensuring that accidental deletes can be recovered within defined retention windows.
- A telecommunications provider centralizes backup management for EFS file systems across its network operations accounts using AWS Backup, reducing manual job configuration.
- An education technology platform employs AWS Backup with tag-based plans to automatically onboard new EC2 instances into compliant backup schedules without per-resource changes.

## 🎓 AWS Exam Clues

- Scenario mentions a need for centralized, policy-based backups across multiple AWS services and accounts rather than configuring each service individually.
- Requirement calls for tag-based automatic inclusion of new resources in backup schedules, suggesting orchestration instead of manual snapshot scripts.
- Design asks for cross-Region and cross-account backup copies to reduce blast radius and support disaster recovery using native AWS integrations.
- Security or compliance requirement highlights isolated backup storage with its own access policies and encryption keys, pointing toward dedicated backup vaults.
- Operations team wants a consistent way to monitor backup status and compliance across many resource types without building custom orchestration tooling.

## 📝 Quick Revision

> AWS Backup provides centralized, policy-driven backup management for multiple AWS services and some on-premises workloads, using each service’s native backup mechanisms. Use it when you need consistent, tag-based, multi-account or multi-Region backup governance rather than ad hoc snapshots. Consider the design of backup vault boundaries and copy policies for resilience and cost, and ensure backup plans align with recovery objectives and compliance rules.

## 🏷 Keywords

`Backup plan` • `Backup vault` • `Tag-based backups` • `Cross-Region copy` • `Cross-account copy` • `Policy-based backups` • `AWS Organizations integration` • `Retention and lifecycle` • `Backup monitoring` • `Centralized governance` • `Service-integrated backups` • `Disaster recovery orchestration`
