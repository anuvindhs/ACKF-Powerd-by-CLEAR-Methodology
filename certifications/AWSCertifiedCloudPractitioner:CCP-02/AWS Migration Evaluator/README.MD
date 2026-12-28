# AWS Migration Evaluator

`AWS Migration Evaluator is an assessment service that analyzes on-premises or hosted environments to estimate costs for running comparable workloads on AWS. It collects usage and configuration data from existing servers and uses this to model right-sized AWS resources. Organizations typically use it early in a migration to build a data-driven business case and migration plan.`

## 🗂 Resource Category

Migration and Transfer • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Pre-migration assessment + cost modeling from current servers = AWS Migration Evaluator"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and secures the Migration Evaluator service platform, including its data collection tooling, analytics back end, and web-based reporting interface. AWS manages the underlying infrastructure that stores and processes collected metadata used for cost modeling. AWS is responsible for maintaining and updating the service logic that maps on-premises resource usage to recommended AWS configurations and pricing models, subject to its service design. AWS also secures the AWS-side components of data ingestion endpoints and manages service-side access controls that are built into the console experience.

**Customer responsibilities:** The customer is responsible for deciding which environments and servers to assess, deploying and configuring any required data collection tools, and granting appropriate permissions for data access. The customer manages which data is shared with AWS, reviews the generated reports, validates the assumptions (such as licensing and consolidation strategies), and makes migration decisions based on the insights. Customers must integrate the results into their internal planning, budget processes, security reviews, and migration roadmaps, and remain responsible for securing their own source environments and any AWS accounts they later migrate to.

**Patching responsibilities:** AWS is responsible for patching the Migration Evaluator service infrastructure and related managed components that run inside AWS. Customers are responsible for patching their own on-premises or hosted servers from which data is collected, as well as any operating systems, applications, and tools they use to export inventory or usage data. Where AWS provides specific collectors or agents that run in customer environments, AWS maintains the software releases, but the customer is responsible for deploying updates to those collectors in their environment according to AWS guidance.

## 🎯 Commonly Used With

- AWS Application Migration Service
- AWS Database Migration Service
- AWS Migration Hub
- AWS Organizations
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Customer environment (on-premises or hosted servers)"]
    DC["Data collection tools / exports"]
    ME["AWS Migration Evaluator"]
    CON["AWS Management Console (Migration Evaluator portal)"]
    MH["AWS Migration Hub"]
    AMS["AWS Application Migration Service"]

    C --> DC
    DC --> ME
    CON --> ME
    ME --> MH
    MH --> AMS
```

## 💡 Top 5 Features

- Provides data-driven cost estimates for running discovered workloads on AWS based on collected usage and configuration information.
- Supports inventory and utilization assessment of existing servers to help identify right-sized AWS instance and storage options at a high level.
- Generates reports and visualizations that help stakeholders understand current environment footprint versus projected AWS costs.
- Can be used to model different migration or modernization scenarios, such as rightsizing assumptions or consolidation approaches, to compare cost impacts conceptually.
- Integrates with other AWS migration and planning services to support building a structured migration roadmap following the assessment.

## ✅ Top 5 Use Cases

- Building an initial business case for moving a portfolio of on-premises servers to AWS using measured usage data instead of rough estimates.
- Helping finance and leadership teams understand projected AWS spend compared with current infrastructure costs before approving a migration project.
- Prioritizing which applications or server groups to migrate first based on utilization, potential savings, or modernization opportunities identified in the assessment output.
- Supporting migration planning workshops where architects and project managers need quantitative data about current environments to design landing zones and migration waves.
- Validating or refining existing migration cost estimates by comparing them with Migration Evaluator outputs and adjusting assumptions as needed.

## 🏗 Architecture Placement

AWS Migration Evaluator sits at the assessment and planning layer of a cloud migration architecture, typically used before large-scale workload moves. It ingests configuration and usage data exported or collected from customer environments and processes this information inside AWS to produce reports. These outputs are then accessed by users through the AWS Management Console and can inform subsequent use of services such as AWS Migration Hub and AWS Application Migration Service. It does not run inside a VPC like an application workload; instead, it operates as an AWS-managed assessment service that connects to but does not host the workloads being analyzed.

## 🌍 5 Real-World Examples

- A financial services organization uses AWS Migration Evaluator to analyze hundreds of virtual machines in its data centers and then builds a migration business case presented to its steering committee.
- A healthcare provider assesses its on-premises application servers with Migration Evaluator to estimate AWS costs and plan budget allocations across departments for a phased migration.
- A retail company consolidates inventory and utilization data from multiple regional data centers into Migration Evaluator to prioritize which regions and applications to migrate first.
- A telecommunications provider uses Migration Evaluator results to compare lift-and-shift versus partial modernization scenarios for its support systems in terms of projected AWS spend.
- A government agency runs a portfolio assessment with Migration Evaluator to support a cloud adoption strategy document and to brief procurement and compliance teams on expected cloud usage patterns.

## 🎓 AWS Exam Clues

- Scenario mentions analyzing existing on-premises or hosted servers to estimate AWS migration costs using measured usage data rather than simple calculators.
- Question focuses on building a migration business case or TCO-style analysis as a precursor to choosing specific migration tools or services.
- Requirement is to understand current server inventory and utilization to right-size or plan AWS instances at a high level for a large migration.
- Stakeholders described include finance, business leaders, and project managers needing clear cost projections before committing to cloud migration.
- Background mentions later using AWS Application Migration Service or AWS Database Migration Service, while the immediate task is assessment and cost modeling of current environments.

## 📝 Quick Revision

> AWS Migration Evaluator is an AWS-managed assessment service used to analyze existing environments and estimate what similar workloads might cost on AWS. Use it early in a migration to build a data-backed business case and to support planning decisions. You manage what data is collected and shared, while AWS operates the analytics platform; costs are driven by scope of assessment and subsequent AWS usage decisions informed by the analysis.

## 🏷 Keywords

`pre-migration assessment` • `cost modeling` • `on-premises inventory` • `workload utilization` • `rightsizing analysis` • `migration business case` • `TCO-style insights` • `server portfolio assessment` • `migration planning` • `data collection tools` • `AWS migration strategy` • `stakeholder reporting`
