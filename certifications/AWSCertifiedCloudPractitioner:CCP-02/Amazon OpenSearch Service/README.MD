# Amazon OpenSearch Service

`Amazon OpenSearch Service is a managed service for searching, indexing, and analysing large volumes of data. It is commonly used to power log analytics, observability, and application search. It usually sits behind applications or data pipelines that need fast text search and near real-time analysis.`

## 🗂 Resource Category

Analytics • Database

## 🧠 Exam Memory Hook

> **Think: search and log analytics with managed OpenSearch clusters = Amazon OpenSearch Service**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying AWS infrastructure, the managed service platform, and the control plane for Amazon OpenSearch Service. AWS maintains and patches the physical hardware, network, virtualization layer, and service software that runs the managed domain or serverless environment. AWS is also responsible for the availability and durability characteristics of the managed service components it runs, within the service model and configuration.

**Customer responsibilities:** The customer configures the domain or serverless collection, access control, data ingestion, index design, retention choices, network placement, and monitoring. The customer remains responsible for the data stored in OpenSearch, search queries, document mappings, application code, and any security configuration they choose such as IAM policies, network access, encryption settings, and fine-grained access control. The customer also maintains upstream applications, log producers, dashboards, alerts, and any integrations used for ingestion or remediation.

**Patching responsibilities:** AWS patches the underlying physical infrastructure, host operating system, and the managed OpenSearch service platform that it operates. The customer does not patch the managed service nodes directly, but remains responsible for upgrading client libraries, ingestion agents, application code, index mappings, and any custom integrations. If OpenSearch is deployed on customer-managed infrastructure outside the managed service, then those underlying compute resources would be patched by the customer instead, but that is not the managed service model.

## 🎯 Commonly Used With

- Amazon CloudWatch
- AWS Identity and Access Management
- Amazon S3
- AWS Lambda
- Amazon VPC

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Users or applications"]
    L["Application Load Balancer"]
    A["Application on Amazon EC2 or containers"]
    P["Log and event sources"]
    O["Amazon OpenSearch Service"]
    S["Amazon S3"]
    M["Amazon CloudWatch"]
    U --> L
    L --> A
    P --> O
    A --> O
    O --> S
    O --> M
```

## 💡 Top 5 Features

- Full-text search lets applications find matching documents by keywords, terms, and fields.
- Indexing stores data in a search-friendly structure so queries can return results quickly compared with scanning raw records.
- Aggregation support helps analyse log and event data by grouping and summarising fields.
- Managed clusters or serverless collections reduce the need to run the search engine software yourself.
- Integration with dashboards and visualisation tools helps teams explore search and observability data.

## ✅ Top 5 Use Cases

- Searching product catalog data on an e-commerce site when users need fast text-based filtering and relevance ranking.
- Analysing application and infrastructure logs to troubleshoot errors and understand traffic patterns.
- Powering observability dashboards for metrics, logs, and traces that need searchable, queryable storage.
- Implementing document search for internal knowledge bases or customer support portals.
- Searching security events to help analysts investigate suspicious activity and correlate records.

## 🏗 Architecture Placement

Amazon OpenSearch Service usually sits in the data and search layer of an application architecture. Applications, log shippers, or analytics pipelines send indexed documents and queries to it, and dashboards or search APIs read results from it. It often connects to Amazon S3 for archived data, Amazon CloudWatch for monitoring, and IAM and VPC controls for access and network placement.

## 🌍 5 Real-World Examples

- A retail website stores product documents in OpenSearch so customers can search by brand, category, and attributes.
- A healthcare portal indexes audit and application logs in OpenSearch to help support teams investigate access issues.
- A financial services team uses OpenSearch to search transaction support logs and operational events for troubleshooting.
- A media platform sends server logs to OpenSearch so engineers can inspect errors and user activity during incidents.
- A government department uses OpenSearch to provide searchable access to internal policy documents and case records.

## 🎓 AWS Exam Clues

- The requirement mentions search, indexing, or fast retrieval of documents rather than relational transactions.
- The workload involves log analytics, observability, or text search across large datasets.
- The service is managed, so the customer configures data and access while AWS runs the platform.
- The scenario needs queryable search results, not object storage or a traditional SQL database.
- The clue points to search and analytics together, which can overlap with logging solutions but is not the same as a simple database.

## 📝 Quick Revision

> Amazon OpenSearch Service is a managed search and analytics service for indexing data, running search queries, and analysing logs or documents. Use it when you need searchable content or operational analytics rather than relational transactions. Remember that AWS manages the platform, while the customer controls data, access, index design, and the main cost drivers such as stored data and processing capacity.

## 🏷 Keywords

`search` • `indexing` • `documents` • `full-text query` • `log analytics` • `aggregations` • `dashboards` • `managed domain` • `serverless collection` • `IAM access` • `fine-grained access control` • `VPC`
