# Amazon Managed Service for Prometheus

`A managed, Prometheus-compatible service for ingesting, storing, and querying Prometheus metrics at scale; it accepts Prometheus remote_write and exposes PromQL-compatible query endpoints. It operates as a regional managed metrics backend and fits into observability pipelines as the durable storage and query layer for Prometheus-formatted metrics.`

## 🗂 Resource Category

Management and Governance • Analytics

## 🧠 Exam Memory Hook

> **Think: "Prometheus metrics + remote_write ingestion + PromQL queries = Amazon Managed Service for Prometheus"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the service control plane, the ingestion and storage platform, query endpoints, underlying regional infrastructure, and the managed service software stack; AWS secures and patches the underlying physical infrastructure and the managed service platform and maintains service availability of the managed components.

**Customer responsibilities:** The customer configures Prometheus-compatible clients or exporters to remote_write metrics, creates and configures workspaces and access controls, configures IAM policies and VPC endpoints where required, defines queries and dashboards in visualization tools, and monitors metric ingestion, query workloads, and cost and usage; the customer is also responsible for securing their instrumentation, credentials, and any client or self-hosted Prometheus components.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed service platform components that provide ingestion, storage, and query endpoints; customers patch and maintain any self-managed components such as self-hosted Prometheus servers, exporters, guest operating systems, application runtimes, libraries, and customer-deployed applications.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APP1["Instrumented application"]
    PROMCLIENT["Prometheus / remote_write client"]
    VPCEP["VPC Endpoint (PrivateLink)"]
    AMP["Amazon Managed Service for Prometheus"]
    GRAF["Amazon Managed Service for Grafana"]
    APP1 --> PROMCLIENT
    PROMCLIENT --> VPCEP
    VPCEP --> AMP
    GRAF --> AMP
```

## 💡 Top 5 Features

- Prometheus-compatible ingestion using the Prometheus remote_write protocol.
- PromQL-compatible query endpoints for querying stored metrics.
- Managed ingestion and storage of time-series metrics with workspace isolation.
- Integration with AWS identity, networking, and encryption controls such as IAM, VPC endpoints, and AWS KMS.
- Compatibility with visualization and alerting tools, notably Amazon Managed Service for Grafana.

## ✅ Top 5 Use Cases

- Centralize Prometheus metrics from multiple Kubernetes clusters by configuring cluster Prometheus to remote_write into AMP for cross-cluster observability.
- Provide a managed PromQL query backend for teams that want Prometheus query compatibility without operating long‑running Prometheus servers.
- Collect high-cardinality application and infrastructure metrics into a scalable, managed store to support incident investigation with PromQL.
- Use AMP as the metrics store to support dashboards and visualizations served by Amazon Managed Service for Grafana.
- Consolidate metrics from EC2, containers, and serverless instrumented applications into a single workspace for operational monitoring and alerting integrations.

## 🏗 Architecture Placement

Amazon Managed Service for Prometheus sits in the observability layer as a regional, account-level managed time-series metrics backend; Prometheus clients or exporters (remote_write) send metrics to the service, and visualization or alerting tools query it using PromQL. It commonly receives traffic via VPC endpoints (PrivateLink) or internet endpoints depending on configuration, and it connects to IAM and KMS for access control and encryption.

## 🎯 Commonly Used With

```
- Amazon CloudWatch
- AWS Identity and Access Management
- AWS Key Management Service
- Amazon VPC
- Amazon Managed Service for Grafana
```

## 🌍 5 Real-World Examples

- A financial trading platform configures Kubernetes Prometheus instances to remote_write latency and throughput metrics to AMP to support rapid incident investigation across clusters.
- A healthcare application centralizes metrics from data-processing pipelines into AMP so on-call teams can use PromQL to troubleshoot processing bottlenecks.
- A retail microservices architecture forwards exporter metrics to AMP and uses Amazon Managed Service for Grafana to build operational dashboards for checkout reliability.
- A telecommunications operations team forwards network function exporter metrics to AMP to maintain operational visibility across many edge locations.
- A SaaS provider stores container and application metrics in AMP to provide team-specific dashboards and to run PromQL-based reports for capacity planning.

## 🎓 AWS Exam Clues

- Use when requirements specify Prometheus compatibility and PromQL query support with a managed backend.
- Expect to configure Prometheus remote_write or compatible clients as the primary ingestion mechanism.
- Choose AMP to avoid operating long-running Prometheus servers while retaining PromQL for queries and dashboards.
- Secure access typically uses IAM and VPC endpoints (PrivateLink) rather than opening public ingestion endpoints when private connectivity is required.
- Consider data cardinality and ingestion/query workload impacts on cost and performance when designing metric instrumentation.

## 📝 Quick Revision

> A managed Prometheus-compatible service that ingests Prometheus remote_write data and exposes PromQL queries; use it when you need Prometheus compatibility without operating the storage and query platform. Important considerations include secure access (IAM and VPC endpoints), and the operational impact of high-cardinality metrics and ingestion rates on cost and query performance.

## 🏷 Keywords

`Prometheus` • `PromQL` • `remote_write` • `workspace` • `time-series metrics` • `ingestion` • `high-cardinality` • `VPC Endpoint` • `AWS KMS` • `IAM` • `Amazon Managed Service for Grafana` • `observability`
