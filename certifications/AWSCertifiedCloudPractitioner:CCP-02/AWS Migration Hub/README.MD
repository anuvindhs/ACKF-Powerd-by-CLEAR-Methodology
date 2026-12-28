# AWS Migration Hub

`AWS Migration Hub is a central service for discovering, assessing, planning, and tracking application migrations to AWS. It acts as a single place to view migration progress across multiple AWS and partner migration tools. It helps teams coordinate large migration projects without replacing the underlying migration services they use.`

## 🗂 Resource Category

Migration and Transfer • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Single dashboard to discover, plan, and track application migrations = AWS Migration Hub"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the AWS Migration Hub control plane, including its APIs, consoles, monitoring of the service infrastructure, and storage for service metadata. AWS manages and patches the underlying physical servers, networking, and service platform that power Migration Hub and its integration endpoints. AWS is also responsible for the security of the AWS cloud infrastructure where Migration Hub runs, including the hypervisor and managed runtime layers used by the service.

**Customer responsibilities:** The customer configures which accounts, Regions, and migration tools integrate with AWS Migration Hub and decides which applications and servers to import and track. The customer manages IAM access, tagging, grouping of resources into applications, and how discovery data is collected (for example, through discovery tools) and interpreted for planning. The customer remains responsible for securing migrated workloads themselves, validating migration plans, running the actual migration tools, and monitoring business outcomes such as performance and cutover success.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, hypervisor, and managed service components that provide the AWS Migration Hub platform. Because Migration Hub is a managed, serverless-style control service, customers do not manage or patch operating systems or runtimes within the service. Customers are responsible for patching operating systems, middleware, and applications on their own servers and instances that are being discovered, assessed, or migrated, as well as any migration agents or tools they install on-premises or in their environments.

## 🎯 Commonly Used With

- AWS Application Migration Service
- AWS Database Migration Service
- AWS Application Discovery Service
- AWS Identity and Access Management
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["On-premises environment"]
    DC["Discovery tools / agents"]
    MH["AWS Migration Hub"]
    AM["AWS Application Migration Service"]
    DMS["AWS Database Migration Service"]
    VPC["Amazon VPC (target environment)"]
    EC2["Amazon EC2 (migrated servers)"]
    RDS["Amazon RDS (migrated databases)"]

    U --> DC
    DC --> MH
    MH --> AM
    MH --> DMS
    AM --> EC2
    DMS --> RDS
    EC2 --> VPC
    RDS --> VPC
```

## 💡 Top 5 Features

- Provides a central dashboard to view the status and progress of application migrations across multiple AWS and partner tools.
- Supports collecting and displaying discovery data about on-premises servers and applications to help with migration assessment and planning.
- Groups servers and resources into logical applications so teams can plan and track migration at the application level instead of individual servers.
- Integrates with migration services such as server and database migration tools so that Migration Hub can show their task status in one place.
- Helps teams coordinate and sequence migration waves by giving visibility into what has been migrated and what remains outstanding.

## ✅ Top 5 Use Cases

- Coordinating a large portfolio migration where many applications are being moved to AWS and leadership needs a single view of progress.
- Helping a project team understand existing on-premises servers and group them into applications before deciding which migration strategy to use.
- Tracking the cutover status of application servers replicated with a server migration service so stakeholders can see when each application goes live on AWS.
- Providing a central place for migration program managers to monitor database migration tasks performed with a database migration service.
- Supporting a cloud adoption program where multiple business units and tools are used, but management wants consistent reporting and planning in one console.

## 🏗 Architecture Placement

AWS Migration Hub sits at the management and planning layer of an AWS architecture, above the actual compute, database, and networking resources being migrated. It typically receives data from discovery tools and integrated migration services and then presents migration status and insights through the AWS console or APIs. It does not host workloads itself but connects to services that perform discovery and migration into target environments such as Amazon EC2, Amazon RDS, and other AWS services. It is regional from a configuration perspective, but it can aggregate information from multiple Regions and tools depending on how it is set up.

## 🌍 5 Real-World Examples

- A financial services organisation uses AWS Migration Hub to inventory on-premises application servers and plan migration waves, allowing project managers to track progress across teams.
- A healthcare provider uses AWS Migration Hub to group clinical applications by business criticality and coordinate their move to Amazon EC2 while monitoring cutover status centrally.
- A retail company uses AWS Migration Hub to oversee database migration tasks to Amazon RDS across multiple Regions, giving leadership a consistent migration dashboard.
- A telecommunications operator uses AWS Migration Hub to consolidate status from several migration tools used by different subsidiaries into a single portfolio view.
- An education institution uses AWS Migration Hub to organise legacy campus applications into portfolios and monitor each application's migration timeline and completion state.

## 🎓 AWS Exam Clues

- Scenario mentions a single place to discover, assess, and track migrations across different AWS migration tools and accounts.
- Question highlights the need for an application-centric view of migration status rather than individual servers or databases.
- Requirement states that teams already use multiple migration tools but leadership wants one central migration progress dashboard.
- Use case involves planning and tracking a multi-application or multi-wave migration program to AWS rather than migrating one workload.
- Scenario contrasts a planning and tracking service with the actual tools that replicate servers or databases, pointing to a coordination-focused service.

## 📝 Quick Revision

> AWS Migration Hub is a central service for discovering, planning, and tracking application migrations to AWS while underlying tools perform the actual moves. Use it when you need a single portfolio-level view of migration status across multiple applications, accounts, or migration tools. Access control is managed with IAM, and costs are mainly driven by the use of integrated discovery or migration tools rather than viewing data in Migration Hub itself.

## 🏷 Keywords

`migration portfolio` • `central dashboard` • `application grouping` • `discovery data` • `migration tracking` • `migration waves` • `migration planning` • `integration with migration tools` • `server inventory` • `database migration visibility` • `multi-account view` • `CLF-C02 migration`
