# Amazon DynamoDB

`Amazon DynamoDB is a fully managed NoSQL key-value and document database that stores data in tables with primary keys. It is designed for applications that need consistent, single-digit millisecond read and write performance at virtually any scale. It commonly sits behind APIs, microservices, and event-driven workloads that require predictable performance and flexible scaling without managing database servers.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Massive scale + key-value NoSQL with millisecond reads/writes = Amazon DynamoDB"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the physical infrastructure, networking, storage, and the managed DynamoDB database platform. AWS manages the control plane APIs, replication mechanisms, automatic partitioning, and underlying operating systems and database engine software used to provide DynamoDB. AWS is responsible for durability of data stored in DynamoDB according to the service design, and for security of the cloud infrastructure that runs the service.

**Customer responsibilities:** The customer designs table schemas including partition and sort keys, secondary indexes, and item structure to match access patterns. The customer configures capacity mode (on-demand or provisioned), auto scaling policies, encryption settings, point-in-time recovery, TTL, and global tables when needed. The customer manages Identity and Access Management policies, fine-grained access control, application-side validation, data modeling, backup and restore usage, monitoring and alarm thresholds, and integration with other services.

**Patching responsibilities:** AWS patches the underlying hardware, hypervisors, operating systems, and the managed DynamoDB service software that stores and replicates data. Customers do not manage a guest operating system or database engine in DynamoDB, so there is no OS-level or database software patching for them to perform. Customers remain responsible for updating and securing any application code, SDKs, and client-side libraries that interact with DynamoDB, including schema migrations and data transformation logic in their applications.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon API Gateway
- Amazon Kinesis Data Streams
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Client application"]
    API["Amazon API Gateway"]
    L["AWS Lambda (business logic)"]
    DDB["Amazon DynamoDB (NoSQL table)"]
    SQS["Amazon SQS (decoupling queue)"]
    KDS["Amazon Kinesis Data Streams (event stream)"]
    CW["Amazon CloudWatch (metrics and alarms)"]

    C --> API
    API --> L
    L --> DDB
    L --> SQS
    L --> KDS
    DDB --> CW
    SQS --> L
    KDS --> L
```

## 💡 Top 5 Features

- Fully managed key-value and document store that removes the need to operate database servers for workloads with simple access patterns.
- Flexible capacity modes with provisioned throughput and on-demand options help match cost and performance to steady or unpredictable traffic.
- Global tables can be configured to replicate data across multiple AWS Regions for multi-Region read/write access and resilience requirements.
- Automatic partitioning and re-partitioning of data based on partition keys allows DynamoDB to handle increasing data volume and request rates without redesigning infrastructure.
- Fine-grained security with IAM and optional item-level access control enables least-privilege data access for applications and users.

## ✅ Top 5 Use Cases

- High-traffic web and mobile backends that require consistent low-latency reads and writes without managing relational schemas or database servers.
- Shopping carts, session stores, and user profile stores where access patterns are simple key-based lookups and updates at large scale.
- IoT device state tracking and telemetry storage where each device has a unique key and events must be ingested continuously with variable throughput.
- Gaming leaderboards and player state storage where predictable performance at scale is needed for frequently updated items by key.
- Event-driven microservices storing aggregates or projections from event streams to support fast queries by well-defined keys.

## 🏗 Architecture Placement

Amazon DynamoDB typically sits in the data layer of an application architecture as a regional managed NoSQL database that application code calls via AWS SDKs or service integrations. Requests usually originate from compute such as AWS Lambda, Amazon EC2, Amazon ECS tasks, or API Gateway-backed services. It often works alongside messaging and streaming services that buffer or fan out writes, and it may feed analytics or search systems through export or streaming integrations. Its failure boundaries are Region-level for a table, with optional cross-Region replication when global tables are configured.

## 🌍 5 Real-World Examples

- A retail mobile app stores user carts and wish lists in DynamoDB so customers can retrieve and update their data quickly during traffic peaks.
- A logistics platform keeps the latest location and status for each shipment in DynamoDB, enabling fast lookups by tracking ID for customer service.
- A media streaming service stores playback state and personalized settings per user in DynamoDB to provide consistent experiences across devices.
- A telecommunications provider records current configuration and status for network devices in DynamoDB to support near real-time dashboards and change workflows.
- An education platform stores course progress and achievements in DynamoDB so that instructors and learners can access up-to-date information with predictable latency.

## 🎓 AWS Exam Clues

- Requirement mentions single-digit millisecond latency at any scale for key-based lookups without managing database servers, pointing to Amazon DynamoDB rather than Amazon RDS.
- Workload has simple access patterns with known partition keys and needs to handle sudden large traffic spikes, suggesting DynamoDB with on-demand capacity mode.
- Scenario requires multi-Region active-active writes with asynchronous replication at the database layer, which is a fit for DynamoDB global tables.
- There is a need for serverless, highly scalable storage tightly integrated with AWS Lambda or API Gateway, favouring DynamoDB over running a database on EC2.
- Design asks for item-level security using IAM policies directly on database records, which aligns with DynamoDB fine-grained access control.

## 📝 Quick Revision

> Amazon DynamoDB is a fully managed NoSQL key-value and document database for workloads that need predictable low-latency access at large scale without running database servers. Use it when access patterns are well understood, primarily key-based, and the application can work with a non-relational schema. Consider partition key design, capacity mode, and global tables configuration because they affect performance, fault isolation, and cost.

## 🏷 Keywords

`NoSQL` • `Key-value` • `Document store` • `Partition key` • `Sort key` • `Global tables` • `Provisioned capacity` • `On-demand capacity` • `Secondary index` • `Point-in-time recovery` • `Time to Live (TTL)` • `Fine-grained IAM access`
