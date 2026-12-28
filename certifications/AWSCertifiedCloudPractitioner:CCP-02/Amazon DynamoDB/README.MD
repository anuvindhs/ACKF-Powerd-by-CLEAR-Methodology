# Amazon DynamoDB

`Amazon DynamoDB is a fully managed NoSQL database service designed for key-value and document data models. It operates with low latency and seamless scalability, supporting applications requiring high throughput and availability. It typically fits into AWS architectures as the backend database optimized for use cases needing rapid and flexible data access without traditional relational schemas.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "NoSQL database + managed scaling + key-value and document data = Amazon DynamoDB"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates the underlying hardware, software platform, and managed service infrastructure including data replication, partitioning, and automatic scaling. AWS secures the storage and network infrastructure, maintains high availability, and handles platform patching and updates. AWS ensures the service remains operational and performant without user intervention in infrastructure management.

**Customer responsibilities:** The customer configures tables, indexes, capacity modes, permissions, security policies, and data models. Customers are responsible for securing data access through IAM policies, application-level encryption, monitoring usage, and managing backups as needed. They also design application queries, maintain data integrity, and optimize throughput according to application needs.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed database platform automatically. Customers are responsible for patching any application code, libraries, and dependencies they deploy interacting with DynamoDB, as there is no guest OS or environment to patch in this managed service.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon API Gateway
- Amazon CloudWatch
- AWS Identity and Access Management
- AWS Glue

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Client Application"]
    APIGW["Amazon API Gateway"]
    L["AWS Lambda"]
    DDB["Amazon DynamoDB"]
    C --> APIGW
    APIGW --> L
    L --> DDB
    CloudWatch["Amazon CloudWatch"]
    L --> CloudWatch
    DDB --> CloudWatch
```

## 💡 Top 5 Features

- Fully managed NoSQL database service with key-value and document data models
- Supports on-demand and provisioned throughput capacity modes for flexible scaling
- Global tables support multi-region, multi-master replication for high availability
- Integration with AWS Lambda enables serverless application development
- Fine-grained access control using AWS Identity and Access Management (IAM) policies

## ✅ Top 5 Use Cases

- Storing session state for web and mobile applications requiring low latency data access
- Handling IoT telemetry data with rapid writes and occasional reads
- Supporting e-commerce shopping cart data with flexible schema requirements
- Implementing leaderboards and real-time gaming state storage
- Maintaining user profiles for social media applications with dynamic attributes

## 🏗 Architecture Placement

Amazon DynamoDB serves as a backend database in AWS architectures, accessed directly or through intermediary services such as AWS Lambda and Amazon API Gateway. Client applications send data requests to it for storage or retrieval, often within serverless or microservices architectures. It typically connects to monitoring tools like Amazon CloudWatch and is regional, storing data within a specific geographic AWS region.

## 🌍 5 Real-World Examples

- A healthcare provider uses DynamoDB to store and access electronic health records with low latency and high availability to support patient care applications.
- A retail company manages session information and user preferences in DynamoDB for their e-commerce platform to provide personalized experiences.
- A telecommunications firm collects IoT sensor data into DynamoDB for real-time analysis and monitoring of network equipment.
- A media streaming service tracks user watch history and preferences in DynamoDB for recommendation algorithms.
- A logistics company uses DynamoDB to track package locations dynamically as shipments move through distribution centers.

## 🎓 AWS Exam Clues

- Used for key-value and document NoSQL data storage in a fully managed service
- Supports on-demand scaling without server management
- Integrates natively with AWS Lambda for serverless architectures
- Fine-grained access control via IAM policies and encryption support
- Data replication across regions using global tables for resilience

## 📝 Quick Revision

> Amazon DynamoDB is a managed NoSQL database for key-value and document data with flexible scaling and high availability. It is used when applications require low latency access and on-demand capacity. Access control is managed through IAM, and costs depend on data read/write throughput and storage.

## 🏷 Keywords

`NoSQL` • `key-value` • `document database` • `fully managed` • `provisioned capacity` • `on-demand capacity` • `global tables` • `AWS Lambda integration` • `IAM policies` • `serverless` • `low latency` • `scalable`
