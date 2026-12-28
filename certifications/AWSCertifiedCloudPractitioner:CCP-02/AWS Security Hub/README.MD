# AWS Security Hub

`AWS Security Hub is a security posture management service that aggregates and prioritises security findings from multiple AWS security tools and supported partners. It provides a central view of security alerts and configuration checks across AWS accounts and Regions. It helps teams assess compliance against security standards by running checks based on AWS best practices and industry frameworks.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: Central dashboard for AWS security findings and standards checks = AWS Security Hub**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying infrastructure, control plane, and managed components that power AWS Security Hub. AWS maintains and patches the service platform that ingests, normalises, stores, and displays findings, including the APIs, consoles, and managed back-end systems. AWS manages the availability, scaling, and basic protection of the service endpoints and integrates native AWS security services into the Security Hub framework.

**Customer responsibilities:** The customer enables AWS Security Hub, selects which security standards to use, and configures which accounts and Regions are in scope. The customer controls IAM permissions, findings access, integrations with other AWS services and partner products, and any automation or remediation that responds to findings. The customer remains responsible for securing and configuring their AWS resources so that Security Hub can evaluate them, reviewing findings, deciding which actions to take, and monitoring ongoing security posture.

**Patching responsibilities:** AWS patches the physical infrastructure, network, and service platform that run AWS Security Hub, including the underlying operating systems and runtimes used by the managed service. The customer does not patch Security Hub itself but must patch their own EC2 instances, containers, operating systems, applications, and other resources identified in findings. The customer is also responsible for updating any custom automation, Lambda functions, or external systems that consume Security Hub findings or perform remediation.

## 🎯 Commonly Used With

- AWS Config
- Amazon GuardDuty
- AWS IAM Identity Center
- AWS Organizations
- AWS CloudTrail

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    ACC["AWS Accounts"]
    GD["Amazon GuardDuty"]
    CFG["AWS Config"]
    INS["Amazon Inspector"]
    CT["AWS CloudTrail (logs/events)"]
    HUB["AWS Security Hub"]
    EB["Amazon EventBridge"]
    LMB["AWS Lambda (remediation)"]
    SOC["Security team dashboard"]

    ACC --> GD
    ACC --> CFG
    ACC --> INS
    ACC --> CT
    GD --> HUB
    CFG --> HUB
    INS --> HUB
    CT --> HUB
    HUB --> EB
    EB --> LMB
    HUB --> SOC
```

## 💡 Top 5 Features

- Aggregates security findings from multiple AWS security services and supported third-party tools into a single, normalised view.
- Provides built-in security standards and best-practice checks so you can evaluate your AWS environment against common security baselines.
- Supports multi-account and multi-Region visibility, allowing centralised security posture monitoring across an AWS Organizations environment when configured.
- Prioritises findings with severity levels and allows filtering, grouping, and custom insights to help focus on the most important issues.
- Integrates with event and automation services so findings can trigger workflows, notifications, or remediation actions using other AWS services.

## ✅ Top 5 Use Cases

- Centralising security findings from GuardDuty, Inspector, Config, and other tools so security teams have one place to review and triage issues.
- Assessing AWS accounts against security best practices and standards to identify misconfigurations and gaps in security posture.
- Providing a consolidated security dashboard for a security operations center to monitor multiple AWS accounts and Regions.
- Feeding prioritised security findings into ticketing, incident management, or workflow systems through integrations for follow-up and remediation.
- Using findings as triggers for automated remediation playbooks via services such as Amazon EventBridge and AWS Lambda managed outside Security Hub.

## 🏗 Architecture Placement

AWS Security Hub typically sits at the account or organization level as a central aggregation and analysis layer for security findings from other AWS services and partners. Security detection and configuration tools such as GuardDuty, Inspector, and AWS Config send their findings into Security Hub. Security teams, dashboards, and automation tools then consume these findings through the console, APIs, or event integrations. It operates as a regional service but can be configured for cross-account and multi-Region aggregation using designated administrator accounts.

## 🌍 5 Real-World Examples

- A financial services organisation aggregates GuardDuty, Inspector, and Config findings in AWS Security Hub to give its security operations center a single dashboard for AWS risks.
- A healthcare provider uses AWS Security Hub security standards checks to identify misconfigured storage and access policies that could expose sensitive patient data.
- A retail company connects AWS Security Hub to a ticketing system so high-severity findings automatically create incident tickets for investigation.
- A telecommunications provider configures EventBridge rules from AWS Security Hub findings to trigger Lambda functions that quarantine suspicious resources through separate security controls.
- An education institution uses AWS Security Hub to centrally view security posture across multiple AWS accounts managed through AWS Organizations and respond to findings consistently.

## 🎓 AWS Exam Clues

- The scenario mentions a need for a central view or single dashboard of security findings from multiple AWS security services.
- The question describes evaluating AWS resources against security best practices or standards and listing non-compliant configurations.
- The requirement is to aggregate findings across multiple AWS accounts and Regions into a central security account using AWS Organizations.
- There is a need to integrate security alerts with workflows, notifications, or remediation through services like Amazon EventBridge without building a custom aggregation engine.
- The question differentiates between a service that detects specific threats (for example, GuardDuty) and one that consolidates and organises findings from several services for analysis.

## 📝 Quick Revision

> AWS Security Hub is a managed security posture management service that aggregates security findings and standards-based checks across AWS accounts and Regions. Use it when you need a central place to view, prioritise, and manage security alerts and configuration issues from multiple AWS and partner tools. Key considerations include configuring IAM access, enabling relevant standards, integrating with other security services, and understanding that charges are driven by enabled security checks and ingested findings where applicable.

## 🏷 Keywords

`security posture management` • `findings aggregation` • `security standards` • `best practices checks` • `multi-account security` • `security dashboard` • `findings severity` • `centralised view` • `integration with GuardDuty` • `integration with Inspector` • `integration with AWS Config` • `EventBridge automation`
