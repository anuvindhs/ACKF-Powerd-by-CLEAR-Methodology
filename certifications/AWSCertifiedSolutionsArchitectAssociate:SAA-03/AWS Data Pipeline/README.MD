# AWS Data Pipeline

`AWS Data Pipeline is a managed orchestration service for moving and transforming data between AWS compute, storage, and some on-premises sources on a defined schedule. It runs data-driven workflows by creating and managing underlying resources such as Amazon EC2 instances or AWS Data Pipeline managed resources. It is typically used to coordinate batch data workflows rather than to store or analyze data itself.`

## 🗂 Resource Category

Application Integration • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Scheduled, batch data workflows across AWS services = AWS Data Pipeline"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the AWS Data Pipeline control plane, including APIs, console, workflow scheduler, and the managed infrastructure used by pipeline activities when configured to use AWS-managed resources. AWS manages and patches the physical hardware, networking, and hypervisors that run the service, and the service software itself. When using Data Pipeline-managed resources, AWS also manages the base Amazon Machine Image and platform needed to run activities, within the boundaries documented for the service.

**Customer responsibilities:** The customer designs the pipeline definitions, including data nodes, activities, schedules, and dependency rules, and chooses which AWS resources or on-premises endpoints to include. The customer secures data sources and targets using IAM, encryption options provided by underlying services, and network configuration such as Amazon VPC, VPN, or AWS Direct Connect. The customer monitors pipeline runs, handles failures and retries beyond what is configured in the pipeline, and maintains any custom code, scripts, or applications executed by pipeline activities, including access control to those resources.

**Patching responsibilities:** AWS patches the underlying physical infrastructure, networking, hypervisors, and the AWS Data Pipeline service components, as well as base images used for managed resources according to the service model. When pipelines run activities on customer-managed Amazon EC2 instances, the customer patches the guest operating system, installed runtimes, libraries, and applications on those instances. The customer is also responsible for patching code, scripts, and dependencies that run as part of pipeline activities, regardless of whether they run on Data Pipeline-managed or customer-managed resources; if custom AMIs or container images are used, the customer maintains and patches those images. No operating system patching applies directly to the abstract pipeline objects themselves because they are configuration in the managed service control plane.

## 🎯 Commonly Used With

- Amazon S3
- Amazon EC2
- Amazon RDS
- Amazon Redshift
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    SRC["On-premises data source"]
    S3RAW["Amazon S3 (raw data)"]
    PIPE["AWS Data Pipeline"]
    EC2PROC["Amazon EC2 (batch processing)"]
    RDSDW["Amazon RDS (staging)"]
    RED["Amazon Redshift (analytics)"]
    CW["Amazon CloudWatch (monitoring)"]

    SRC --> S3RAW
    S3RAW --> PIPE
    PIPE --> EC2PROC
    EC2PROC --> RDSDW
    RDSDW --> RED
    PIPE --> CW
```

## 💡 Top 5 Features

- Supports defining data-driven workflows with activities, data nodes, schedules, and dependencies to orchestrate batch data movement and transformation.
- Can automatically create and manage underlying compute resources such as Amazon EC2 instances to run pipeline activities, reducing manual job host management.
- Provides retry and error-handling options at the activity level, helping keep periodic data workflows resilient to transient failures.
- Integrates with common AWS data stores such as Amazon S3, Amazon RDS, and Amazon Redshift for typical extract, load, and transform style workflows.
- Supports running activities that access some on-premises data sources via secure network connectivity, enabling hybrid data pipelines.

## ✅ Top 5 Use Cases

- Coordinating nightly batch jobs that extract data from Amazon RDS, transform it on Amazon EC2, and load it into Amazon Redshift for reporting.
- Regularly copying and transforming log files from Amazon S3 into a partitioned structure to optimize downstream analytics jobs.
- Running scheduled scripts on Amazon EC2 instances to aggregate data from multiple AWS sources into a single curated Amazon S3 bucket.
- Implementing a hybrid data pipeline that periodically moves data from on-premises databases into Amazon S3 using secure network connectivity for further processing.
- Orchestrating multi-step data quality checks and transformation workflows where each step depends on successful completion of the previous activity.

## 🏗 Architecture Placement

AWS Data Pipeline sits in the control plane as an orchestration layer that schedules and coordinates data movement and transformation activities across AWS and some on-premises locations. It does not store data itself but connects to services such as Amazon S3, Amazon RDS, Amazon Redshift, and Amazon EC2 instances that host processing logic. Applications, operations teams, or infrastructure-as-code tools typically submit or update pipeline definitions, while the service triggers activities based on time or dependency conditions. It should be considered in the architecture where repeatable, scheduled data workflows are required and the dependency logic and scheduling need to be centralised.

## 🌍 5 Real-World Examples

- A retail analytics team uses AWS Data Pipeline to orchestrate nightly extractions from transactional Amazon RDS databases into Amazon Redshift so analysts can run daily sales reports.
- A healthcare provider runs daily batch pipelines that move de-identified records from on-premises systems into Amazon S3 and then into a curated analytics store on AWS.
- A telecommunications company uses AWS Data Pipeline to schedule EC2-based parsing jobs that convert network logs in Amazon S3 into structured formats for later analysis.
- A university coordinates regular data refresh jobs from departmental databases into a central Amazon S3 data lake using Data Pipeline to manage job dependencies.
- A media streaming platform uses AWS Data Pipeline to orchestrate periodic jobs that summarize viewing metrics from multiple AWS data stores for internal dashboards.

## 🎓 AWS Exam Clues

- Scenario describes scheduled or periodic batch data movement and transformation across multiple AWS data stores rather than real-time streaming.
- Requirement mentions orchestrating multi-step data workflows with retries and dependency management, but not building the processing engine itself.
- Workload requires running custom scripts on Amazon EC2 or managed resources against data in Amazon S3, Amazon RDS, or Amazon Redshift on a fixed schedule.
- Design asks for separating orchestration from compute and storage for ETL-style jobs while retaining control over the underlying processing environment.
- Question contrasts event-driven streaming tools with a need for time-based, batch-oriented workflows that run regularly and can survive transient failures.

## 📝 Quick Revision

> AWS Data Pipeline is a managed orchestration service for scheduled, batch-style data movement and transformation across AWS and some on-premises sources. Use it when you need centrally defined, time-based or dependency-driven workflows that coordinate compute and data services without building a custom scheduler. Consider how it handles failures, where activities run (managed resources or your own instances), and how underlying data transfer and compute time affect cost and operational effort.

## 🏷 Keywords

`pipeline definition` • `activities` • `data nodes` • `schedules` • `data-driven workflows` • `batch orchestration` • `managed resources` • `EC2-based processing` • `hybrid data movement` • `retries and error handling` • `ETL coordination` • `time-based jobs`
