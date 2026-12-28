# Amazon EMR

`Amazon EMR is a managed big data platform for running open-source frameworks such as Apache Hadoop, Spark, Hive, and HBase on AWS infrastructure. It provisions and manages clusters of EC2 instances or uses serverless execution to process large-scale data on Amazon S3 and other data stores. It is typically used as the batch or analytical processing layer in a data lake or analytics architecture.`

## 🗂 Resource Category

Analytics • Compute

## 🧠 Exam Memory Hook

> **Think: "Managed Hadoop/Spark at scale on AWS = Amazon EMR"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS provisions, operates, and patches the EMR control plane, integrates with EC2, EBS, and networking, and provides automated cluster provisioning, scaling options, and job submission APIs. AWS manages and patches the underlying AWS infrastructure, including physical hosts, networking, and hypervisor, and provides AMIs and baseline EMR software images. AWS maintains the managed EMR platform components that it supplies, such as default configurations, bootstrap mechanisms, and integration with AWS services like Amazon S3 and AWS Identity and Access Management, within the service's maintenance model.

**Customer responsibilities:** The customer designs the data processing architecture, selects EMR release versions, chooses cluster types (such as long-running, transient, or serverless), and configures applications like Spark, Hive, and Hadoop. The customer is responsible for securing the environment by configuring IAM policies, encryption settings, networking (VPC, subnets, security groups), and data permissions in sources such as Amazon S3 and Amazon DynamoDB. The customer monitors jobs, tunes performance, manages costs by choosing instance types and scaling strategies, and manages data formats, schemas, and downstream data consumption. The customer must integrate EMR with surrounding services, set up logging and observability, and ensure compliance and governance controls are applied to data and workloads.

**Patching responsibilities:** AWS patches and maintains the physical servers, networking hardware, and hypervisor layers used by EMR clusters, and provides updated EMR images containing Hadoop, Spark, and related components. For EC2-based clusters, the customer is responsible for patching and updating the guest operating system, customizing EMR application versions beyond what AWS supplies in the selected release, and maintaining any additional installed software, libraries, and custom runtimes. For EMR Serverless, AWS additionally manages the underlying compute runtime platform and its patching, while the customer remains responsible for job code, dependencies packaged into applications, and data processing logic. In all models, the customer is responsible for patching application-level code, business logic, and any external tools or agents installed on the cluster nodes or integrated systems.

## 🎯 Commonly Used With

- Amazon S3
- Amazon EC2
- AWS Glue
- Amazon Redshift
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Data producers (apps, devices, OLTP DBs)"]
    K["Amazon Kinesis Data Streams / Firehose"]
    S3["Amazon S3 (data lake)"]
    G["AWS Glue (catalog & ETL orchestration)"]
    EMR["Amazon EMR cluster / EMR Serverless"]
    RDS["Amazon RDS / Amazon Aurora (operational data)"]
    RS["Amazon Redshift (data warehouse)"]
    ATH["Amazon Athena / BI tools"]
    CW["Amazon CloudWatch (metrics & logs)"]

    U --> K
    K --> S3
    RDS --> G
    G --> S3
    S3 --> EMR
    EMR --> S3
    EMR --> RS
    EMR --> ATH
    EMR --> CW
```

## 💡 Top 5 Features

- Managed deployment of Hadoop, Spark, Hive, HBase, and other big data frameworks so you can process large datasets without manually building and operating clusters from scratch.
- Multiple deployment options, including long-running clusters, transient clusters, and serverless jobs, so you can align cost and operations with workload patterns.
- Tight integration with Amazon S3 as a durable storage layer, enabling data lake architectures where compute and storage are decoupled for flexibility and cost control.
- Support for automatic or managed scaling policies on clusters, allowing EMR to adjust the number of worker nodes based on job demand and performance requirements.
- Integration with AWS security services such as IAM and encryption options, helping you control access to data and secure data in transit and at rest when configured.

## ✅ Top 5 Use Cases

- Batch ETL processing over raw data in Amazon S3, where large nightly or hourly Spark or Hive jobs transform data into analytics-ready formats under a defined batch window.
- Log analytics for clickstream or application logs stored in Amazon S3, where EMR runs distributed queries and aggregations to prepare data for dashboards or reporting.
- Machine learning feature engineering at scale, where EMR Spark transforms and aggregates very large datasets that are later used by ML training services or frameworks.
- Offloading heavy analytical queries from transactional databases by exporting data to S3 and using EMR to run complex joins and aggregations without impacting OLTP performance.
- Reprocessing large historical datasets on demand, such as backfilling metrics or recomputing models, where transient EMR clusters can be spun up, run jobs, and terminated to control costs.

## 🏗 Architecture Placement

Amazon EMR typically runs inside a VPC as the big data processing engine that reads from and writes to storage services such as Amazon S3 and sometimes databases like Amazon RDS or Amazon Redshift. Upstream systems, ingestion pipelines, or schedulers place data into S3 or other supported sources, then trigger EMR jobs or clusters to perform batch or interactive analytics. Outputs from EMR commonly feed downstream analytics tools, data warehouses, or machine learning workflows. The main failure boundaries are the EMR cluster or job itself, the underlying EC2 instances or serverless compute, and dependencies such as S3 or the network to data sources.

## 🌍 5 Real-World Examples

- A retail company uses Amazon EMR to run nightly Spark jobs over S3-based sales and inventory data to generate reports that inform stocking and pricing decisions.
- A media streaming provider uses Amazon EMR to process streaming logs stored in S3, producing audience and engagement metrics for internal analytics teams.
- A financial services organization uses Amazon EMR to perform large-scale risk simulations and aggregations on historical transaction data stored in a data lake on S3.
- A healthcare analytics platform uses Amazon EMR to de-identify and aggregate large clinical datasets so analysts can run population-level studies without overloading transactional systems.
- A transportation and logistics company uses Amazon EMR to analyze GPS and sensor data in S3, producing route optimization insights for operational dashboards.

## 🎓 AWS Exam Clues

- Requirement mentions running Apache Spark, Hadoop, or Hive on managed clusters that access data in Amazon S3 and can scale out based on job size.
- Scenario needs separation of storage and compute for a data lake with batch ETL on S3, and the team wants control over cluster sizing and software versions.
- Workload processes petabyte-scale data with complex transformations and joins, and the solution must integrate tightly with other AWS analytics services such as Amazon Redshift.
- Organization wants to move existing on-premises Hadoop workloads to AWS with minimal rearchitecture while still reducing cluster management overhead.
- Design focuses on cost optimization by spinning up transient clusters or using serverless big data processing instead of maintaining always-on analytical infrastructure.

## 📝 Quick Revision

> Amazon EMR is a managed big data platform for running Hadoop, Spark, Hive, and similar frameworks on AWS infrastructure, often using Amazon S3 as the data lake storage. Use it when you need scalable, configurable batch or analytical processing over large datasets and want to avoid building and operating your own big data platform. Consider failure of individual nodes, cluster lifecycle, and the cost impact of cluster size, runtime, and EMR deployment model when designing workloads.

## 🏷 Keywords

`Hadoop` • `Spark` • `Hive` • `HBase` • `Data lake processing` • `Cluster scaling` • `Transient cluster` • `EMR Serverless` • `Step job` • `YARN` • `S3 data lake` • `Big data ETL`
