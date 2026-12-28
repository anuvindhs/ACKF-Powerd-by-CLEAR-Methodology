# Amazon GuardDuty

`Amazon GuardDuty is a managed threat detection service that continuously analyzes AWS data sources for malicious or unauthorized activity. It uses rule-based and machine-learning detections over logs and events from supported services. It is typically used as an account-level security analytics layer feeding alerts into security operations and automation.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Continuous AWS threat detection from logs and events = Amazon GuardDuty"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, scales, and patches the GuardDuty service infrastructure, including the analysis platform, managed detection logic, and integrations with supported AWS data sources. AWS secures the GuardDuty control plane, stores and processes findings within the service, and manages the availability and durability of the service internals. AWS is responsible for patching the physical infrastructure, virtualization layers where applicable, and the GuardDuty service software itself.

**Customer responsibilities:** The customer enables GuardDuty per account and Region, configures features such as EKS audit log and RDS login activity monitoring where applicable, and manages which data sources are used. The customer integrates findings with services like AWS Security Hub, Amazon CloudWatch, and AWS Lambda for alerting and remediation, and tunes responses using suppression rules and tagging. The customer is responsible for securing and patching their AWS resources (such as EC2 instances, containers, databases, and IAM configurations), and for acting on detected threats and misconfigurations.

**Patching responsibilities:** AWS patches the GuardDuty service platform, including its internal analysis engines, data processing components, and storage layers. GuardDuty does not run customer-managed operating systems or application runtimes, so there is no guest OS patching within GuardDuty itself. The customer patches all operating systems, runtimes, libraries, and applications on their own resources (such as EC2, containers, databases, and on-premises systems) that GuardDuty monitors indirectly via analyzed data sources, and implements any configuration or code changes required to remediate findings.

## 🎯 Commonly Used With

- AWS Security Hub
- Amazon CloudWatch
- AWS Lambda
- AWS Identity and Access Management
- AWS Organizations

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS Account (logs and activity)"]
    C1["Amazon VPC Flow Logs"]
    C2["AWS CloudTrail management events"]
    C3["VPC DNS query logs (Route 53 Resolver query logs)"]
    C4["Amazon EKS audit logs (when configured)"]
    C5["Amazon RDS login activity (when configured)"]
    G["Amazon GuardDuty (threat detection)"]
    SH["AWS Security Hub (optional aggregation)"]
    CW["Amazon CloudWatch Events / Amazon EventBridge"]
    L["AWS Lambda (remediation function)"]
    S["Security operations team"]

    A --> C1
    A --> C2
    A --> C3
    A --> C4
    A --> C5

    C1 --> G
    C2 --> G
    C3 --> G
    C4 --> G
    C5 --> G

    G --> SH
    G --> CW

    CW --> L
    L --> S
    SH --> S
```

## 💡 Top 5 Features

- Managed threat detection using analytics and machine learning over supported AWS data sources to identify suspicious or malicious activity without deploying sensors on each resource.
- Integration with AWS data sources such as VPC Flow Logs, AWS CloudTrail management events, and DNS query logs to provide broad visibility into account and network behavior.
- Findings with standardized severity and type classifications that can be consumed by security operations tools and automation workflows.
- Support for multi-account and multi-Region configuration, including integration with AWS Organizations, to centrally manage detection across an environment.
- Support for automated response by publishing findings to Amazon CloudWatch Events or Amazon EventBridge, enabling workflows such as isolation or notification through other AWS services.

## ✅ Top 5 Use Cases

- Detecting anomalous API activity in an AWS account, such as suspicious access keys or unexpected regions, when the constraint is limited human capacity for log review.
- Identifying potentially compromised EC2 instances based on unusual network behavior, where the constraint is the need for continuous monitoring without agents on every instance.
- Monitoring DNS query patterns to detect communication with known malicious domains, addressing the constraint of hidden command-and-control traffic.
- Centralizing threat detection across many AWS accounts through AWS Organizations, where the constraint is distributed ownership and the need for a single security view.
- Feeding standardized security findings into an automated incident response pipeline, where the constraint is the need to reduce manual triage time for frequent security events.

## 🏗 Architecture Placement

Amazon GuardDuty operates at the account and Region level as a managed analytics layer that consumes supported logs and events rather than sitting directly in the traffic path. It receives data from services such as Amazon VPC Flow Logs, AWS CloudTrail, and DNS query logging, and then produces findings that are sent to consumers like Amazon CloudWatch Events, AWS Security Hub, and custom automation. It typically integrates into a broader security operations architecture that may include SIEM tools, ticketing systems, and response playbooks. It does not replace network firewalls, identity policies, or endpoint protection but complements them by analyzing behavior and configuration signals.

## 🌍 5 Real-World Examples

- A retail platform enables GuardDuty across production accounts so its security team can quickly see high-severity findings when access keys are used from unexpected locations and respond using established incident playbooks.
- A financial services organization uses GuardDuty findings about anomalous database login patterns to trigger deeper investigations, helping prioritize which database activities require immediate review.
- A healthcare provider integrates GuardDuty with AWS Security Hub and a ticketing system so that suspicious instance behavior automatically generates incidents for its security operations center.
- A media streaming platform configures automation that uses GuardDuty findings to invoke AWS Lambda functions which adjust security group rules to isolate EC2 instances showing signs of compromise, subject to review.
- A government agency uses GuardDuty organization-wide to monitor multiple AWS accounts and surfaces aggregated findings into a central security dashboard, improving visibility into cross-account threats.

## 🎓 AWS Exam Clues

- Requirement mentions continuous, managed threat detection over AWS accounts using VPC Flow Logs, CloudTrail, or DNS logs, pointing to Amazon GuardDuty rather than manual log analysis.
- Scenario describes detecting potentially compromised IAM credentials or unusual API calls without deploying agents on instances, which aligns with Amazon GuardDuty capabilities.
- Question mentions integrating findings with AWS Security Hub or triggering automated remediation through EventBridge and Lambda, which commonly uses Amazon GuardDuty as the detection source.
- Design requirement calls for organization-wide centralized security findings across multiple AWS accounts managed with AWS Organizations, which GuardDuty supports through multi-account configuration.
- Scenario distinguishes between detecting threats (GuardDuty) and enforcing network controls (such as AWS WAF or security groups), highlighting that GuardDuty does not block traffic by itself.

## 📝 Quick Revision

> Amazon GuardDuty is a managed threat detection service that analyzes AWS data sources for suspicious activity and produces standardized security findings. Use it when you need continuous, account-level monitoring without deploying and maintaining your own analytics platform. Design considerations include ensuring relevant log sources are enabled and integrating findings with automation or security operations workflows for timely response.

## 🏷 Keywords

`threat detection` • `VPC Flow Logs analysis` • `CloudTrail monitoring` • `DNS query analysis` • `security findings` • `malicious activity` • `compromised credentials` • `anomaly detection` • `multi-account monitoring` • `EventBridge integration` • `Security Hub integration` • `managed security analytics`
