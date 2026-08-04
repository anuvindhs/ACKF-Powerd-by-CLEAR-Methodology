# Amazon Neptune

`Amazon Neptune is a managed graph database service for storing and querying highly connected datasets using graph models. It operates as a regional, VPC-backed database cluster that supports graph query languages for property graph and RDF workloads. Neptune is typically used as the graph data store behind applications that require low-latency traversal and relationship queries.`

## 🗂 Resource Category

Database • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Deep relationship queries + managed VPC-backed graph database = Amazon Neptune"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Neptune service platform and the underlying physical infrastructure, including network, storage, and compute used to run the database; AWS secures and patches the service platform and the database engine runtime according to the managed service model; AWS manages automated backups and snapshot infrastructure as part of the service operation when configured through the Neptune control plane.

**Customer responsibilities:** The customer configures database parameters, parameter groups, subnet groups, security groups, IAM policies, authentication, access control, data modelling (schema), queries, and connection management; the customer is responsible for data integrity, query performance tuning, capacity planning, and any application-level encryption or key management choices that they implement; the customer monitors metrics, logs, and query behaviour and defines retention, backup, and restore policies through the Neptune APIs or console.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed database platform including the database engine runtime and managed operating system components used by Neptune; the customer is responsible for patching their application code, client drivers, libraries, frameworks, and any software running on compute instances that access Neptune; patching of guest operating systems is managed by AWS as part of the managed platform so customers do not patch the database host OS directly.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APP["Application servers"]
    NEP["Amazon Neptune cluster"]
    S3["Amazon S3 (bulk loader)"]
    CW["Amazon CloudWatch"]
    IAM["AWS IAM"]
    APP --> NEP
    APP --> S3
    NEP --> CW
    APP --> IAM
```

## 💡 Top 5 Features

- Managed graph database engine optimised for both property graph and RDF data models.
- Native support for graph query languages such as Apache TinkerPop Gremlin and SPARQL.
- Multi-instance cluster architecture with reader replicas and automated failover for high availability.
- Bulk data import from Amazon S3 using a Neptune bulk loader to ingest large graph datasets.
- Integration with Amazon CloudWatch for metrics and logs and support for encryption at rest with AWS KMS and TLS in transit.

## ✅ Top 5 Use Cases

- Real-time recommendation and personalization systems that require low-latency multi-hop relationship traversal.
- Knowledge graphs for integrating and querying heterogeneous enterprise data using RDF or property graph models.
- Fraud and link analysis that requires rapid traversal of complex relationships across large datasets.
- Network topology and dependency tracking for telecommunications or IT infrastructure management.
- Metadata and content relationship graphs for media and publishing platforms to power content discovery.

## 🏗 Architecture Placement

Amazon Neptune is deployed within an Amazon VPC as a regional, VPC-backed database cluster; application servers, containers, or Lambda functions in the same VPC or connected networks send query requests to the Neptune cluster endpoints. Neptune typically reads bulk data from Amazon S3 during import operations and emits metrics and logs to Amazon CloudWatch while access control is enforced via IAM, security groups, and optional encryption settings.

## 🎯 Commonly Used With

```
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Key Management Service
- Amazon S3
```

## 🌍 5 Real-World Examples

- Retail recommendation engine that stores product-customer interactions in a graph to produce multi-hop product suggestions in real time.
- Financial services fraud investigation system that traverses transaction and entity relationships to discover suspicious networks.
- Healthcare knowledge graph linking patient records, clinical concepts, and ontologies to support clinical decision workflows.
- Telecommunications network management storing device and circuit relationships to quickly identify impacted services during outages.
- Media platform storing content metadata and user interactions as a graph to improve discovery and related-content queries.

## 🎓 AWS Exam Clues

- Use when workloads need efficient multi-hop relationship traversal that is hard to express or slow in relational databases.
- Neptune is deployed inside a VPC and requires security groups and subnet groups for network access control.
- AWS manages the database platform and underlying infrastructure while customers manage schema, queries, and access policies.
- Choose Neptune when query patterns use Gremlin or SPARQL and when low-latency graph traversals are required.
- Consider read replicas and cluster architecture for read-scaling and to meet availability requirements.

## 📝 Quick Revision

> Amazon Neptune is a managed, VPC-backed graph database for property graph and RDF workloads supporting Gremlin and SPARQL. Use it for low-latency multi-hop traversals, but remember it is VPC-only, customers manage data, schema, queries and access controls, while AWS manages the underlying engine and infrastructure.

## 🏷 Keywords

`Property graph` • `RDF` • `Gremlin` • `SPARQL` • `Graph traversal` • `Neptune cluster` • `Reader replica` • `VPC-only` • `Bulk loader` • `Point-in-time recovery` • `Encryption at rest` • `CloudWatch logs`
