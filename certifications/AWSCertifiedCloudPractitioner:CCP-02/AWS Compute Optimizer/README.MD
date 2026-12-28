# AWS Compute Optimizer

`AWS Compute Optimizer is a recommendation service that analyzes the configuration and utilization metrics of supported AWS resources and suggests optimized resource options. It uses historical usage data from services such as Amazon CloudWatch to identify over-provisioned or under-provisioned resources. It typically sits alongside your existing workloads to guide right-sizing and optimization decisions, not to run applications directly.`

## 🗂 Resource Category

Management and Governance • Analytics

## 🧠 Exam Memory Hook

> **Think: "Rightsizing recommendations from past usage data = AWS Compute Optimizer"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the AWS Compute Optimizer service, including its control plane, analytics engine, data processing pipelines, and storage used for internal analysis. AWS secures and patches the underlying physical infrastructure, networking, and service software that delivers recommendations. AWS manages integrations between Compute Optimizer and other AWS services at the service level, such as ingesting metrics from Amazon CloudWatch and configuration data from supported services.

**Customer responsibilities:** The customer decides which AWS accounts and resources to opt in to AWS Compute Optimizer, and configures preferences such as enhanced infrastructure metrics where applicable. The customer remains responsible for evaluating recommendations, deciding whether to implement them, testing changes, and making updates to underlying resources such as instance types, auto scaling configurations, or volume sizes. The customer also manages IAM access controls, monitors the impact of optimization changes on performance and cost, and ensures recommendations are aligned with business, compliance, and availability requirements.

**Patching responsibilities:** AWS patches the physical servers, networking, hypervisors, and the managed Compute Optimizer service components that generate recommendations. The customer is responsible for patching guest operating systems, runtimes, libraries, and applications on resources such as Amazon EC2 or Amazon EKS worker nodes, even if these resources are analyzed by Compute Optimizer. For managed services that Compute Optimizer analyzes, such as certain database or container configurations, AWS patches the managed control plane while the customer still manages configuration, schema, and application-level updates; Compute Optimizer itself does not perform any patching of workloads.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Lambda
- Amazon EBS
- Amazon ECS
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Operations team or FinOps analyst"]
    CW["Amazon CloudWatch (metrics)"]
    EC2["Amazon EC2 (workloads)"]
    LAM["AWS Lambda (functions)"]
    EBS["Amazon EBS (volumes)"]
    ECS["Amazon ECS (containers)"]
    CO["AWS Compute Optimizer"]
    MGMT["AWS Management Console / APIs"]

    EC2 --> CW
    LAM --> CW
    ECS --> CW
    EBS --> CW
    CW --> CO
    EC2 --> CO
    LAM --> CO
    ECS --> CO
    EBS --> CO
    U --> MGMT
    MGMT --> CO
    CO --> MGMT

    note right of CO["Compute Optimizer analyzes historical utilization and configuration of resources and surfaces rightsizing recommendations to users via the console and APIs."]
```

## 💡 Top 5 Features

- Provides rightsizing recommendations for supported resources such as selected Amazon EC2 instance types, Auto Scaling groups, Amazon EBS volumes, AWS Lambda functions, and some container resources.
- Uses historical resource utilization metrics, including CPU, memory, and other usage patterns where available, to identify over-provisioned and under-provisioned resources.
- Supports recommendations that can help reduce over-allocation while considering performance needs, such as suggesting smaller or more suitable instance types or volume configurations.
- Integrates with AWS Identity and Access Management so you can control who can view and manage optimization recommendations across your accounts.
- Offers dashboards and recommendation views in the AWS Management Console and APIs so teams can review, filter, and export optimization insights for further analysis.

## ✅ Top 5 Use Cases

- Identifying over-provisioned Amazon EC2 instances so infrastructure teams can reduce instance sizes or change instance families based on actual usage.
- Reviewing AWS Lambda function recommendations to adjust memory configurations for better performance-to-cost balance.
- Analyzing Amazon EBS volume utilization to find volumes that could be downsized or reconfigured, helping reduce unnecessary storage costs while maintaining performance needs.
- Supporting FinOps or cost optimization reviews by providing data-driven recommendations across multiple accounts or workloads.
- Helping application and operations teams right-size container-related compute where supported, so clusters use instance types that align with observed workload patterns.

## 🏗 Architecture Placement

AWS Compute Optimizer operates at the account and resource level as an advisory analytics service that consumes configuration and utilization data from supported services and Amazon CloudWatch. It does not sit in the data path for applications; instead, it runs alongside production workloads and surfaces recommendations through the console and APIs. Operations, finance, and engineering teams typically access it via the AWS Management Console or programmatically and then apply changes to services such as Amazon EC2, Auto Scaling groups, Amazon EBS, or AWS Lambda. It can be used across multiple regions depending on which resources are opted in for analysis.

## 🌍 5 Real-World Examples

- A retail company reviews AWS Compute Optimizer recommendations for its Amazon EC2 fleet after a seasonal sale to reduce instance sizes that are now underutilized, lowering ongoing compute spend.
- A financial services organization uses Compute Optimizer to identify Lambda functions with excessive memory allocation, then tunes configurations to better match actual execution needs.
- A healthcare analytics team uses Compute Optimizer to analyze EBS volume utilization and migrates underused high-performance volumes to smaller or more appropriate configurations.
- A media streaming provider reviews container-related compute recommendations where supported to adjust cluster instance types to match observed CPU and memory usage patterns.
- A public sector IT department leverages Compute Optimizer insights during a cloud cost review, prioritizing which workloads to right-size before renewing internal budget cycles.

## 🎓 AWS Exam Clues

- Scenario asks for automated rightsizing recommendations for EC2 instances, Auto Scaling groups, EBS volumes, or Lambda functions based on historical utilization.
- Question mentions analyzing CloudWatch utilization metrics to suggest more appropriate resource sizes rather than just reporting current usage.
- Requirement focuses on optimization guidance and recommendations, not on directly modifying or starting or stopping instances and resources.
- Prompt describes a central place for reviewing optimization insights across multiple accounts or workloads to support cost and performance decisions.
- Comparison scenario contrasts simple cost reporting tools like AWS Cost Explorer with a service that suggests specific new instance or function configurations based on usage patterns.

## 📝 Quick Revision

> AWS Compute Optimizer is an analytics-based recommendation service that suggests optimized configurations for supported AWS resources using historical utilization data. Use it when you need rightsizing guidance for compute and storage resources rather than just usage reports. Access is controlled with IAM, and costs are influenced by which resources and optional metric enhancements you enable for analysis.

## 🏷 Keywords

`rightsizing recommendations` • `historical utilization` • `EC2 optimization` • `Auto Scaling group analysis` • `EBS volume analysis` • `Lambda memory recommendation` • `CloudWatch metrics ingestion` • `cost optimization guidance` • `performance-based sizing` • `FinOps support` • `multi-account analysis` • `console recommendations`
