# Amazon ElastiCache

`Amazon ElastiCache is a managed in-memory data store and cache service supporting Redis and Memcached engines. It sits between your application and primary data stores to return frequently accessed data with very low latency. AWS manages the cache clusters so you can focus on data structures, scaling configuration, and integration with your applications.`

## 🗂 Resource Category

Database

## 🧠 Exam Memory Hook

> **Think: "Microseconds read cache for hot data in memory = Amazon ElastiCache"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS manages and patches the physical infrastructure, networking, and the managed ElastiCache control plane. AWS operates the cache node hardware and handles installation and patching of the Redis or Memcached engine binaries according to the configured maintenance process. AWS is responsible for availability of service endpoints within the service's design, basic monitoring metrics for the service, and integration with supporting AWS services such as Amazon CloudWatch and AWS Identity and Access Management (IAM).

**Customer responsibilities:** The customer designs the caching strategy, including which data to cache, eviction patterns, and key naming conventions. The customer configures clusters, node types, parameter groups, security groups, subnet groups, and backup or replication settings where supported. The customer secures data by configuring IAM policies, VPC security controls, encryption options where available, and Redis or Memcached security configurations. The customer monitors application-level performance, cache hit ratio, memory usage, and handles scaling actions, version upgrades, and operational runbooks. The customer is responsible for protecting and validating the application data stored in the cache and coordinating cache use with primary data stores.

**Patching responsibilities:** AWS patches the underlying physical servers, networking components, operating systems on cache nodes, and the managed Redis or Memcached engine software used by ElastiCache. The customer manages patching and updates for any client SDKs, application code, and libraries that interact with ElastiCache. There is no customer-accessible guest operating system on cache nodes, so OS-level patching on those nodes is not performed by the customer. The customer remains responsible for validating application compatibility with engine version upgrades and for maintaining any application-side logic that relies on specific engine features or behaviors.

## 🎯 Commonly Used With

- Amazon RDS
- Amazon EC2
- Amazon EKS
- AWS Lambda
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or client app"]
    ALB["Application Load Balancer"]
    APP["App layer (EC2/ECS/EKS/Lambda)"]
    CACHE["Amazon ElastiCache (Redis/Memcached)"]
    DB["Primary database (Amazon RDS/Aurora/DynamoDB)"]

    U --> ALB
    ALB --> APP
    APP --> CACHE
    APP --> DB
    CACHE --> APP
    DB --> APP
```

## 💡 Top 5 Features

- Managed in-memory caching with Redis and Memcached engines to reduce read latency and offload traffic from primary databases.
- Support for Redis data structures such as strings, lists, sets, and hashes to implement application features like sessions, leaderboards, and counters.
- Cluster mode and sharding support for Redis to scale read and write throughput by distributing keys across multiple shards.
- Integration with Amazon VPC and security controls to keep cache traffic within private networks and apply fine-grained access policies.
- Monitoring and configuration features such as parameter groups, maintenance windows, and metrics integration to manage performance and operations.

## ✅ Top 5 Use Cases

- Caching frequently read database queries so a high-traffic web application can handle spikes in read load without overloading the primary database.
- Storing user session data in Redis so stateless application servers can quickly retrieve and update session state with low latency.
- Implementing rate limiting or counters where the application requires atomic increments and fast updates stored in an in-memory data structure.
- Maintaining real-time leaderboards or gaming state where quick reads and writes of small data structures are critical.
- Using Redis as a transient message or task buffer where low-latency access and simple data structures are more important than long-term durability.

## 🏗 Architecture Placement

Amazon ElastiCache typically runs inside a VPC and is accessed by application components such as EC2 instances, containers, or Lambda functions. It usually sits between the application and durable data stores like Amazon RDS, Amazon Aurora, or Amazon DynamoDB to cache hot data. Network paths are private, and security groups and subnet groups define which resources can reach the cache nodes. Failure boundaries include individual cache nodes, shards, and clusters, so applications should be designed to tolerate cache node restarts or data loss since the cache is not a primary system of record.

## 🌍 5 Real-World Examples

- A retail e-commerce platform stores product catalog query results in ElastiCache so that product listing pages load quickly during seasonal traffic peaks.
- A social media application uses Redis in ElastiCache to manage user timelines and notifications, improving perceived responsiveness when users refresh their feeds.
- A financial services portal keeps user session tokens and personalization data in ElastiCache so application servers can remain stateless across multiple Availability Zones.
- A media streaming service caches user entitlement checks and metadata lookups in ElastiCache to reduce repeated reads against the subscriber database.
- An online education platform uses ElastiCache to store leaderboard scores and progress counters so that real-time course dashboards refresh rapidly for many concurrent students.

## 🎓 AWS Exam Clues

- Requirement mentions sub-millisecond or very low-latency read access to hot data that is also stored in a separate durable database.
- Scenario describes offloading read pressure from a relational database without changing the primary data store or data model.
- Workload needs fast access to session data, counters, or leaderboards using Redis data structures managed as a service.
- Design requires in-memory caching within a VPC with security group controls rather than relying on client-side caching only.
- Question emphasizes that the cache is non-authoritative and can be rebuilt from the main database if it fails, pointing to a managed in-memory cache service.

## 📝 Quick Revision

> Amazon ElastiCache is a managed in-memory cache using Redis or Memcached, placed between applications and primary data stores to reduce latency and database load. Use it when you need very fast access to frequently read or transient data without changing your system of record. Consider cache invalidation strategies, replication or cluster mode design, failure behavior where cached data can be lost, and cost of large in-memory node types when sizing clusters.

## 🏷 Keywords

`In-memory cache` • `Redis` • `Memcached` • `Cache cluster` • `Sharding` • `Cache hit ratio` • `Session store` • `Hot data` • `Low-latency reads` • `VPC integration` • `Non-authoritative data` • `Database offload`
