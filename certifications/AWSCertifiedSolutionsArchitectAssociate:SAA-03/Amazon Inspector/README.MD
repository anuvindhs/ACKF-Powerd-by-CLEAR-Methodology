# Amazon Inspector

`Amazon Inspector is a vulnerability and exposure assessment service for AWS workloads such as Amazon EC2 instances, container images in Amazon ECR, and Lambda functions. It automatically scans supported resources for known software vulnerabilities and unintended network exposure. Findings are delivered with severity and remediation guidance so security and operations teams can prioritize fixes.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Automated vulnerability findings for EC2, ECR, and Lambda = Amazon Inspector"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the Amazon Inspector control plane, including its scanning infrastructure, managed assessment logic, and integration with AWS resource metadata. AWS maintains and patches the underlying physical hosts, networking, and service software that perform inspections, as well as the managed storage used to retain findings. AWS also manages authentication and authorization mechanisms at the service boundary and integrates Inspector with AWS Security Hub and other AWS-native services at the platform level.

**Customer responsibilities:** The customer chooses which accounts and Regions to enable, configures which resource types and tags are in scope for scanning, and manages IAM permissions for users and automation that access Inspector. The customer must review findings, decide which vulnerabilities require action, and implement remediation using tools such as AWS Systems Manager, CI/CD pipelines, or manual patching. The customer also defines notification and escalation paths, integrates findings into ticketing or SIEM tools, and ensures that Inspector coverage matches compliance and risk requirements.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and the Amazon Inspector service components that perform vulnerability assessments. When an Inspector agent or integration is required on a resource type, AWS provides and updates the agent software delivered as part of the service, but the customer remains responsible for rolling out versions in line with their change management if configuration is needed. The customer patches the guest operating systems on Amazon EC2, the container base images and application dependencies stored in Amazon ECR, and the code and libraries in AWS Lambda functions that Inspector scans, as well as applying any configuration changes required to remediate findings.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon Elastic Container Registry
- AWS Lambda
- AWS Systems Manager
- AWS Security Hub

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["Security engineer"]
    ACC["AWS account"]
    EC2["Amazon EC2 instances"]
    ECR["Amazon ECR (container images)"]
    LMB["AWS Lambda functions"]
    INS["Amazon Inspector"]
    HUB["AWS Security Hub"]
    SSM["AWS Systems Manager"]
    EVT["Amazon EventBridge"]
    NT["Ticketing or chat ops"]

    A --> ACC
    ACC --> INS
    ACC --> EC2
    ACC --> ECR
    ACC --> LMB

    EC2 --> INS
    ECR --> INS
    LMB --> INS

    INS --> HUB
    INS --> EVT

    EVT --> SSM
    EVT --> NT
```

## 💡 Top 5 Features

- Automated, continuous assessment of supported Amazon EC2 instances, ECR container images, and Lambda functions helps reduce manual vulnerability scanning effort.
- Integration with AWS resource metadata and tags allows scoping scans to specific environments such as production, development, or particular applications.
- Findings are prioritized with severity levels and detailed vulnerability information, helping teams focus remediation on the highest-risk issues first.
- Built-in integration with AWS Security Hub and Amazon EventBridge enables central visibility and automated workflows for discovered vulnerabilities.
- Support for network exposure assessment on certain resource types can highlight unintended internet-exposed workloads that need tightened security groups or configuration.

## ✅ Top 5 Use Cases

- Security teams need continuous vulnerability visibility on EC2 workloads to meet compliance requirements and use Inspector to automatically identify missing patches and exposures.
- A DevOps team scans Amazon ECR images before deployment so that vulnerable base images are detected early and prevented from reaching production clusters.
- An organization running many Lambda functions relies on Inspector to identify vulnerable libraries used in serverless code without maintaining separate scanning infrastructure.
- A central security operations team aggregates Inspector findings in AWS Security Hub to prioritize cross-account remediation activities.
- An operations team connects Inspector findings to change-management workflows via EventBridge and Systems Manager to automate patching for frequently exploited vulnerabilities.

## 🏗 Architecture Placement

Amazon Inspector operates at the account and Region level as a managed security assessment service attached to supported compute and container resources. It uses AWS resource inventories and telemetry to automatically discover in-scope EC2 instances, ECR images, and Lambda functions, and then performs vulnerability and exposure assessments. Findings typically flow into AWS Security Hub, EventBridge, or ticketing systems, while remediation actions occur on the underlying workloads via tools such as Systems Manager, CI/CD pipelines, or manual changes. It does not sit in the application data path but rather observes and evaluates configuration and software components from the side.

## 🌍 5 Real-World Examples

- A financial services provider enables Amazon Inspector across production accounts so its security team can detect unpatched EC2 instances that handle payment processing and schedule remediation windows.
- A healthcare analytics platform uses Inspector to scan container images in Amazon ECR before they are deployed into a Kubernetes cluster, reducing the risk of vulnerable software entering a regulated environment.
- An online retail company configures Inspector to monitor Lambda functions that power order processing APIs, ensuring third-party libraries with known vulnerabilities are identified for update.
- A telecommunications operator integrates Inspector findings with its IT service management system so vulnerability tickets on network-monitoring servers are automatically created and tracked to closure.
- A technology startup with a small security team relies on Inspector to continuously assess development and staging EC2 environments, helping maintain visibility into vulnerabilities without operating its own scanning infrastructure.

## 🎓 AWS Exam Clues

- Requirement mentions automated vulnerability scanning for EC2 instances, container images in Amazon ECR, or Lambda functions within AWS accounts rather than network traffic analysis.
- Scenario asks for prioritized vulnerability findings with severity ratings that can be sent to Security Hub or EventBridge for workflow automation.
- Question contrasts vulnerability detection with intrusion detection, where vulnerability scanning pointing to Inspector differs from threat detection that may point to Amazon GuardDuty.
- Design requires continuous assessment of new or changed resources without manual scheduling of scans, indicating a managed assessment service like Inspector.
- Workload description focuses on identifying software CVEs or package vulnerabilities rather than blocking attacks in real time, which aligns with Inspector rather than a firewall service.

## 📝 Quick Revision

> Amazon Inspector is a managed vulnerability and exposure assessment service for EC2, ECR images, and Lambda functions inside AWS. Use it when you need continuous, automated discovery and prioritization of software and network exposure issues without running your own scanners. Plan how findings integrate into Security Hub or ticketing tools and remember that remediation and OS or code patching remain the customer’s responsibility.

## 🏷 Keywords

`Vulnerability assessment` • `Exposure management` • `EC2 scanning` • `ECR image scanning` • `Lambda code scanning` • `CVEs and findings` • `Severity prioritization` • `Continuous scanning` • `Tag-based scoping` • `Security Hub integration` • `EventBridge integration` • `Automated remediation workflows`
