# Amazon CloudWatch

`Amazon CloudWatch is a monitoring and observability service for AWS resources, applications, and on-premises systems. It collects metrics, logs, and events and provides dashboards, alarms, and analytics. It typically sits across your AWS accounts and Regions to provide operational visibility and alerting for workloads running on services such as Amazon EC2, AWS Lambda, and Amazon RDS.`

## 🗂 Resource Category

Management and Governance • Developer Tools

## 🧠 Exam Memory Hook

> **Think: "Metrics, logs, alarms, and dashboards for AWS workloads = Amazon CloudWatch"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the CloudWatch service infrastructure, control plane, and storage systems that hold metrics, logs, and alarms. AWS manages the availability, durability, and scaling of the CloudWatch data plane, including metric ingestion, log ingestion, and alarm evaluation logic. AWS patches and maintains the underlying hardware, operating systems, and service software that provide CloudWatch functionality.

**Customer responsibilities:** The customer chooses which metrics and logs to send to CloudWatch, configures log groups, metric filters, alarms, dashboards, and retention settings, and manages IAM permissions for access. The customer is responsible for instrumenting applications, agents, and services to emit custom metrics and application logs, and for interpreting CloudWatch data to operate and troubleshoot workloads. The customer must secure sensitive log data through access control, encryption configuration where applicable, and data lifecycle settings, and integrate CloudWatch with incident response processes and automation.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisors, and managed service software underlying CloudWatch, including the systems that store and process metrics and logs. There is no customer-managed guest operating system within CloudWatch itself, but the customer patches operating systems, agents, and application code on resources that send data to CloudWatch, such as Amazon EC2 instances or on-premises servers. The customer is also responsible for patching any libraries, dependencies, and applications that generate logs and metrics, and for updating client-side integrations or SDKs used to publish data to CloudWatch APIs.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Lambda
- Amazon RDS
- Amazon API Gateway
- AWS CloudTrail

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Operator / Engineer"]
    APPS["Applications and AWS services"]
    EC2["Amazon EC2 instances"]
    LMB["AWS Lambda functions"]
    RDS["Amazon RDS databases"]
    CW["Amazon CloudWatch"]
    LG["CloudWatch Logs groups"]
    MT["CloudWatch Metrics"]
    AL["CloudWatch Alarms"]
    EB["Amazon EventBridge / SNS / Lambda targets"]
    DB["CloudWatch Dashboards"]

    U --> DB
    APPS --> MT
    APPS --> LG
    EC2 --> LG
    EC2 --> MT
    LMB --> MT
    LMB --> LG
    RDS --> MT

    MT --> CW
    LG --> CW

    CW --> AL
    AL --> EB
    CW --> DB
```

## 💡 Top 5 Features

- Native integration with many AWS services to publish metrics and logs without custom instrumentation, helping monitor infrastructure and managed services quickly.
- Custom metrics support so applications can publish business or performance indicators and be alarmed on workload-specific thresholds.
- CloudWatch Logs for centralized collection, storage, and basic analysis of log streams from AWS services, instances, containers, and on-premises systems.
- Alarm evaluation on metrics that can trigger notifications or automation through services such as Amazon SNS, Amazon EventBridge, or AWS Lambda when thresholds or anomalies are detected.
- Dashboards that visualize metrics and alarms across Regions and services to give operations teams a consolidated operational view.

## ✅ Top 5 Use Cases

- Monitoring EC2, containers, serverless functions, and databases so operators can detect resource saturation and adjust capacity or configuration.
- Centralizing application and infrastructure logs from multiple accounts and Regions into CloudWatch Logs to simplify troubleshooting and incident investigations.
- Creating alarms on error rates, latency, or resource utilization to notify operations teams and trigger automated remediation workflows.
- Building operational dashboards for product and platform teams to track key health metrics and quickly spot regressions after deployments.
- Tracking custom business metrics such as orders processed or messages handled to connect technical behavior with business impact and alert on anomalies.

## 🏗 Architecture Placement

Amazon CloudWatch operates at the AWS account and Regional level, aggregating metrics, logs, and events from many services and resources. Workloads such as EC2 instances, Lambda functions, containers, and managed databases publish telemetry data to CloudWatch, either natively or via agents and APIs. CloudWatch then feeds alarms, dashboards, and event streams that can drive notifications or automation through services like Amazon SNS, Amazon EventBridge, or AWS Lambda. It typically sits alongside your workloads rather than in the data path, observing behavior rather than serving user traffic.

## 🌍 5 Real-World Examples

- A fintech platform streams EC2 and database metrics into CloudWatch and uses alarms to detect increased latency, enabling operations teams to react before customers are affected.
- A healthcare application sends audit and access logs from multiple VPCs into CloudWatch Logs, giving compliance teams a central place to review activity.
- A retail ecommerce site monitors checkout error rates and payment gateway timeouts as custom CloudWatch metrics and triggers alerts when thresholds are exceeded.
- A media streaming service aggregates container logs in CloudWatch Logs and uses metric filters to surface error patterns for on-call engineers.
- A public sector agency tracks Lambda invocation errors and throttles in CloudWatch and integrates alarms with an incident management system for rapid response.

## 🎓 AWS Exam Clues

- Requirement mentions AWS-native metrics, logs, alarms, and dashboards across many services within an account or Region, suggesting Amazon CloudWatch for monitoring and observability.
- Scenarios that need alarms to trigger automation via SNS, EventBridge, or Lambda based on metric thresholds or anomalies often point to CloudWatch alarms.
- Centralized log collection from EC2, containers, and some AWS services with the ability to search and retain logs commonly indicates CloudWatch Logs rather than external tools.
- If the question emphasizes monitoring AWS resource utilization (CPU, network, disk, Lambda errors) without managing monitoring infrastructure, CloudWatch is a strong candidate.
- When you see a design needing operational dashboards built from AWS metrics with minimal setup, CloudWatch Dashboards is typically the relevant feature.

## 📝 Quick Revision

> Amazon CloudWatch provides metrics, logs, alarms, and dashboards for AWS resources, applications, and some on-premises systems. Use it when you need AWS-native observability and alarm-driven automation without building your own monitoring stack. Consider log volume and metric ingestion as key cost drivers, and design alarms and retention policies carefully to balance visibility and spend.

## 🏷 Keywords

`metrics` • `CloudWatch Logs` • `CloudWatch Alarms` • `dashboards` • `custom metrics` • `log groups` • `metric filters` • `observability` • `monitoring` • `event-driven alerting` • `integration with SNS` • `integration with EventBridge`
