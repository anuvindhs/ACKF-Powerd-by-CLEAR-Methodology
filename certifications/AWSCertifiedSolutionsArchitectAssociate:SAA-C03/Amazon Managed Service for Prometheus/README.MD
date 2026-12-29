# Amazon Managed Service for Prometheus

`Amazon Managed Service for Prometheus is a managed monitoring service that runs the open source Prometheus-compatible time series database. It lets you ingest, store, and query metrics using PromQL without operating Prometheus servers. It typically sits in observability architectures collecting metrics from container, compute, and application workloads.`

## 🗂 Resource Category

Analytics • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Prometheus metrics + managed, scalable storage = Amazon Managed Service for Prometheus"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying infrastructure, control plane, and managed Prometheus-compatible data plane, including scaling, availability configurations, and platform patching. AWS manages the service APIs, authentication integration with AWS Identity and Access Management, and the lifecycle of workspaces that hold metric data. AWS is responsible for patching and updating the managed Prometheus-compatible engine and the underlying operating environments that run the service components.

**Customer responsibilities:** The customer designs the metrics strategy, configures and runs Prometheus-compatible collectors (such as exporters or agents) in their environments, and configures ingestion into Amazon Managed Service for Prometheus workspaces. The customer manages IAM policies, workspace access control, retention configuration, and query usage through PromQL, including performance and cost impacts of queries. The customer must secure their workloads that emit metrics, monitor the health and cost of their observability solution, and integrate alerts or dashboards using other services where required.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, storage, hypervisors, and the managed Prometheus-compatible platform that stores and serves metrics. There is no customer-managed guest operating system for the service components because it is fully managed, but customers remain responsible for patching operating systems, container images, and application code where metrics exporters or agents run. Customers patch any libraries, dependencies, and application code that emit metrics, while AWS patches the managed monitoring backend and related runtimes that AWS controls.

## 🎯 Commonly Used With

- Amazon EKS
- Amazon ECS
- Amazon EC2
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DEV["Developers / DevOps"]
    APP["Application Pods / Services"]
    EKS["Amazon EKS cluster"]
    ECS["Amazon ECS services"]
    EC2["Amazon EC2 instances"]
    EXP["Prometheus-compatible exporters / agents"]
    AMP["Amazon Managed Service for Prometheus workspace"]
    CW["Amazon CloudWatch (dashboards/alarms)"]
    IAM["AWS Identity and Access Management"]

    DEV --> CW
    DEV --> AMP

    APP --> EXP
    EKS --> EXP
    ECS --> EXP
    EC2 --> EXP

    EXP --> AMP

    AMP --> CW

    DEV --> IAM
    IAM --> AMP
    IAM --> CW
```

## 💡 Top 5 Features

- Managed, horizontally scalable storage for Prometheus-compatible metrics helps handle high-cardinality or large-volume metric workloads without operating Prometheus servers yourself.
- Native PromQL query support lets existing Prometheus users reuse queries and skills without changing query language or client libraries.
- Workspace-based multi-tenant isolation allows teams or environments to separate metric data and access control boundaries for security and governance.
- Integration with AWS Identity and Access Management provides fine-grained access control over who can read or write metrics and run queries.
- Regional managed service design reduces the need to manage cross-region Prometheus federation topologies within your own infrastructure.

## ✅ Top 5 Use Cases

- Monitoring Kubernetes workloads on Amazon EKS where teams want Prometheus-compatible metrics without managing stateful Prometheus servers or persistent storage.
- Collecting metrics from Amazon ECS or Amazon EC2-based microservices that already expose Prometheus endpoints, centralizing metrics in a managed backend.
- Supporting SRE teams migrating from self-managed Prometheus to a managed solution while preserving existing PromQL alerts and dashboards.
- Building a standardized platform observability stack where multiple application teams push metrics to isolated workspaces with centralized governance.
- Handling bursty or rapidly growing metrics workloads without re-architecting on-premises Prometheus clusters or manually sharding metric storage.

## 🏗 Architecture Placement

Amazon Managed Service for Prometheus typically sits in the observability layer of a regional architecture, receiving metric data from workloads running on Amazon EKS, Amazon ECS, Amazon EC2, or other environments. Prometheus-compatible agents or exporters scrape or receive metrics from applications and then remote-write them into managed workspaces. Dashboards, alerting systems, or analysis tools query the service using PromQL, often integrating with services like Amazon CloudWatch or external visualization tools. Access and isolation are controlled per workspace using IAM, making it part of the monitoring and operations boundary rather than the core request path for user traffic.

## 🌍 5 Real-World Examples

- A technology company running microservices on Amazon EKS sends Prometheus metrics to Amazon Managed Service for Prometheus to centralize cluster and application monitoring without managing Prometheus infrastructure.
- A telecommunications provider instruments network services on Amazon EC2 with Prometheus exporters and uses Amazon Managed Service for Prometheus as the long-term metrics store for capacity planning.
- A retail platform consolidates metrics from multiple EKS clusters across environments into separate workspaces, enabling operations teams to troubleshoot incidents using consistent PromQL queries.
- A financial services organization migrates off self-hosted Prometheus clusters to Amazon Managed Service for Prometheus to reduce operational overhead while preserving existing SLO and alert definitions.
- A healthcare analytics platform uses Amazon Managed Service for Prometheus to store detailed service metrics from containerized workloads, supporting performance investigations while keeping operations focused on applications rather than monitoring infrastructure.

## 🎓 AWS Exam Clues

- Requirement mentions Prometheus-compatible metrics, PromQL, and reduced management of metric storage, pointing toward Amazon Managed Service for Prometheus instead of raw Amazon EC2 or self-managed Prometheus.
- Scenario describes EKS or container workloads already exposing Prometheus endpoints and needing a managed metrics backend for scale and durability.
- Question highlights separate monitoring workspaces for teams or environments with IAM-based access control for metrics data.
- Workload needs to reuse existing PromQL queries and exporters while avoiding the operational work of running stateful Prometheus with persistent volumes.
- Design asks for an AWS-native observability solution where logs, traces, and Prometheus metrics are handled by different specialized services, with Amazon Managed Service for Prometheus used for metrics.

## 📝 Quick Revision

> Amazon Managed Service for Prometheus is a managed, Prometheus-compatible metrics storage and query service for AWS workloads and other environments. Use it when you need PromQL-based monitoring without operating and scaling Prometheus servers yourself. Consider workspace isolation, metric volume and cardinality, and integration with your logging and alerting stack when choosing it for production.

## 🏷 Keywords

`Prometheus-compatible` • `PromQL` • `Metrics ingestion` • `Time series storage` • `Remote write` • `Workspaces` • `Observability` • `EKS monitoring` • `ECS monitoring` • `Metrics backend` • `IAM access control` • `Regional service`
