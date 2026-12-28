# AWS Backup

`AWS Backup is a fully managed service that centralizes and automates backup scheduling, retention, and lifecycle policies across supported AWS resources. It uses backup plans and vaults to protect data in services such as Amazon EBS, Amazon RDS, Amazon DynamoDB, and others. It typically sits at the account or organization management layer, orchestrating backups for resources running in your regions and VPCs.`

## 🗂 Resource Category

Management and Governance • Storage

## 🧠 Exam Memory Hook

> **Think: "Central backup policies across AWS services = AWS Backup"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the AWS Backup control plane, including backup plan orchestration, backup vault infrastructure, backup job management, and service APIs. AWS manages the durability and availability of backup data stored in AWS-managed backup vaults and underlying storage infrastructure. AWS maintains and patches the physical infrastructure, networking, and managed platform components that deliver backup, restore, and policy capabilities.

**Customer responsibilities:** The customer chooses which resources to protect, defines backup plans, schedules, retention policies, and lifecycle rules, and assigns resources to those plans. The customer configures IAM policies, AWS Organizations integrations, encryption settings, and access controls for backup vaults, as well as monitoring backup job status and addressing failed backups or restores. The customer must validate restores, incorporate backups into their business continuity and disaster recovery strategy, and ensure compliance with internal and external data protection requirements.

**Patching responsibilities:** AWS patches the underlying physical servers, storage systems, networking, and managed control plane that provide AWS Backup functionality. There is no guest operating system exposed for AWS Backup itself, so OS-level patching within the service is handled by AWS and is not visible to the customer. Customers remain responsible for patching operating systems, databases, applications, and data on the protected resources (such as Amazon EC2 instances or self-managed databases) because AWS Backup only orchestrates and stores backups; it does not patch or update the backed-up workloads. Customers are also responsible for updating any automation that uses AWS Backup APIs or events.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon RDS
- Amazon DynamoDB
- AWS Organizations
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    M["Admin or backup operator"]
    C["AWS Management Console / CLI / SDK"]
    B["AWS Backup (backup plans and policies)"]
    V["Backup vaults"]
    EBS["Amazon EBS volumes"]
    RDS["Amazon RDS databases"]
    DDB["Amazon DynamoDB tables"]
    ORG["AWS Organizations (multiple accounts)"]

    M --> C
    C --> B
    B --> EBS
    B --> RDS
    B --> DDB
    B --> V
    ORG --> B

    EBS --> V
    RDS --> V
    DDB --> V
```

## 💡 Top 5 Features

- Centralized backup plans let you define schedules, retention, and lifecycle rules in one place and apply them across many supported AWS resources.
- Backup vaults provide logically isolated storage for recovery points, supporting access control and encryption configuration for backup data.
- Cross-account and cross-Region backup capabilities can be configured to copy recovery points for improved resilience and compliance needs.
- AWS Backup integrates with AWS Organizations so you can enforce backup policies and governance across multiple AWS accounts from a central management account.
- Backup monitoring and job status reporting in AWS Backup help you track backup and restore operations and respond to failures or anomalies.

## ✅ Top 5 Use Cases

- Implementing organization-wide backup policies so that all production databases, volumes, and tables follow consistent schedules and retention rules.
- Meeting regulatory or internal compliance requirements by centrally managing and auditing backups of critical workloads across multiple AWS accounts.
- Protecting application data on Amazon EBS, Amazon RDS, and Amazon DynamoDB without building custom backup scripts for each service.
- Creating cross-Region or cross-account copies of backups to support disaster recovery strategies and separation of duties.
- Standardizing backup management for new projects so that teams attach resources to predefined backup plans rather than designing their own backup processes.

## 🏗 Architecture Placement

AWS Backup operates at the account or organization management layer and orchestrates backups for supported resources that run within your AWS regions and VPCs. Administrators interact with it through the console, CLI, or APIs to define backup plans and manage backup vaults. It connects to underlying services like Amazon EBS, Amazon RDS, and Amazon DynamoDB to create and store recovery points in vaults. Other governance services such as AWS Organizations and IAM typically control how policies and permissions are applied around AWS Backup.

## 🌍 5 Real-World Examples

- A financial services provider uses AWS Backup to enforce daily backups of all production RDS databases and EBS volumes, helping meet internal audit and retention requirements.
- A healthcare organization configures cross-Region copies of backups for patient record systems using AWS Backup to support disaster recovery objectives.
- A retail company standardizes project onboarding by requiring all new DynamoDB tables and RDS instances to be tagged and automatically associated with central AWS Backup plans.
- A telecommunications provider uses AWS Backup to centrally monitor backup job status across multiple accounts, enabling operations teams to quickly identify failed jobs.
- An education technology platform uses AWS Backup to manage long-term retention of course content database backups, helping to satisfy data retention policies.

## 🎓 AWS Exam Clues

- The scenario mentions a single place to define and enforce backup policies and schedules across many AWS services and accounts.
- There is a requirement to use backup vaults, recovery points, or cross-Region backup copies without building custom scripts.
- The question emphasizes governance or compliance for backups across multiple AWS accounts using AWS Organizations.
- You see a need to protect data on services like Amazon EBS, Amazon RDS, and Amazon DynamoDB through coordinated backups rather than application-level exports.
- The requirement is to centrally monitor backup and restore jobs for AWS resources as part of a backup and disaster recovery strategy.

## 📝 Quick Revision

> AWS Backup is a managed service that centralizes configuration and automation of backups across supported AWS resources using backup plans and vaults. Use it when you need consistent, policy-driven backups, cross-account or cross-Region copies, and centralized visibility rather than custom per-service scripts. Costs are mainly driven by the amount of backup storage, the number of backup copies, and backup operations you configure.

## 🏷 Keywords

`backup plans` • `backup vaults` • `recovery points` • `cross-Region backup` • `cross-account backup` • `centralized backup` • `policy-based backup` • `backup monitoring` • `AWS Organizations integration` • `backup governance` • `data protection` • `disaster recovery`
