# AWS Application Discovery Service

`AWS Application Discovery Service helps you collect server, application, and dependency information from on-premises environments to plan migrations to AWS. It discovers configuration, performance, and connection data using agents, agentless collectors, or import. The collected data is typically used by migration planning tools to build migration waves and right-size target resources.`

## 🗂 Resource Category

Migration and Transfer • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "On-prem inventory + dependency mapping for migration planning = AWS Application Discovery Service"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the managed Application Discovery Service control plane, data collection endpoints, processing pipelines, and storage used for discovery metadata. AWS maintains and patches the underlying infrastructure, including physical hosts, networking, and any managed service components used to receive and store discovery data. AWS is responsible for protecting the service itself, including access controls on the service APIs and consoles within the AWS account boundary.

**Customer responsibilities:** The customer decides which on-premises servers to discover, installs and configures agents or agentless collectors when used, and manages network connectivity to AWS. The customer controls IAM permissions, access policies, and who can view or export discovery data, and remains responsible for validating and interpreting discovery results for migration plans. The customer must secure the on-premises environment, including operating systems, applications, and collected data at the source, and must integrate the data with migration tooling and change management processes.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and any managed components that run the Application Discovery Service back-end and data stores. The customer patches on-premises operating systems, hypervisors, and any hosts where discovery agents or collectors are deployed, and is responsible for updating those agents when new versions are released. There is no customer-managed AWS guest operating system layer for the service itself; customers only manage patching and maintenance for their own environments that participate in discovery.

## 🎯 Commonly Used With

- AWS Migration Hub
- AWS Application Migration Service
- AWS Database Migration Service
- AWS Identity and Access Management
- Amazon S3

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    ONPDC["On-premises data center servers"]
    AG["Discovery Agent / Agentless Collector"]
    VPN["AWS Direct Connect or VPN"]
    ADS["AWS Application Discovery Service"]
    MH["AWS Migration Hub"]
    S3["Amazon S3 (exported data)"]

    ONPDC --> AG
    AG --> VPN
    VPN --> ADS
    ADS --> MH
    ADS --> S3
```

## 💡 Top 5 Features

- Collects on-premises server metadata such as hostnames, CPU, memory, and operating system details to support right-sizing decisions for migration targets.
- Captures performance and utilization data that can be used to understand workload characteristics before moving to AWS.
- Discovers network connections and basic dependencies between servers to help group applications and plan migration waves.
- Supports multiple collection options, such as agents or agentless discovery, to accommodate different security and operational constraints in on-premises environments.
- Integrates with migration planning tools so discovered data can be viewed, analyzed, and exported for further assessment and design.

## ✅ Top 5 Use Cases

- Building an inventory of on-premises servers and their configurations to estimate the scope of a migration to AWS when no accurate CMDB exists.
- Understanding baseline CPU, memory, and network utilization of legacy applications to choose appropriately sized Amazon EC2 instances during migration planning.
- Identifying communication patterns and dependencies between application components to determine which servers should be migrated together to reduce downtime risk.
- Creating reports of discovered infrastructure and exporting them to storage or analysis tools to support migration business cases and sequencing decisions.
- Feeding a central migration hub with discovery data so multiple teams can coordinate and track application migration projects across an organization.

## 🏗 Architecture Placement

AWS Application Discovery Service sits in the migration and assessment layer, receiving data from on-premises agents or collectors over secure network connections into an AWS account. It typically connects upstream to migration orchestration tools, which consume the discovery data for planning and tracking. The service itself does not run within a customer VPC but integrates with account-level migration services and storage. It is used before or alongside actual migration tools that move workloads into AWS compute and database services.

## 🌍 5 Real-World Examples

- A financial services organization uses AWS Application Discovery Service to inventory hundreds of on-premises application servers so it can scope and prioritize migration waves.
- A healthcare provider collects performance metrics from legacy clinical systems to determine suitable EC2 instance families before moving the workloads to AWS.
- A retail company maps dependencies between its e-commerce front end, application servers, and databases to plan group migrations that minimize transaction downtime.
- A telecommunications provider exports discovery data to storage and analysis tools to validate which network management applications can be consolidated during migration.
- An education institution uses discovery information in a central migration hub to coordinate multiple teams moving departmental applications to AWS over several phases.

## 🎓 AWS Exam Clues

- On-premises migration assessment scenarios that mention discovering servers, utilization, and dependencies prior to migration often indicate AWS Application Discovery Service.
- Requirements to build a migration plan or group servers into application waves based on communication patterns point toward using discovery data rather than direct migration tools.
- Mentions of integrating with centralized migration tracking, while focusing on inventory and analysis rather than data transfer, align with Application Discovery Service and AWS Migration Hub.
- When a question describes poor or outdated CMDB data and asks how to build an accurate view of current workloads before moving to AWS, discovery tooling is usually appropriate.
- Scenarios separating discovery and planning activities from actual server or database migration suggest using AWS Application Discovery Service together with other migration services.

## 📝 Quick Revision

> AWS Application Discovery Service collects configuration, performance, and basic dependency information from on-premises environments to support migration planning. Use it when you need accurate workload visibility and grouping before selecting AWS targets or sequencing migrations. Consider network connectivity and agent deployment constraints, and remember that it provides assessment data rather than performing the actual migration.

## 🏷 Keywords

`on-premises discovery` • `migration assessment` • `server inventory` • `dependency mapping` • `performance data collection` • `application grouping` • `migration wave planning` • `agent-based discovery` • `agentless discovery` • `metadata export` • `migration hub integration` • `workload right-sizing`
