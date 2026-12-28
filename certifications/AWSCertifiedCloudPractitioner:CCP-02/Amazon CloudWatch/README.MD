# Amazon CloudWatch

`Amazon CloudWatch is a monitoring and observability service for AWS cloud resources and applications. It collects and tracks metrics, collects and monitors log files, sets alarms, and automatically reacts to changes in the AWS environment. It sits within AWS architectures to provide operational visibility and resource health data.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Monitor AWS resources + metrics and logs + alarms = Amazon CloudWatch"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, maintains, and patches the underlying CloudWatch service platform and storage infrastructure needed for metrics, logs, and alarms. AWS ensures the reliability and scalability of the monitoring data ingestion and processing.

**Customer responsibilities:** The customer configures what metrics and logs to collect, defines alarms and thresholds, secures access using IAM policies, monitors dashboards and alerts, and maintains resource-level configurations. The customer is responsible for managing the custom metrics and data retention settings.

**Patching responsibilities:** AWS patches the physical infrastructure, service software, and managed runtime for CloudWatch itself. Customers do not patch the CloudWatch service but manage patching for their application and operating system if they host software emitting metrics or logs.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Lambda
- Amazon RDS
- AWS CloudTrail
- Amazon EventBridge

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or Application"]
    CW["Amazon CloudWatch"]
    EC2["Amazon EC2 Instances"]
    L["Logs"]
    M["Metrics"]
    A["Alarms"]
    U --> EC2
    EC2 --> L
    EC2 --> M
    L --> CW
    M --> CW
    CW --> A
```

## 💡 Top 5 Features

- Collects operational metrics from AWS resources and custom applications to track performance and health.
- Monitors and stores log data from AWS services, applications, and custom sources.
- Supports alarms that trigger notifications or automated actions based on metric thresholds.
- Provides dashboards for visualizing resource metrics and logs for troubleshooting and analysis.
- Integrates with other AWS services to automate responses and enhance event monitoring.

## ✅ Top 5 Use Cases

- Detecting and alerting on resource utilization spikes or outages in EC2 instances or databases.
- Monitoring Lambda function invocations and errors for serverless applications.
- Collecting and analyzing application logs to diagnose errors or security issues.
- Setting alarms on business metrics like request latency to maintain application performance.
- Triggering automated workflows or remediation when specific thresholds or events occur.

## 🏗 Architecture Placement

Amazon CloudWatch sits as a monitoring layer within an AWS architecture, receiving telemetry data such as metrics and logs from various AWS resources and applications. AWS services like EC2, Lambda, and RDS send monitoring data to CloudWatch, while CloudWatch alarms and dashboards enable users to track system health, diagnose issues, and trigger automated responses. It operates regionally at the account level with integration points across the AWS ecosystem.

## 🌍 5 Real-World Examples

- A healthcare provider uses CloudWatch to monitor patient data processing workloads on EC2 instances to ensure system availability and rapid issue detection.
- A financial services firm sets CloudWatch alarms for RDS database CPU utilization to prevent service disruptions in trading applications.
- An e-commerce company collects application logs via CloudWatch Logs to quickly identify and resolve checkout errors.
- A media streaming platform monitors Lambda execution metrics to optimize resource usage and maintain performance during traffic spikes.
- A government agency tracks CloudTrail logs in CloudWatch to detect suspicious API activities for compliance auditing.

## 🎓 AWS Exam Clues

- Used for monitoring AWS resource metrics and logs to enable operational visibility.
- Supports setting alarms to notify or act upon metric thresholds or state changes.
- Collects data from AWS services but does not replace specialized logging or security services like AWS CloudTrail or AWS Config.
- Pricing is influenced by stored metrics, logs, alarms, and API usage.
- Commonly confused with AWS CloudTrail which tracks API calls and audit events, whereas CloudWatch focuses on performance and operational monitoring.

## 📝 Quick Revision

> Amazon CloudWatch provides monitoring of AWS resources with metrics, logs, and alarms. Use it to gain operational visibility and trigger actions based on resource performance. Access control via IAM and charges based on usage and storage are important fundamentals.

## 🏷 Keywords

`metrics` • `logs` • `alarms` • `dashboards` • `monitoring` • `operational data` • `custom metrics` • `CloudWatch Logs` • `CloudWatch Alarms` • `CloudWatch Events` • `resource monitoring` • `automated actions`
