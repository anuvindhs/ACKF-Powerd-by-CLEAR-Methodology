# Amazon OpenSearch Service

`A managed search and analytics service that provisions and runs OpenSearch-compatible clusters for indexing, full-text search, and analytics queries. It provides a managed cluster control plane and data nodes so customers can ingest, index, and query data without operating the underlying infrastructure. It typically sits as the search and analytics layer in AWS architectures for logs, metrics, and application search.`

## 🗂 Resource Category

Analytics • Database

## 🧠 Exam Memory Hook

> **Think: "Managed search + near-real-time analytics + cluster control plane = Amazon OpenSearch Service"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the underlying physical infrastructure, hypervisor, network fabric, and the managed OpenSearch service platform including the control plane and orchestrated data nodes. AWS secures the service control plane, manages availability of the managed platform, and applies patches and maintenance to the service infrastructure and platform components. AWS provides managed capabilities such as domain lifecycle operations, automated snapshots when configured, and integration endpoints for monitoring and logging.

**Customer responsibilities:** The customer configures domains, index mappings, ingestion pipelines, access policies, IAM roles, fine-grained access control, encryption settings, and cluster configuration options such as instance types and storage. The customer is responsible for data modelling (indices, shards, replicas), securing access using IAM, Cognito, or domain policies, monitoring cluster health and performance, testing and applying engine version upgrades when appropriate, and operating client applications and ingestion tooling.

**Patching responsibilities:** AWS patches the physical infrastructure and hypervisor, and performs maintenance and patches to the managed OpenSearch service platform and its guest operating system as part of the managed offering. The customer patches application code, client libraries, query logic, and any third-party plugins or components they deploy. If OpenSearch is deployed outside the managed service (for example on Amazon EC2), the customer is responsible for patching the guest operating system and OpenSearch software in that environment.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APP["Application servers"]
    FH["Kinesis Data Firehose"]
    OS["Amazon OpenSearch Service"]
    CB["OpenSearch Dashboards"]
    DB["Amazon S3 (cold storage)"]
    APP --> FH
    FH --> OS
    OS --> CB
    OS --> DB
```

## 💡 Top 5 Features

- Managed provisioning and orchestration of OpenSearch-compatible clusters including data nodes and a control plane.
- Full-text search, relevance scoring, and aggregation queries for analytics and search workloads.
- Integration with OpenSearch Dashboards for visualization and interactive exploration of indexed data.
- Support for VPC access and network isolation to host domains inside customer VPCs.
- Automated snapshots to Amazon S3 for domain backups when configured.

## ✅ Top 5 Use Cases

- Centralised log analytics and interactive troubleshooting by indexing logs and running near-real-time queries and aggregations.
- Application search to provide relevance-ranked product or content search from indexed application data.
- Observability dashboards that visualise metrics and traces by ingesting telemetry and logs into search indices.
- Security analytics that index events and alerts for investigation and threat hunting using search queries and aggregations.
- Indexing and querying large document sets for content discovery and analytics in data-heavy applications.

## 🏗 Architecture Placement

Amazon OpenSearch Service is a regional managed search and analytics layer that typically receives ingestion from application servers, log shippers, or streaming services and serves query traffic from applications and dashboards. It can be deployed inside a VPC for network isolation or exposed via public endpoints depending on security requirements. It commonly connects to visualization tools (OpenSearch Dashboards), object storage for snapshots, and monitoring services for metrics and logs.

## 🎯 Commonly Used With

```
- Amazon CloudWatch
- AWS Lambda
- Amazon VPC
- AWS Identity and Access Management
- Amazon Kinesis Data Firehose
```

## 🌍 5 Real-World Examples

- A financial services operations team indexes application and infrastructure logs into OpenSearch for fast forensic search and regulatory log retention workflows.
- An e-commerce platform uses OpenSearch to power product search, enabling relevance tuning and faceted navigation for shoppers.
- A media streaming service aggregates playback and error logs into OpenSearch to build dashboards for operational monitoring and incident response.
- A telecommunications NOC indexes network event data into OpenSearch to support real-time search and troubleshooting of outages.
- A healthcare research group indexes clinical documents and metadata into OpenSearch to enable full-text discovery and analytic queries for study teams.

## 🎓 AWS Exam Clues

- Choose Amazon OpenSearch Service when you need managed full-text search plus analytics on indexed data with a cluster-style deployment model.
- Consider index design, shard count, and replica configuration early because they affect query performance and operational scaling.
- Use VPC deployment and IAM or fine-grained access control when low-latency, private network access and strict security boundaries are required.
- Plan ingestion and retention (streaming, bulk loads, and snapshot exports) because storage and indexing patterns impact cost and performance.
- Monitor cluster health and JVM/heap metrics with Amazon CloudWatch and configure snapshot/backup procedures to protect indices.

## 📝 Quick Revision

> Amazon OpenSearch Service provides managed OpenSearch-compatible clusters for full-text search and analytics; use it when applications need indexed search or near-real-time analytics. Key considerations are index and shard design, access controls (VPC/IAM), monitoring, and snapshot/retention strategy.

## 🏷 Keywords

`OpenSearch domain` • `index` • `shard` • `replica` • `full-text search` • `aggregation` • `OpenSearch Dashboards` • `fine-grained access control` • `VPC endpoint` • `automated snapshots` • `cross-cluster replication` • `ingestion pipeline`
