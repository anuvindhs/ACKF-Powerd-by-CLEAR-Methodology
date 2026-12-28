# Service Quotas

`Service Quotas is an AWS management service that lets you view and manage the quotas (service limits) for your AWS services in one place. It provides a central console and API to see default quotas and request increases where supported. It is typically used at the account or organization level to prevent hitting unexpected limits in production workloads.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "View and request AWS service limit increases in one place = Service Quotas"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the Service Quotas control plane, including the web console, APIs, underlying infrastructure, data storage, and integrations with other AWS services. AWS maintains the catalog of supported service quotas and their default values, and manages how quota data is synchronized from each integrated service. AWS patches the infrastructure, operating systems, and runtimes that power Service Quotas and handles availability, durability, and scalability of the managed service.

**Customer responsibilities:** The customer decides which services to monitor, reviews the displayed quotas, and plans capacity so applications do not exceed limits. The customer submits and tracks quota increase requests where allowed, and validates that increased quotas match their security, governance, and budget policies. Customers also integrate quota awareness into deployment pipelines, monitoring, and operations processes, and control access through AWS Identity and Access Management so only authorized users can view or change quotas.

**Patching responsibilities:** AWS patches all physical infrastructure, hypervisors, operating systems, and service runtimes that host Service Quotas because it is a fully managed control-plane service. There is no customer-managed guest operating system or application stack inside Service Quotas itself. Customers remain responsible for patching the operating systems, runtimes, libraries, and applications of their own workloads whose usage is constrained by the quotas that Service Quotas displays. If customers build automation around Service Quotas, they must patch any custom code or tools used for that automation.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS Organizations
- Amazon CloudWatch
- AWS CloudFormation
- AWS Support

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Cloud engineer"]
    Q["Service Quotas"]
    S1["Amazon EC2 (workloads)"]
    S2["Amazon RDS (databases)"]
    S3["Amazon VPC (networking)"]
    CF["AWS CloudFormation (stacks)"]
    CW["Amazon CloudWatch (monitoring)"]
    U --> Q
    Q --> S1
    Q --> S2
    Q --> S3
    CF --> S1
    CF --> S2
    CW --> S1
    CW --> S2
    CW --> S3
```

## 💡 Top 5 Features

- Centralized view of many AWS service quotas so teams can see key limits for an account without visiting each individual service console.
- Integration with AWS Identity and Access Management so you can control who can view quotas and who can request or manage quota increases.
- Support for programmatic access through APIs and SDKs, enabling automation and integration of quota checks into deployment pipelines and tools.
- Ability to request quota increases for supported services directly from the Service Quotas console or API instead of opening a separate support case for each one.
- Quota change history views for supported quotas so you can review when specific limits were modified for audit or troubleshooting purposes.

## ✅ Top 5 Use Cases

- Planning capacity for a new production launch by reviewing current quotas on services like Amazon EC2, Amazon RDS, and Amazon VPC and requesting necessary increases in advance.
- Preventing deployment failures by integrating quota checks into CI/CD pipelines so large rollouts do not exceed quotas such as API call rates or resource counts.
- Supporting governance and risk management by giving central platform or cloud teams a single place to monitor quotas across accounts and services.
- Preparing for seasonal traffic peaks by verifying and increasing relevant quotas before marketing campaigns, retail events, or registration deadlines.
- Supporting multi-account strategies by using Service Quotas alongside AWS Organizations to standardize how quota management is handled across accounts.

## 🏗 Architecture Placement

Service Quotas operates at the account level and, when integrated, can be used across an AWS organization, acting as a control-plane service that consults and manages quotas for many other AWS services. Users access it through the AWS Management Console, CLI, or SDKs, and it in turn communicates with underlying services to retrieve quota information and submit increase requests. It does not sit in the data path of applications; instead it supports planning, governance, and operations for workloads running on services such as Amazon EC2, Amazon RDS, and Amazon VPC. It is typically used by cloud operations, platform, security, and finance teams to avoid hitting unexpected limits.

## 🌍 5 Real-World Examples

- A retail company preparing for a large sales event reviews Amazon EC2, Amazon RDS, and Elastic Load Balancing quotas in Service Quotas to ensure their infrastructure can scale to expected demand.
- A financial services organization uses Service Quotas to standardize quota review processes across multiple accounts, helping governance teams reduce the risk of outages caused by hitting limits.
- A university IT department checks Service Quotas before launching a new online learning platform so they can request increases for database and network quotas ahead of semester start.
- A healthcare provider integrates Service Quotas with internal tools so platform engineers can quickly see whether production issues might be related to hitting API or resource limits.
- A media streaming company uses Service Quotas during capacity planning sessions to track quota increases requested for core services supporting live event broadcasts.

## 🎓 AWS Exam Clues

- The scenario mentions AWS service limits or quotas and needing a single place to view or manage them across services and accounts.
- The question asks how to request a higher service limit without manually opening a support case for each individual service.
- A cloud governance or platform team needs visibility into account-level technical limits to plan capacity for new workloads or upcoming peak events.
- An automation or CI/CD pipeline needs an API-based way to check quotas before creating large numbers of resources to avoid deployment failures.
- The scenario contrasts understanding or raising limits on existing services (Service Quotas) versus controlling spend or budget alerts, which would point to billing services instead.

## 📝 Quick Revision

> Service Quotas provides a central, managed way to view and manage many AWS service limits for your account. Use it when planning capacity, standardizing governance, or requesting quota increases without manually opening separate support cases. Access is controlled with AWS Identity and Access Management, and there are no direct usage-based charges for just viewing quotas, though any requested increases may enable larger workloads whose underlying services incur normal costs.

## 🏷 Keywords

`service limits` • `quotas dashboard` • `limit increase requests` • `account-level governance` • `quota APIs` • `capacity planning` • `quota history` • `AWS IAM permissions` • `multi-account strategy` • `control plane` • `quota automation` • `AWS Organizations`
