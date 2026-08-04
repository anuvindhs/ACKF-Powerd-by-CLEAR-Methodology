# Amazon EMR

`Amazon EMR is a managed service for running Apache big-data frameworks (for example Apache Spark, Hadoop, Hive, and Presto) on AWS. It provides orchestration, provisioning, and lifecycle management for clusters or serverless job executions that process data typically stored in Amazon S3 or other data stores. EMR normally fits into data processing and analytics layers of an AWS architecture where large-scale batch, interactive, or streaming analytics are required.`

## 🗂 Resource Category

Analytics • Compute

## 🧠 Exam Memory Hook

> **Think: "Big data processing + managed clusters or serverless jobs = Amazon EMR"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and maintains the EMR control plane, management APIs, console endpoints, and the underlying AWS infrastructure that hosts service components; AWS is responsible for the physical infrastructure and hypervisor patching for EC2-based clusters and for patching and maintaining managed service runtimes used in EMR Serverless or other fully managed execution modes. AWS also manages lifecycle operations exposed by the EMR service control plane such as cluster creation, step orchestration, and release version management for the control plane components.

**Customer responsibilities:** The customer configures cluster topology, EMR release selection, bootstrap actions, job steps, networking (VPC, subnets, security groups), IAM policies, data access controls, and monitoring; when using EC2-based clusters the customer is responsible for guest OS configuration, installed packages, libraries, dependencies, and the deployed applications and jobs; the customer is responsible for securing data at rest and in transit, managing encryption keys, and operational monitoring and alerting.

**Patching responsibilities:** AWS patches AWS-owned physical infrastructure and the hypervisor. For EC2-based EMR clusters the customer patches the guest operating system, installed runtimes, libraries, and applications on EC2 instances. For managed runtimes provided as part of EMR Serverless or other managed execution modes AWS patches and maintains the service platform and managed runtime, while the customer patches application code and packaged dependencies they deploy.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    P["Data producers"]
    S3["Amazon S3 (data lake)"]
    VPC["Amazon VPC (subnets)"]
    EMR["Amazon EMR (cluster)"]
    EC2["Amazon EC2 (worker nodes)"]
    CW["Amazon CloudWatch (logs & metrics)"]
    P --> S3
    S3 --> EMR
    VPC --> EMR
    EMR --> EC2
    EMR --> S3
    EMR --> CW
    VPC --> EC2
```

## 💡 Top 5 Features

- Managed provisioning, configuration, and orchestration of Apache big-data frameworks such as Apache Spark, Hadoop, Hive, and Presto.
- Support for multiple compute execution models including EC2-based clusters, EC2 Spot Instances, and EMR Serverless for serverless job runs.
- EMRFS and native integration with Amazon S3 for reading and writing data in data lake architectures.
- Step API and CLI support for submitting, sequencing, and automating job steps and workflows on persistent or transient clusters.
- Integration points for security and operations such as IAM for access control, Amazon VPC for network isolation, and Amazon CloudWatch for logs and metrics.

## ✅ Top 5 Use Cases

- Batch ETL and large-scale data transformation pipelines that read raw data from Amazon S3 and write processed datasets back to a data lake.
- Ad-hoc and interactive analytics using Presto, Hive, or Spark for federated SQL queries against data in S3.
- Large-scale feature engineering and preprocessing for machine learning workflows that feed downstream training services.
- Streaming or near-real-time processing using Spark Streaming or other supported stream-processing frameworks to ingest events and update datasets.
- Cost-optimized, transient big-data jobs that leverage EC2 Spot Instances or serverless execution to run periodic workloads.

## 🏗 Architecture Placement

EMR typically runs in a customer’s AWS account and VPC within a region and serves as the compute and orchestration layer for big-data processing. Data producers or ingest services commonly store raw data in Amazon S3, which EMR reads from and writes to; EMR clusters interact with EC2 for worker nodes, IAM for access control, and CloudWatch for monitoring. Depending on configuration, EMR may be used as a long-running multi-node cluster or as a transient/serverless job executor invoked by CI/CD or orchestration systems.

## 🎯 Commonly Used With

```
- Amazon S3
- Amazon EC2
- AWS Identity and Access Management
- Amazon VPC
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- Retail: nightly Spark ETL jobs on EMR that aggregate clickstream data in S3 to produce analytics-ready datasets for reporting.
- Financial services: batch risk-modeling jobs run on EMR reading market and transaction data from S3 to produce model inputs for downstream systems.
- Healthcare: genomics data processing pipelines using Hadoop or Spark on EMR to transform and index large sequencing datasets stored in S3.
- Telecommunications: processing and aggregating network event logs with Spark on EMR to generate operational metrics and feeding monitoring dashboards.
- Logistics: preparing and joining large routing and telemetry datasets on EMR for downstream optimization and analytics workloads.

## 🎓 AWS Exam Clues

- Choose EMR when you need managed orchestration of Apache big-data frameworks rather than building and operating those frameworks yourself.
- Consider EMR when primary data storage is Amazon S3 and you need scalable distributed compute to process large datasets.
- If you require fine-grained control of instance OS and installed packages use EC2-based EMR clusters; for reduced operational overhead consider EMR Serverless.
- EMR integrates with IAM, VPC, and CloudWatch, so exam scenarios requiring VPC isolation and IAM-based role access likely fit EMR architectures.
- For workloads sensitive to guest OS patching or node maintenance, remember that EC2-based clusters require customer management of instance OS and dependencies.

## 📝 Quick Revision

> Amazon EMR is a managed service for running Apache big-data frameworks with options for EC2-based clusters or serverless job execution, typically processing data in Amazon S3. Use it for batch, interactive, and streaming analytics; consider network isolation, IAM permissions, and who patches guest OS and application dependencies when using EC2 nodes.

## 🏷 Keywords

`EMRFS` • `Apache Spark` • `Hadoop` • `Presto` • `EMR Serverless` • `EMR on EKS` • `Steps API` • `Bootstrap actions` • `Managed scaling` • `EC2 Spot Instances` • `Amazon S3 integration` • `YARN`
