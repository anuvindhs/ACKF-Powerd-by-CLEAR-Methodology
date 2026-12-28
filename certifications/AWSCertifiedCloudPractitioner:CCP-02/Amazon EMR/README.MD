# Amazon EMR

`Amazon EMR is a managed service for running big data frameworks such as Apache Spark and Hadoop on AWS. It is commonly used to process large datasets in a cluster-based environment and can be launched on Amazon EC2 or with serverless options depending on the workload. It usually fits in analytics pipelines that ingest data from storage systems, transform it, and write results to other AWS services.`

## 🗂 Resource Category

Analytics • Compute

## 🧠 Exam Memory Hook

> **Think: "Big data clusters for Spark or Hadoop = Amazon EMR"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and patches the underlying AWS infrastructure that supports EMR, including the managed service control plane and the infrastructure used by the chosen deployment model. AWS manages the service platform, availability of the EMR control plane, and the managed components associated with running the cluster or serverless environment, while the exact responsibilities depend on whether EMR is used on EC2 or as a serverless offering. AWS also patches the physical infrastructure and any AWS-managed platform components, but it does not manage customer data, job logic, permissions, or the contents of customer-managed storage.

**Customer responsibilities:** The customer configures the cluster or serverless application, chooses instance types or capacity settings where applicable, defines security controls, and manages data, IAM permissions, network access, and job submission. The customer is responsible for the operating system and software on customer-managed EC2 instances, as well as application code, libraries, dependencies, job configuration, and monitoring of workloads and costs. The customer also remains responsible for security design, data governance, and any resources outside the EMR service itself.

**Patching responsibilities:** AWS patches the physical infrastructure and the EMR managed service platform. If EMR is running on Amazon EC2, the customer patches the guest operating system on the cluster instances, along with installed runtimes, libraries, dependencies, and any custom applications; AWS patches the hypervisor beneath those instances. If EMR uses a serverless model, AWS patches the underlying platform and managed runtime environment, while the customer patches and maintains job code, custom libraries, and application-level dependencies where applicable.

## 🎯 Commonly Used With

- Amazon S3
- AWS Identity and Access Management
- Amazon VPC
- Amazon CloudWatch
- AWS Key Management Service

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Data engineer"]
    S["Amazon S3"]
    E["Amazon EMR"]
    C["Amazon CloudWatch"]
    I["AWS Identity and Access Management"]
    R["Amazon Redshift"]
    U --> I
    U --> E
    S --> E
    E --> C
    E --> R
```

## 💡 Top 5 Features

- Supports distributed processing frameworks such as Apache Spark and Hadoop for large-scale data jobs.
- Can run on managed clusters or serverless deployment models depending on workload needs.
- Integrates with Amazon S3 for durable input and output data storage.
- Provides job and cluster metrics that can be monitored through Amazon CloudWatch.
- Supports controlled access to data and resources through AWS Identity and Access Management.

## ✅ Top 5 Use Cases

- Processing raw data files into curated datasets for analytics in Amazon S3.
- Running batch Spark jobs that transform large log or event datasets for reporting.
- Building extract, transform, and load pipelines that prepare data for downstream warehouses or lakes.
- Executing ad hoc big data analysis without managing the full Hadoop software stack manually.
- Running scalable data processing jobs that need temporary compute rather than always-on servers.

## 🏗 Architecture Placement

Amazon EMR sits in the analytics layer of an AWS architecture and typically receives data from Amazon S3, streaming services, or other data sources before processing it into refined outputs. It often connects to Amazon S3 for storage, Amazon CloudWatch for monitoring, AWS Identity and Access Management for access control, and downstream analytics or database services for consumption. Depending on the deployment model, EMR runs as a managed cluster or a serverless processing environment.

## 🌍 5 Real-World Examples

- A retail team uses Amazon EMR to transform daily sales files in Amazon S3 into reporting datasets for finance and inventory analysis.
- A bank runs Spark-based fraud analysis jobs on Amazon EMR to process transaction history stored in a data lake.
- A healthcare organisation uses Amazon EMR to clean and aggregate large clinical datasets before loading them into an analytics warehouse.
- A telecommunications provider uses Amazon EMR to process call detail records and prepare usage summaries for reporting.
- A media platform uses Amazon EMR to batch-process viewing logs and build data sets for recommendation analysis.

## 🎓 AWS Exam Clues

- The requirement mentions Hadoop or Spark rather than a traditional relational database.
- The workload is large-scale batch or distributed data processing, not simple file storage.
- The solution needs a managed big data environment without building the cluster software from scratch.
- The scenario focuses on analytics pipelines that read from and write to Amazon S3 or similar data stores.
- The question emphasizes cluster management, job processing, or serverless big data execution rather than online transaction processing.

## 📝 Quick Revision

> Amazon EMR is a managed big data service for running frameworks such as Spark and Hadoop. Use it for distributed data processing and analytics pipelines when you need AWS-managed infrastructure but still control jobs, permissions, and data flow. Remember that access control is configured by the customer and charges are driven by the chosen compute and storage model.

## 🏷 Keywords

`Spark` • `Hadoop` • `Cluster` • `Big data` • `Data processing` • `Amazon S3` • `YARN` • `Hive` • `EMR on EC2` • `EMR Serverless` • `Data lake` • `ETL`
