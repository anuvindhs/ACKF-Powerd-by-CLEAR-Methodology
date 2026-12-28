# Amazon Keyspaces

`Amazon Keyspaces is a fully managed, serverless wide-column database service compatible with the Apache Cassandra Query Language (CQL). It stores data in tables with flexible, schema-based partitions and clustering keys for high-volume transactional workloads. It typically sits behind application tiers that need Cassandra-style data modeling without managing Cassandra clusters.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Cassandra-compatible, serverless wide-column tables on AWS = Amazon Keyspaces"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying physical infrastructure, networking, storage, and managed control plane that provide the Amazon Keyspaces service. AWS manages service scaling, replication mechanisms inside the service, encryption-at-rest implementation when enabled, and service-side availability and durability features. AWS is responsible for patching and updating the underlying operating systems, database engine platform for Keyspaces, service runtimes, and associated infrastructure components that run the managed Cassandra-compatible service.

**Customer responsibilities:** The customer designs CQL schemas, tables, partition keys, and clustering keys, and is responsible for data modeling to meet performance and access patterns. The customer configures IAM policies, VPC access (for VPC endpoints), encryption settings, key policies for customer-managed KMS keys, and application-side authentication and authorization. The customer manages data lifecycle, query patterns, error handling, backup and restore strategies using export or data pipelines, capacity and cost monitoring, and integration with other services. The customer must secure client applications, application credentials, and network paths to Keyspaces, and must monitor usage, throttling, and performance metrics through CloudWatch and logs where configured.

**Patching responsibilities:** AWS patches the physical hosts, networking devices, storage systems, and the managed database platform that provides Amazon Keyspaces, including its operating systems and service runtimes. There is no guest operating system that the customer can access or patch inside Amazon Keyspaces, because it is a fully managed, serverless service. The customer is responsible for patching and updating their client environments, including EC2 instances, containers, Lambda functions, SDKs, and application libraries that connect to Keyspaces. The customer also maintains and updates any custom tools or data pipelines that interact with the service; OS-level patching only applies to the compute resources the customer controls, not to the Keyspaces service itself.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Lambda
- Amazon Kinesis Data Firehose

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Client or IoT devices"]
    ALB["Application Load Balancer"]
    APP["Microservice (Amazon ECS / AWS Lambda / Amazon EC2)"]
    VPC["Amazon VPC"]
    KS["Amazon Keyspaces (Cassandra tables)"]
    CW["Amazon CloudWatch"]

    C --> ALB
    ALB --> APP
    APP --> VPC
    VPC --> KS
    KS --> CW
    APP --> CW

    C2["Analytics pipeline"]
    KF["Amazon Kinesis Data Firehose"]
    S3["Amazon S3 (data lake)"]

    C2 --> KF
    KF --> S3
    APP --> KS

    note right of KS["Application uses CQL over TLS to read/write to wide-column tables in Amazon Keyspaces; service scales and is managed by AWS"]
```

## 💡 Top 5 Features

- Serverless, on-demand capacity mode supports workloads where traffic is unpredictable, reducing the need for capacity planning of underlying Cassandra clusters.
- Provisioned capacity mode allows predictable throughput configuration when workloads have known read and write patterns, helping to control cost and throttling risk.
- Cassandra Query Language (CQL) compatibility enables existing Cassandra drivers and skills to be reused with minimal changes, reducing migration and learning effort.
- Integration with AWS Identity and Access Management and encryption options supports secure access control and data protection requirements for sensitive transactional data.
- Regional deployment with replication managed inside the service helps applications design for high availability without administering Cassandra nodes, racks, or data centers.

## ✅ Top 5 Use Cases

- Migrating an existing Cassandra application to a managed service when a team wants to avoid operating and patching Cassandra clusters but retain CQL and wide-column data modeling.
- Building high-write, time-series style workloads where data is stored by partition key and clustering key for efficient querying under variable traffic patterns.
- Supporting globally distributed applications that read and write user session or profile data using a Cassandra-compatible API while leveraging AWS-managed scalability within a Region.
- Capturing device or application events into a wide-column store for fast lookup by key while bulk exporting to a data lake for analytics through separate pipelines.
- Modernizing legacy Cassandra-backed microservices to run in containers or serverless compute while offloading database operations, scaling, and patching to AWS.

## 🏗 Architecture Placement

Amazon Keyspaces is a regional managed database service that typically sits in the data layer behind application tiers running on EC2, containers, or Lambda. Applications connect using CQL over TLS, often from within an Amazon VPC using VPC endpoints for controlled network access. It frequently works alongside streaming or ETL services that move data between Keyspaces and data lakes or analytics stores. Failure boundaries are mostly at the application and regional level, so architects design around throttling, partition key design, and regional dependencies.

## 🌍 5 Real-World Examples

- A retail platform stores user carts and browsing events in Amazon Keyspaces using partition keys per user, enabling consistent write throughput during seasonal traffic spikes.
- A telecommunications provider ingests network telemetry into Amazon Keyspaces for per-device history queries while exporting older data to Amazon S3 for analytics.
- A gaming backend records player state and session data in Amazon Keyspaces from containerized microservices, offloading cluster operations and focusing on game logic.
- A financial services application stores reference and configuration data in Amazon Keyspaces to support low-latency lookups from Lambda functions processing customer requests.
- A logistics company records shipment scan events into Amazon Keyspaces to provide fast package-tracking queries across multiple applications and dashboards.

## 🎓 AWS Exam Clues

- Requirement mentions Cassandra or CQL compatibility with minimal operational overhead, pointing toward a managed Cassandra-compatible service such as Amazon Keyspaces instead of self-managed Cassandra on EC2.
- Scenario emphasizes not managing nodes, racks, or Cassandra repair operations while retaining wide-column data modeling, suggesting Amazon Keyspaces over Amazon EC2 or Amazon EKS solutions.
- Workload has unpredictable throughput and needs automatic scaling with a pay-per-request style cost model in a Cassandra-compatible database, which aligns with Amazon Keyspaces on-demand capacity mode.
- A design requires IAM-based access control and VPC endpoints for a Cassandra-like database, which fits Amazon Keyspaces rather than traditional Cassandra clusters.
- Question highlights that backups, exports, or analytics will be handled via separate services while the primary store remains a managed CQL database, indicating Amazon Keyspaces in the data tier.

## 📝 Quick Revision

> Amazon Keyspaces is a fully managed, serverless, Cassandra-compatible wide-column database for applications that need CQL and do not want to manage Cassandra clusters. Use it when you need a regional, scalable key-partitioned store with either on-demand or provisioned capacity and integration with AWS security controls. Consider partition key design, regional dependency, capacity mode selection, and the need for separate export or backup mechanisms when using it in production architectures.

## 🏷 Keywords

`Cassandra compatible` • `CQL` • `wide-column store` • `partition key` • `clustering key` • `on-demand capacity` • `provisioned capacity` • `serverless database` • `regional data store` • `VPC endpoint` • `IAM authentication` • `high write throughput`
