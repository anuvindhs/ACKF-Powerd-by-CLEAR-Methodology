# Amazon Detective

`Amazon Detective is a security service that helps analyze and investigate potential security issues and suspicious activities in an AWS environment. It collects and processes data from AWS resources and connected accounts to create a visual and interactive security investigation experience. Amazon Detective fits into AWS security architectures as a tool for threat analysis and simplifying security incident investigations.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Security investigation + visual analysis of suspicious activity = Amazon Detective"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates the infrastructure and service platform that collects, processes, and stores security-related data from connected AWS accounts and resources. It secures the service platform and the data it processes, maintains the underlying algorithms and data ingestion mechanisms, and ensures availability and security of the managed service.

**Customer responsibilities:** Customers configure which AWS accounts and resources are monitored, set up permissions, analyze findings, respond to incidents, and integrate Amazon Detective with other security and monitoring tools as needed. Customers secure their own AWS resources and data sources, monitor service outputs, and maintain policies and operational security practices.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, service platform, and managed runtime of Amazon Detective. Customers do not patch Amazon Detective itself but are responsible for patching and maintaining their own AWS resources, applications, and operating systems that generate the data analyzed by Detective.

## 🎯 Commonly Used With

- AWS CloudTrail
- Amazon GuardDuty
- AWS Security Hub
- AWS Identity and Access Management
- Amazon VPC

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Security Analyst"]
    D["AWS CloudTrail"]
    G["Amazon GuardDuty"]
    AD["Amazon Detective"]
    SH["AWS Security Hub"]
    IAM["AWS Identity and Access Management"]
    VPC["Amazon VPC"]
    U --> AD
    D --> AD
    G --> AD
    SH --> AD
    IAM --> AD
    VPC --> AD
```

## 💡 Top 5 Features

- Automated data aggregation from multiple AWS sources to build a security investigation graph.
- Graph visualization of relationships between resources, users, and activities for easier threat analysis.
- Integration with Amazon GuardDuty findings to enhance security insight and troubleshooting.
- Detection and analysis focus without directly remediating or blocking threats.
- Support for multi-account investigation within an AWS Organization configuration.

## ✅ Top 5 Use Cases

- Investigate security findings from Amazon GuardDuty to understand root causes and impacted resources.
- Analyze unusual activity in AWS CloudTrail logs using graphical visualizations to detect potential threats.
- Support security audit activities by providing detailed relationship mapping of resource and user activities.
- Perform multi-account security investigations across AWS Organizations to streamline incident response.
- Correlate network and user activity data to identify and confirm suspicious behaviors in an AWS environment.

## 🏗 Architecture Placement

Amazon Detective is typically used by security analysts who receive security findings from services like Amazon GuardDuty and AWS Security Hub. It aggregates and analyzes data from AWS CloudTrail, Amazon VPC flow logs, and other AWS resources to create investigation graphs. The service is a regional, account-level tool designed to help visualize security-related data and simplify investigation workflows. It connects with identity management and monitoring services but does not interact with application traffic directly.

## 🌍 5 Real-World Examples

- A financial services firm uses Amazon Detective to investigate unauthorized access alerts from GuardDuty to determine the scope and impact of the incident.
- An e-commerce company analyzes AWS CloudTrail records with Detective to uncover abnormal user behavior related to credential compromise.
- A healthcare provider employs Amazon Detective to support compliance audits by visualizing resource access patterns.
- A telecommunications company uses Detective to correlate network flow logs with user activity, improving threat hunting capability.
- A government agency relies on Amazon Detective to investigate security events across multiple AWS accounts within its organization for improved situational awareness.

## 🎓 AWS Exam Clues

- Focuses on security investigation and analysis, not on real-time threat detection or prevention.
- Works by building investigation graphs from AWS resource and user activity data.
- Commonly used alongside GuardDuty for threat detection and Detective for investigation.
- Does not automatically remediate security threats; requires manual or separate automation.
- Supports multi-account investigations within AWS Organizations for broader security management.

## 📝 Quick Revision

> Amazon Detective provides interactive visual analysis of security data to help investigate suspicious activities in AWS. It is best used when security analysts need to understand the context and relationships behind alerts. Access control and data integration with GuardDuty and CloudTrail are key fundamentals, with costs based on data volume and usage patterns.

## 🏷 Keywords

`Security investigation` • `Threat analysis` • `Investigation graphs` • `AWS CloudTrail integration` • `Amazon GuardDuty integration` • `AWS Security Hub compatibility` • `Multi-account support` • `Security visualization` • `AWS Organizations` • `Activity correlation` • `User behavior analysis` • `Incident response`
