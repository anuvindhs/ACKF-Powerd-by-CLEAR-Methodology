# Amazon Inspector

`Amazon Inspector is a vulnerability and configuration assessment service for Amazon EC2 instances, container images in Amazon ECR, and Lambda function code. It automatically scans supported resources for software vulnerabilities and unintended network exposure using managed rules. Findings are sent to security teams or other tools so they can prioritise and remediate issues.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Automated vulnerability scans for EC2, ECR, and Lambda = Amazon Inspector"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the Amazon Inspector service infrastructure, including the control plane, scanning engines, and managed rule packages. AWS maintains and patches the platforms that perform the assessments and keeps the built-in vulnerability data sources and detection logic up to date. AWS also manages the scalability, availability architecture, and basic service monitoring of Amazon Inspector.

**Customer responsibilities:** The customer chooses which AWS accounts, Regions, and resource types to include in Amazon Inspector scans and enables the service. The customer configures permissions, integrates Inspector with other services such as AWS Security Hub or ticketing systems, and decides how to respond to findings. The customer remains responsible for patching vulnerable operating systems, application code, container images, and Lambda functions identified by Inspector, and for enforcing access control with IAM.

**Patching responsibilities:** AWS patches the underlying physical infrastructure, networking, storage, and the managed Inspector service components, including its rule engines and vulnerability knowledge base. The customer is responsible for patching guest operating systems on EC2 instances, application runtimes, libraries, and code within EC2, container images stored in Amazon ECR, and Lambda function code and bundled dependencies. Amazon Inspector does not patch resources; it only detects issues so customers or their automation tools can perform remediation.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon ECR
- AWS Lambda
- AWS Security Hub
- AWS Systems Manager

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    ACC["AWS Account"]
    EC2["Amazon EC2 instances"]
    ECR["Amazon ECR (container images)"]
    LAMBDA["AWS Lambda functions"]
    INSP["Amazon Inspector"]
    HUB["AWS Security Hub (optional)"]
    SSM["AWS Systems Manager (remediation)"]
    SEC["Security team / SOC"]

    ACC --> EC2
    ACC --> ECR
    ACC --> LAMBDA
    EC2 --> INSP
    ECR --> INSP
    LAMBDA --> INSP
    INSP --> HUB
    INSP --> SSM
    INSP --> SEC

    SEC --> SSM
```

## 💡 Top 5 Features

- Automated vulnerability scanning of EC2 instances, Amazon ECR container images, and supported Lambda function code based on managed rules and known vulnerabilities.
- Continuous assessment that regularly rescans supported resources to detect newly discovered vulnerabilities or configuration issues over time.
- Integration with AWS Security Hub to centralise Amazon Inspector findings alongside other security alerts for easier triage.
- Risk-based findings that include severity levels and contextual details, helping teams prioritise which vulnerabilities to address first.
- Tight integration with AWS resource inventory so newly created supported resources can be automatically included in assessments when configured.

## ✅ Top 5 Use Cases

- Regularly scanning EC2 instances for known software vulnerabilities to support internal security policies and audit requirements.
- Assessing container images in Amazon ECR for vulnerabilities before they are deployed to production clusters or serverless environments.
- Checking Lambda function code for known security issues so development teams can remediate problems before or shortly after release.
- Providing a continuous vulnerability assessment feed into AWS Security Hub for centralised security operations monitoring.
- Feeding findings into AWS Systems Manager or other tooling to drive patching workflows and track remediation of high-risk issues.

## 🏗 Architecture Placement

Amazon Inspector operates at the account and Region level as a managed security assessment service that analyses selected compute and container resources. It connects to EC2 instances, Amazon ECR repositories, and supported Lambda functions to perform scans based on the enabled configuration. Findings typically flow from Amazon Inspector to security operations tools such as AWS Security Hub or custom dashboards. It does not sit in the data path of user traffic but runs alongside workloads to assess their security posture.

## 🌍 5 Real-World Examples

- A financial services organisation uses Amazon Inspector to continuously scan EC2-based trading applications for vulnerabilities and prioritises remediation of critical findings before regulatory audits.
- A healthcare provider scans container images in Amazon ECR with Amazon Inspector before deploying them to production to reduce the risk of introducing known vulnerabilities into clinical systems.
- A retail company integrates Amazon Inspector findings with AWS Systems Manager to trigger patching workflows for high-severity issues on their online storefront EC2 instances.
- A media streaming platform uses Amazon Inspector assessments on Lambda functions that process user metadata to identify libraries with known security issues and schedule code updates.
- A government agency centralises Amazon Inspector findings from multiple accounts into AWS Security Hub so their security operations team can monitor vulnerability exposure across departments.

## 🎓 AWS Exam Clues

- Requirement to automatically scan EC2 instances and container images for known vulnerabilities points strongly to Amazon Inspector.
- A scenario mentioning continuous vulnerability assessment with findings, severities, and integration into AWS Security Hub aligns with Amazon Inspector.
- If the question talks about detecting vulnerabilities but not blocking traffic, Amazon Inspector is more appropriate than network protection services like AWS WAF or AWS Network Firewall.
- A need to evaluate security issues in Lambda function code as part of vulnerability management is a strong indicator for Amazon Inspector.
- When the focus is on vulnerability detection and assessment rather than patch deployment, Amazon Inspector is a better fit than AWS Systems Manager Patch Manager.

## 📝 Quick Revision

> Amazon Inspector is an AWS-managed vulnerability and configuration assessment service for EC2 instances, Amazon ECR container images, and supported Lambda functions. Use it when you need automated, continuous scanning for known security issues with findings sent to security tools or teams. Costs are typically driven by the number and type of assessed resources and the volume of assessments, while access is controlled through IAM and account configuration.

## 🏷 Keywords

`vulnerability assessment` • `continuous scanning` • `EC2 scanning` • `ECR image scanning` • `Lambda code scanning` • `security findings` • `severity ratings` • `managed rules` • `integration with Security Hub` • `assessment coverage` • `risk-based prioritisation` • `security posture`
