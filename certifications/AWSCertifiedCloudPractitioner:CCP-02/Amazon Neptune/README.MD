# Amazon Neptune

`Amazon Neptune is a fully managed graph database service that stores and queries data as relationships rather than rows or documents. It supports popular graph models and query languages such as property graphs with Gremlin and RDF with SPARQL. It is typically used by applications that need to navigate complex, highly connected data with low-latency graph queries.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Managed graph database for highly connected data and relationship queries = Amazon Neptune"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and patches the physical infrastructure, networking, storage, and managed Neptune database engine across Availability Zones. AWS manages automated deployment of Neptune clusters and instances, handles the database engine software lifecycle such as upgrades during configured maintenance windows, and provides backup capabilities and replication features as part of the service. AWS secures the underlying hardware, the service control plane, and the built-in mechanisms to integrate with services such as AWS Identity and Access Management and Amazon VPC.

**Customer responsibilities:** The customer designs the data model and graph structure, defines schemas where applicable, and writes queries using Gremlin or SPARQL. The customer configures cluster size, instance classes, parameter groups, subnet groups, encryption settings, backup and maintenance preferences, and access controls such as IAM policies and VPC security groups. The customer is responsible for securing their data, managing user and application permissions, monitoring performance and logs, optimizing queries, and integrating Neptune with their applications and other AWS services.

**Patching responsibilities:** AWS is responsible for patching and updating the underlying physical hosts, networking, storage systems, and the Neptune database engine software according to the service’s maintenance model. The customer does not patch operating systems for Neptune database instances because the OS layer is managed as part of the service, but the customer must test and plan for engine version changes within their applications. The customer is responsible for updating application code, drivers, client libraries, and any external components that connect to Neptune, as well as managing data migrations or compatibility testing when changing versions or configurations.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Lambda

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User-facing app (web/mobile)"]
    APIGW["API layer or backend service"]
    VPC["Amazon VPC (private subnets)"]
    NEP["Amazon Neptune cluster"]
    CW["Amazon CloudWatch (metrics & logs)"]
    S3["Amazon S3 (data export/import)"]

    U --> APIGW
    APIGW --> VPC
    VPC --> NEP
    NEP --> CW
    S3 --> NEP

    U === "User actions trigger graph queries" === APIGW
    NEP === "Graph queries (Gremlin/SPARQL)" === APIGW
```

## 💡 Top 5 Features

- Fully managed graph database engine that supports property graph and RDF models for working with highly connected data.
- Support for Gremlin and SPARQL query languages, allowing developers to choose the graph model and syntax suited to their application.
- High-performance graph traversal optimized for exploring complex relationships, such as recommendations or network analysis.
- Integration with Amazon VPC for network isolation and with AWS Identity and Access Management for access control to the Neptune APIs.
- Built-in support for backups and replication across multiple Availability Zones to increase data durability and availability when configured.

## ✅ Top 5 Use Cases

- Building recommendation engines that suggest related products, content, or connections based on complex relationships among users, items, and interactions.
- Modelling and querying social networks or collaboration graphs where relationships between people, groups, and activities are central.
- Managing knowledge graphs or metadata catalogs to link concepts, documents, and entities for search and discovery applications.
- Supporting fraud detection and risk analysis by analysing relationships among accounts, transactions, and devices to identify suspicious patterns.
- Implementing network or IT asset graphs to understand dependencies among systems, services, and infrastructure components for impact analysis and change planning.

## 🏗 Architecture Placement

Amazon Neptune typically runs inside a customer Amazon VPC in private subnets and is accessed by application servers, microservices, or analytics tools that need to run graph queries. Applications hosted on Amazon EC2, containers, serverless functions, or on-premises environments connect to Neptune using supported graph query protocols over the network. Neptune often sits alongside other data stores, with data ingested from transactional systems or data lakes and then queried to understand relationships. Monitoring and operational visibility usually come from Amazon CloudWatch and related logging services that collect metrics and logs from Neptune.

## 🌍 5 Real-World Examples

- A retail company uses Amazon Neptune to maintain a product and customer interaction graph so its e-commerce site can power real-time product recommendations based on browsing and purchase patterns.
- A telecommunications provider uses Amazon Neptune to model network devices, connections, and dependencies, improving incident impact analysis and maintenance planning.
- A financial services organization uses Amazon Neptune to analyse relationships among accounts, payments, and devices to help identify complex fraud rings.
- A healthcare research team uses Amazon Neptune to build a knowledge graph of medical terms, studies, and outcomes, improving discovery of related research and potential treatment connections.
- An online learning platform uses Amazon Neptune to track relationships among courses, topics, and learner behavior to personalize course recommendations and learning paths.

## 🎓 AWS Exam Clues

- Requirement mentions a fully managed graph database for highly connected data or relationship-centric queries using Gremlin or SPARQL.
- Scenario talks about social networks, recommendation engines, or knowledge graphs that need to traverse complex relationships efficiently.
- Question emphasizes storing entities and their relationships in a graph structure rather than tables or documents.
- Architecture includes applications in a VPC needing low-latency graph traversals with a managed database rather than self-hosted graph engines on Amazon EC2.
- Comparison with Amazon RDS or Amazon DynamoDB highlights that the workload is graph-oriented rather than relational or key-value based.

## 📝 Quick Revision

> Amazon Neptune is a fully managed graph database service for storing and querying highly connected data using Gremlin or SPARQL. Use it when relationships and graph traversals are central to your workload, such as recommendations or social networks. Access control is managed with IAM and VPC networking, and costs are driven mainly by provisioned instances, storage, and data transfer.

## 🏷 Keywords

`Graph database` • `Property graph` • `RDF` • `Gremlin` • `SPARQL` • `Highly connected data` • `Graph traversal` • `Knowledge graph` • `Recommendation engine` • `Social network modelling` • `VPC integration` • `Managed database service`
