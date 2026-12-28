# Amazon Neptune

`Amazon Neptune is a managed graph database service that supports property graphs and RDF graph models. It is designed for applications that need to store and query highly connected data using graph query languages. It typically sits in a VPC as a backend database for applications running on services such as Amazon EC2, containers, or serverless compute.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Graph relationships + millisecond graph traversals = Amazon Neptune"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS manages and patches the underlying hardware, storage, networking, and database service platform that runs Amazon Neptune. AWS operates the control plane, automates deployment of database instances, coordinates managed backups when enabled, and handles replication within a Neptune cluster. AWS also manages the graph database engine binaries, applies engine updates during defined maintenance windows, and secures the infrastructure that hosts the service.

**Customer responsibilities:** The customer designs the graph data model, creates and maintains schemas or ontologies where applicable, and manages all data stored in Neptune. The customer configures cluster size, instance classes, subnet groups, parameter groups, backup and retention settings, and encryption options, and they integrate Neptune with applications and networking in their VPC. The customer must configure identity and access management, database users or endpoints, query patterns, performance tuning, monitoring alerts, and operational runbooks such as backup validation and recovery testing.

**Patching responsibilities:** AWS patches and maintains the physical servers, networking devices, storage systems, and the Neptune database engine software. The customer is responsible for updating their client applications, query logic, and any libraries or drivers used to connect to Neptune. There is no customer-managed guest operating system layer inside the managed service, so OS-level patching within the database instances is handled by AWS, while the customer remains responsible for patching any compute resources that call Neptune, such as EC2 instances, containers, or Lambda functions.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon Elastic Container Service
- Amazon EKS
- AWS Lambda
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Application user"]
    API["Application API (ECS/EKS/EC2/Lambda)"]
    ALB["Application Load Balancer"]
    VPC["Amazon VPC"]
    NEP["Amazon Neptune cluster"]
    CW["Amazon CloudWatch (metrics/logs)"]
    KMS["AWS KMS (encryption keys)"]

    U --> ALB
    ALB --> API
    API --> VPC
    VPC --> NEP
    NEP --> CW
    NEP --> KMS
```

## 💡 Top 5 Features

- Managed graph database engine that supports property graph and RDF models to store and query highly connected data efficiently.
- Support for graph query languages such as Apache TinkerPop Gremlin and SPARQL to traverse complex relationships with concise queries.
- Clustered architecture with reader endpoints that can be used to offload read traffic from the primary writer for improved read scalability.
- Integration with Amazon VPC for network isolation and control over access paths to the database from application tiers.
- Support for encryption at rest and in transit, when configured, to help protect sensitive relationship data used in applications such as identity graphs.

## ✅ Top 5 Use Cases

- Building a recommendation engine where the application must quickly traverse user, product, and interaction relationships to generate suggestions with low-latency queries.
- Implementing a knowledge graph for a content platform where articles, authors, topics, and references are interconnected and must be queried flexibly by relationships.
- Managing an identity and access graph for an enterprise where users, groups, permissions, and resources form complex relationships that need frequent traversal.
- Supporting fraud detection workloads where transactions, accounts, devices, and locations are modeled as a graph to identify suspicious patterns of connected activity.
- Modeling network and IT asset topologies so operations teams can quickly understand dependencies between services, servers, and infrastructure components during incidents.

## 🏗 Architecture Placement

Amazon Neptune typically runs inside a VPC as a backend data store, accessed by application services running on EC2, containers, or Lambda through private endpoints. It often sits behind an API layer or microservices that translate business operations into graph queries, while monitoring tools pull metrics and logs from Neptune into observability services. Network controls such as security groups and routing are used to restrict which subnets and services can connect to Neptune. In multi-tier architectures it replaces or complements other databases when relationship-centric queries become a primary workload requirement.

## 🌍 5 Real-World Examples

- A retail platform uses Amazon Neptune to power a recommendations microservice that traverses customer browsing history, product relationships, and social interactions to present relevant items.
- A telecommunications provider stores network topology and service dependencies in Amazon Neptune so operations engineers can quickly assess impact during outages and plan maintenance windows.
- A healthcare research organization uses Amazon Neptune to model relationships between genes, diseases, and treatments, enabling researchers to run complex association queries on connected data.
- A financial services firm builds an investigation tool on Amazon Neptune that maps relationships among accounts, devices, and transactions to support fraud analysis teams.
- An education technology platform uses Amazon Neptune to represent prerequisite relationships among courses and skills, helping generate personalized learning paths for students.

## 🎓 AWS Exam Clues

- Requirement focuses on traversing complex relationships or many hops in connected data rather than simple table joins, suggesting a graph database like Amazon Neptune.
- Scenario mentions graph models, property graphs, RDF, or the need to use Gremlin or SPARQL, which aligns directly with Amazon Neptune capabilities.
- Workload description emphasizes relationship-heavy queries with low latency across highly connected data, differentiating Neptune from relational or key-value databases.
- Design question highlights running a managed graph store inside a VPC with fine-grained network control, pointing to Neptune rather than self-managed graph databases on EC2.
- Use case calls for separating graph traversal workloads from transactional or analytic relational databases, indicating Neptune as a specialized store for connected data.

## 📝 Quick Revision

> Amazon Neptune is a managed graph database for workloads where relationships between data are the primary query concern. Use it when applications need fast traversals across highly connected entities with graph query languages such as Gremlin or SPARQL. Consider how many read replicas are required, how it integrates into your VPC and security model, and that graph modeling and query design strongly affect performance and cost.

## 🏷 Keywords

`Graph database` • `Property graph` • `RDF` • `Gremlin` • `SPARQL` • `Highly connected data` • `Relationship queries` • `Read replica endpoint` • `VPC integration` • `Encrypted at rest` • `Clustered graph engine` • `Knowledge graph`
