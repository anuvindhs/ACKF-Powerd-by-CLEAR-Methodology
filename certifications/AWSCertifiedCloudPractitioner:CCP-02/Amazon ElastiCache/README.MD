# Amazon ElastiCache

`Amazon ElastiCache is a managed in-memory data store and cache service that supports Redis and Memcached engines. It keeps frequently accessed data in memory to reduce database and application latency. It usually sits between your application and primary databases or data stores to speed up reads and sometimes coordinate fast in-memory operations.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Managed in-memory cache for faster reads in front of databases = Amazon ElastiCache"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS provisions, operates, and patches the underlying physical infrastructure, networking, and the managed ElastiCache service platform. AWS manages installation and maintenance of supported cache engines (Redis and Memcached) on the managed nodes, including applying engine patches and handling host-level failures according to the chosen configuration. AWS secures the infrastructure layer, provides VPC networking integration, offers encryption options, and exposes monitoring metrics and APIs for the service.

**Customer responsibilities:** The customer designs how caching is used in the application, including what data is cached, cache key design, expiration policies, and cache invalidation logic. The customer configures clusters, node types, engine choice and versions, parameter groups, security groups, IAM access, backup and snapshot preferences where supported, and high availability options. The customer is responsible for securing data at the application level, managing client-side connection logic and retry behaviour, monitoring metrics and logs, and responding to performance or capacity issues by resizing or reconfiguring clusters.

**Patching responsibilities:** AWS patches the physical hosts, networking equipment, and hypervisor where applicable, as well as the managed ElastiCache service components and installed Redis or Memcached engines on the nodes. The customer does not patch operating systems on ElastiCache nodes but may need to plan for and test engine version upgrades and patch windows provided by AWS. The customer is responsible for patching any application code, SDKs, libraries, and systems that connect to ElastiCache, including updating client compatibility with engine versions and managing any supporting infrastructure they run outside of ElastiCache.

## 🎯 Commonly Used With

- Amazon RDS
- Amazon EC2
- Amazon Elastic Kubernetes Service (Amazon EKS)
- AWS Lambda
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or application client"]
    ALB["Application Load Balancer"]
    APP["Application servers (Amazon EC2 or containers)"]
    CACHE["Amazon ElastiCache (Redis/Memcached cluster)"]
    DB["Primary database (Amazon RDS or DynamoDB)"]

    U --> ALB
    ALB --> APP
    APP --> CACHE
    APP --> DB
    CACHE --> APP
    DB --> APP
```

## 💡 Top 5 Features

- Fully managed Redis and Memcached clusters, so you do not have to install or operate cache software on your own servers.
- In-memory data storage that provides very low-latency access to frequently read data compared to disk-based databases.
- Support for replication and cluster configurations to improve read scalability and availability when properly designed.
- Integration with Amazon VPC and security features such as security groups and encryption options to control network access and protect data in transit and at rest where supported.
- Monitoring through Amazon CloudWatch and management APIs that let you scale node sizes or cluster configurations as workload patterns change.

## ✅ Top 5 Use Cases

- Offloading frequent read queries from a relational database by caching query results to improve application response times.
- Storing user session data in memory so web and mobile applications can retrieve session information quickly across multiple application servers.
- Caching the results of expensive computations or API calls so that subsequent requests can be served faster without repeating the underlying work.
- Implementing distributed in-memory data structures such as counters, leaderboards, or queues using supported Redis features for fast operations.
- Providing a fast lookup layer for product catalogs, user profiles, or personalized content that is read often but updated less frequently in the primary data store.

## 🏗 Architecture Placement

Amazon ElastiCache typically resides inside a VPC alongside application servers and databases, acting as an in-memory layer between the application and persistent data stores. Application code running on Amazon EC2, containers, or serverless functions sends read and write requests directly to the cache using supported clients. The cache in turn does not call external systems itself but simply stores and serves data that the application writes or reads. It is usually accessed only from private subnets and not exposed directly to end users over the internet.

## 🌍 5 Real-World Examples

- A retail ecommerce site uses Amazon ElastiCache to cache product and pricing data so that catalog pages load faster during peak shopping events.
- An online gaming platform stores player session state and real-time game leaderboards in Amazon ElastiCache to support quick updates for thousands of concurrent players.
- A financial services application uses Amazon ElastiCache to cache results of complex risk calculations, reducing repeated processing on backend systems.
- A media streaming service keeps user watch history and recommendation inputs in Amazon ElastiCache so that personalized content can be generated quickly on each page view.
- A logistics tracking system uses Amazon ElastiCache to hold the most recent location updates for shipments, allowing dashboards to show near real-time positions without overloading the main database.

## 🎓 AWS Exam Clues

- Scenario mentions reducing database read load or latency by adding an in-memory cache layer in front of an existing database.
- Requirement calls for a managed Redis or Memcached service without the team managing servers or installing cache software.
- Question describes caching user sessions or frequently accessed key-value data shared across many application instances.
- Need to improve performance for read-heavy workloads where data can be safely cached and occasionally refreshed from a primary data store.
- Comparison between speeding up queries with a cache versus storing data permanently, where the cached data can be reconstructed from another durable source.

## 📝 Quick Revision

> Amazon ElastiCache is a managed in-memory cache service that supports Redis and Memcached to accelerate read-heavy workloads. Use it when you need faster access to frequently used data in front of databases or APIs. Costs are mainly driven by the number and size of cache nodes and chosen configurations, while you remain responsible for cache design, security settings, and monitoring.

## 🏷 Keywords

`In-memory cache` • `Redis` • `Memcached` • `Key-value store` • `Low latency reads` • `Read-heavy workloads` • `Session storage` • `Cache invalidation` • `Cluster mode` • `Replication` • `VPC integration` • `Database offload`
