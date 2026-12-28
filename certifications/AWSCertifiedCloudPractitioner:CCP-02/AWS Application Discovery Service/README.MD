# AWS Application Discovery Service

`AWS Application Discovery Service is a migration assessment tool that collects information about on-premises servers, applications, and their dependencies. It helps you understand current workloads before migrating them to AWS. The collected data is typically used by other migration planning tools to right-size, prioritize, and plan moves to the cloud.`

## 🗂 Resource Category

Migration and Transfer • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Discover on-premises servers and dependencies before migration = AWS Application Discovery Service"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the Application Discovery Service control plane, including the service APIs, data processing backend, and managed storage used for discovered metadata. AWS manages the availability, scalability, and patching of the service infrastructure, including the servers, storage, and networking that run the discovery platform. AWS also protects the underlying physical facilities, hardware, and virtualization layers where the service runs.

**Customer responsibilities:** The customer decides where and how to deploy discovery agents or connectors in their on-premises or hosted environments and remains responsible for those environments. The customer configures what data to collect, sets appropriate access permissions and credentials, and ensures that collection complies with internal policies and regulations. The customer must interpret the discovery results, validate them, and use them for migration planning, as well as secure and govern any exported reports or integrated tooling such as migration planning solutions.

**Patching responsibilities:** AWS patches and maintains the infrastructure and managed components that run AWS Application Discovery Service. The customer is responsible for patching and maintaining any installed discovery agents on on-premises servers, including the operating system and any required dependencies on those servers. For discovery connectors or virtual appliances deployed in customer-controlled environments, the customer is responsible for keeping the appliance images, guest operating systems, and local configurations up to date according to AWS guidance. There is no customer-accessible operating system within the managed service control plane, so those layers are patched by AWS.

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
    ONP["On-premises servers"]
    AG["Discovery agents / connectors"]
    ADS["AWS Application Discovery Service"]
    MH["AWS Migration Hub (planning)"]
    S3["Amazon S3 (reports/exports)"]
    MGN["AWS Application Migration Service"]

    ONP --> AG
    AG --> ADS
    ADS --> MH
    ADS --> S3
    MH --> MGN
```

## 💡 Top 5 Features

- Collects configuration and performance data from on-premises servers to support migration assessment and planning.
- Discovers server-to-server dependencies and communication patterns to help group applications for migration waves.
- Aggregates and stores collected metadata centrally in AWS for analysis and export.
- Integrates with AWS Migration Hub so discovered data can be used in a single migration planning dashboard.
- Supports export of discovery data for further analysis in external tools or spreadsheets when planning migrations.

## ✅ Top 5 Use Cases

- Building an inventory of on-premises servers and basic characteristics before deciding what to migrate to AWS.
- Identifying which servers communicate with each other so application teams can move tightly coupled systems together during migration.
- Estimating resource requirements in AWS by analyzing current on-premises utilization data collected by the service.
- Prioritizing migration waves by understanding which applications and servers are most complex or interconnected.
- Providing data-driven input into business cases for migration by exporting discovery results to reporting and analysis tools.

## 🏗 Architecture Placement

AWS Application Discovery Service sits in the assessment and planning phase of a migration architecture, receiving data from agents or connectors installed in on-premises or hosted environments. It sends summarized metadata to AWS Migration Hub and can export data to services such as Amazon S3 for additional analysis. It does not run application workloads itself; instead, it informs how and when those workloads will later be moved to services such as Amazon EC2 or managed databases. It operates as an AWS regional service, but it observes and catalogs resources that exist outside AWS.

## 🌍 5 Real-World Examples

- A retail company scans its data center with discovery agents to identify which point-of-sale servers talk to which databases before designing a phased migration.
- A healthcare provider uses AWS Application Discovery Service to collect performance data from clinical applications to right-size target Amazon EC2 instances.
- A financial services organization discovers dependencies between trading systems and reporting servers to ensure related components migrate together and minimize downtime.
- A public sector agency inventories legacy servers ahead of a consolidation program, using discovery exports to estimate how many workloads can move to AWS.
- A media company uses discovery data in AWS Migration Hub to group content management and transcoding systems into migration waves based on dependency and complexity.

## 🎓 AWS Exam Clues

- The scenario mentions discovering on-premises servers and applications before planning a migration to AWS.
- There is a requirement to map server-to-server dependencies to group applications into migration waves.
- The organization wants automated data collection about on-premises configurations and utilization rather than maintaining a manual CMDB.
- The question refers to integrating discovery data with a central migration planning dashboard such as AWS Migration Hub.
- The context is pre-migration assessment and inventory, which distinguishes this from services that perform the actual migration of servers or databases.

## 📝 Quick Revision

> AWS Application Discovery Service collects configuration, usage, and dependency data from on-premises servers to support migration assessment and planning. Use it when you need an evidence-based inventory and dependency map before moving workloads into AWS. Control access through IAM, and expect costs to be driven mainly by how extensively and how long you run discovery as part of migration projects.

## 🏷 Keywords

`on-premises discovery` • `migration assessment` • `server inventory` • `application dependencies` • `performance metrics collection` • `migration planning` • `AWS Migration Hub integration` • `discovery agents` • `discovery connectors` • `metadata export` • `pre-migration analysis` • `data center discovery`
