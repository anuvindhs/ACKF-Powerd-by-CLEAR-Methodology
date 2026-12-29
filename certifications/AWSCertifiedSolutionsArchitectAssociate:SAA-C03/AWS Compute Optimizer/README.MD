# AWS Compute Optimizer

`AWS Compute Optimizer is a recommendation service that analyzes usage metrics from supported AWS resources to suggest optimal configurations. It uses machine learning models and historical utilization data to identify over-provisioned and under-provisioned resources. It is typically used alongside monitoring and cost management tools to improve performance and control costs for compute-related services.`

## 🗂 Resource Category

Management and Governance • Analytics

## 🧠 Exam Memory Hook

> **Think: "Rightsizing + EC2/EBS/Auto Scaling/Lambda recommendations from usage data = AWS Compute Optimizer"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the AWS Compute Optimizer service platform, including the control plane, data processing pipelines, and underlying infrastructure. AWS manages and patches the physical hosts, networking, storage, and any managed runtimes or machine learning models used by the service. AWS is responsible for the secure ingestion and processing of supported metrics data from integrated services and for maintaining the availability and integrity of the recommendation engine.

**Customer responsibilities:** The customer chooses which accounts, organizations, and resource types to analyze, and configures preferences such as enhanced infrastructure metrics where applicable. The customer decides whether and how to apply recommendations to resources like Amazon EC2 instances, Auto Scaling groups, Amazon EBS volumes, and AWS Lambda functions. The customer remains responsible for securing IAM access to AWS Compute Optimizer, monitoring recommendations, validating their impact on workloads, and implementing or automating remediation in other services.

**Patching responsibilities:** AWS patches the physical infrastructure, network devices, storage systems, and service software that run AWS Compute Optimizer. There is no customer-managed operating system or runtime layer inside the managed service to patch. Customers are responsible for patching guest operating systems, runtimes, libraries, and applications on resources such as EC2 instances or containers that may receive recommendations from AWS Compute Optimizer, because the service only analyzes and reports; it does not patch or modify those resources by itself.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Lambda
- Amazon CloudWatch
- AWS Cost Explorer
- AWS Auto Scaling

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Operations engineer"]
    CW["Amazon CloudWatch (metrics)"]
    EC2["Amazon EC2 instances"]
    ASG["AWS Auto Scaling groups"]
    EBS["Amazon EBS volumes"]
    LMB["AWS Lambda functions"]
    CO["AWS Compute Optimizer"]
    CE["AWS Cost Explorer"]
    AUTO["Automation (AWS Lambda / Systems Manager)"]

    EC2 --> CW
    ASG --> CW
    EBS --> CW
    LMB --> CW
    CW --> CO
    U --> CO
    CO --> U
    CO --> CE
    CO --> AUTO

    %% Explanation: resource metrics flow to CloudWatch, which are analyzed by Compute Optimizer; engineers or automation then decide on changes.
```

## 💡 Top 5 Features

- Generates rightsizing recommendations for Amazon EC2 instances based on historical utilization to address over-provisioning and under-provisioning constraints.
- Provides configuration recommendations for AWS Auto Scaling groups to better match capacity with observed demand patterns.
- Analyzes Amazon EBS volume utilization to suggest more appropriate volume types or sizes for performance and cost trade-offs.
- Evaluates AWS Lambda function memory size and concurrency characteristics to recommend settings that balance performance and cost.
- Supports account-level and organizational-level views to aggregate recommendations and prioritize optimization efforts across multiple environments.

## ✅ Top 5 Use Cases

- Optimizing long-running Amazon EC2 workloads that have been manually sized and may be consistently underutilized, in order to reduce compute cost while maintaining performance requirements.
- Reviewing Auto Scaling group recommendations to adjust instance types and scaling configuration for web applications with varying traffic patterns.
- Analyzing Amazon EBS volumes attached to databases or application servers to detect volumes that are significantly over-sized for their workload.
- Using Lambda memory size recommendations when tuning serverless functions that must meet specific latency goals without unnecessary over-allocation of memory.
- Providing central visibility for a cloud operations team to identify top optimization opportunities across multiple accounts managed under AWS Organizations.

## 🏗 Architecture Placement

AWS Compute Optimizer operates at the account or organization level as an analytical service that consumes metrics and configuration data from supported resources. It does not sit in the data path for application traffic; instead, it reads usage information from services such as Amazon EC2, Amazon EBS, AWS Lambda, and related monitoring data. Engineers or automation tools then consume its recommendations and apply configuration changes back to those underlying services. It is typically used alongside monitoring, cost management, and automation services rather than directly within the runtime request flow.

## 🌍 5 Real-World Examples

- A retail company runs hundreds of EC2-based microservices and uses AWS Compute Optimizer reports to systematically downsize underutilized instances while preserving capacity for peak sales periods.
- A financial services organization reviews Auto Scaling group recommendations in AWS Compute Optimizer to adjust instance families and sizes for batch processing clusters that run on a schedule.
- A healthcare provider analyzes EBS volume recommendations to identify volumes that can move to lower-cost performance tiers without impacting clinical application response times.
- A media streaming platform uses Lambda memory recommendations to tune critical transcoding functions so they meet latency targets without excessive memory allocation.
- A public sector IT team uses organization-wide views in AWS Compute Optimizer to prioritize optimization efforts across multiple departments and environments with differing budgets.

## 🎓 AWS Exam Clues

- Scenario mentions rightsizing EC2, Auto Scaling groups, EBS volumes, or Lambda functions using historical usage data rather than real-time scaling reactions.
- Requirement is to receive optimization recommendations while engineers or existing automation remain responsible for actually applying configuration changes.
- Organization-wide cost optimization and prioritization of compute resources is needed across many accounts, pointing to a central recommendation service.
- Question emphasizes that no new data path components should be added and that analysis should rely on existing utilization metrics and configurations.
- Requirement is to complement, not replace, monitoring and billing tools by adding ML-based configuration recommendations for compute-related resources.

## 📝 Quick Revision

> AWS Compute Optimizer analyzes utilization data from supported compute-related resources to suggest more efficient configurations. Use it when you need data-driven rightsizing for EC2, Auto Scaling, EBS, or Lambda without changing your application architecture. Consider which accounts and resources are opted in and remember that recommendations must be evaluated and implemented through separate operational processes or automation.

## 🏷 Keywords

`rightsizing recommendations` • `EC2 utilization analysis` • `Auto Scaling group optimization` • `EBS volume recommendations` • `Lambda memory recommendations` • `historical metrics` • `machine learning based analysis` • `cost optimization focus` • `account-level views` • `organization-level aggregation` • `read-only advisory service` • `integration with monitoring data`
