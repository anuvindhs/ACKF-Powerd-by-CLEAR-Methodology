# Amazon Managed Grafana

`Amazon Managed Grafana is a fully managed, scalable Grafana service for visualising metrics, logs, and traces from multiple data sources. It removes the need to install, operate, and upgrade self-hosted Grafana. It typically sits in an observability stack alongside monitoring, logging, and tracing services to provide dashboards and alerting.`

## 🗂 Resource Category

Analytics • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Managed Grafana dashboards for AWS and other data sources = Amazon Managed Grafana"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates the Amazon Managed Grafana control plane, including the managed Grafana servers, underlying compute, storage, and networking infrastructure. AWS manages service availability, service scaling mechanisms, and applies security patches and upgrades to the managed Grafana platform itself. AWS also maintains integrations with supported AWS data sources at the service level and secures the underlying AWS infrastructure and hypervisors.

**Customer responsibilities:** The customer designs and maintains Grafana workspaces, users and group access, and permissions using IAM and supported identity providers. The customer configures data sources (such as CloudWatch, Amazon OpenSearch Service, and external observability systems), creates dashboards, panels, folders, and alerting rules, and manages how production data is displayed and consumed. The customer is responsible for securing and monitoring their observability data, controlling access to workspaces and dashboards, and integrating alerts with downstream incident management and notification tools.

**Patching responsibilities:** AWS patches and maintains the physical hosts, networking, storage, and hypervisors that run Amazon Managed Grafana, as well as the managed Grafana application binaries and runtime. There is no customer-accessible guest operating system to patch within the service. The customer remains responsible for patching any client systems that send data to the configured data sources and for patching and maintaining any external observability platforms, agents, or exporters that provide data consumed by Amazon Managed Grafana. The customer also maintains any custom plugins they are allowed to deploy to the service, including updating and validating those against Grafana versions supported by the service.

## 🎯 Commonly Used With

- Amazon CloudWatch
- AWS X-Ray
- Amazon OpenSearch Service
- AWS Identity and Access Management
- Amazon Managed Service for Prometheus

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Engineers / SREs"]
    IDP["Identity provider (IAM Identity Center / SAML)"]
    AMG["Amazon Managed Grafana workspace"]
    CW["Amazon CloudWatch (metrics/logs)"]
    AMP["Amazon Managed Service for Prometheus (metrics)"]
    AOS["Amazon OpenSearch Service (logs)"]
    XR["AWS X-Ray (traces)"]
    ALARM["Alert destinations (email/chat/ops tools)"]

    U --> IDP
    IDP --> AMG
    AMG --> CW
    AMG --> AMP
    AMG --> AOS
    AMG --> XR
    AMG --> ALARM
```

## 💡 Top 5 Features

- Fully managed Grafana workspaces remove the need to install, upgrade, and operate Grafana servers, reducing operational overhead for observability dashboards.
- Native integrations with services such as Amazon CloudWatch, Amazon Managed Service for Prometheus, Amazon OpenSearch Service, and AWS X-Ray simplify connecting AWS telemetry data as data sources.
- Support for single sign-on with identity providers such as IAM Identity Center and SAML enables centralized access control and role-based dashboard permissions.
- Workspace-level configuration and separation allow teams or environments to isolate dashboards, data sources, and permissions according to organizational boundaries.
- Built-in support for Grafana alerting lets customers define alert rules on dashboards and send notifications to integrated channels when observability thresholds are breached.

## ✅ Top 5 Use Cases

- Centralizing dashboards for metrics, logs, and traces across multiple AWS accounts and regions to give operations teams a unified view of system health.
- Providing development and DevOps teams with self-service observability dashboards without requiring them to manage Grafana infrastructure.
- Creating environment- or team-specific workspaces where access to production data is tightly controlled via identity provider groups and permissions.
- Visualising application performance metrics from Amazon Managed Service for Prometheus together with logs from Amazon OpenSearch Service for faster incident investigation.
- Building business and technical dashboards that combine CloudWatch metrics with external data sources to monitor application reliability and user-facing SLIs within one tool.

## 🏗 Architecture Placement

Amazon Managed Grafana typically sits in the observability and operations layer of an architecture, consuming telemetry data from metrics, logs, and tracing services. Engineers and operators access it through a browser via an identity provider, and it connects out to AWS and external data sources using configured integrations and permissions. It does not store primary application data itself and instead queries underlying observability backends at dashboard render time. Alerting from Amazon Managed Grafana can send notifications to external channels, ticketing systems, or incident management tools depending on configuration.

## 🌍 5 Real-World Examples

- A financial services team uses Amazon Managed Grafana to visualize CloudWatch metrics and Prometheus metrics from Kubernetes clusters, improving visibility into latency and error rates during trading hours.
- A healthcare provider uses Amazon Managed Grafana with Amazon OpenSearch Service logs to monitor API failures, allowing on-call staff to quickly correlate spikes with specific backend services.
- A retail company builds business and infrastructure dashboards in Amazon Managed Grafana using CloudWatch metrics and external data sources to track checkout reliability during seasonal peaks.
- A telecommunications provider uses Amazon Managed Grafana and Amazon Managed Service for Prometheus to monitor network components and alert engineers when key performance indicators breach thresholds.
- A technology startup connects AWS X-Ray and CloudWatch to Amazon Managed Grafana to provide developers with end-to-end tracing views that speed up debugging of distributed microservices.

## 🎓 AWS Exam Clues

- Requirement to visualize metrics, logs, and traces from multiple AWS observability services in Grafana without managing servers points to Amazon Managed Grafana.
- Scenario mentioning Grafana, single sign-on with IAM Identity Center or SAML, and multiple AWS accounts usually indicates using Amazon Managed Grafana workspaces.
- If the requirement is to store metrics or logs, another service is needed; when the requirement is only visualization and dashboards, Amazon Managed Grafana is a strong fit.
- Need to provide teams with isolated observability workspaces and fine-grained access control to dashboards and data sources suggests Amazon Managed Grafana.
- Mention of managed Grafana combined with CloudWatch, Amazon Managed Service for Prometheus, and Amazon OpenSearch Service as data sources is a key indicator for Amazon Managed Grafana.

## 📝 Quick Revision

> Amazon Managed Grafana is a fully managed Grafana service for building dashboards and alerts over metrics, logs, and traces from AWS and external sources. Use it when you want Grafana visualization and alerting without running Grafana servers or managing upgrades. Consider data source permissions, identity integration, and that observability data continues to reside in underlying services that must be sized, secured, and made resilient separately.

## 🏷 Keywords

`Managed Grafana` • `Observability dashboards` • `Grafana workspace` • `CloudWatch data source` • `Prometheus data source` • `OpenSearch logs` • `AWS X-Ray traces` • `Single sign-on` • `Workspace isolation` • `Grafana alerting` • `Cross-account metrics` • `Visualization only`
