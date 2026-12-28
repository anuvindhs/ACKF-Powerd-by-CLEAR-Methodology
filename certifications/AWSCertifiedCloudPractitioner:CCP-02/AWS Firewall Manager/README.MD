# AWS Firewall Manager

`AWS Firewall Manager is a security management service that centralizes the configuration of certain network protection services across multiple AWS accounts and resources. It works with services such as AWS WAF, AWS Shield Advanced, and Amazon VPC security groups to apply consistent policies. It is typically used by security or cloud platform teams in organizations that use AWS Organizations for multi-account setups.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Central security policy across many accounts for WAF, Shield, and security groups = AWS Firewall Manager"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying Firewall Manager service, including its control plane, APIs, console, and integrations with other supported AWS security services. AWS manages and patches the infrastructure, network, hypervisors, and managed service components that run Firewall Manager. AWS is also responsible for enforcing the service’s internal logic that evaluates policies and distributes configurations to supported services when customers define and enable policies.

**Customer responsibilities:** The customer defines security policies in Firewall Manager, selects the scope of accounts and resources through AWS Organizations, and decides which protections to enable, such as WAF rules or Shield Advanced protections. Customers must configure appropriate IAM permissions, AWS Organizations structure, tagging strategies, and guardrails that determine how policies are applied. Customers are responsible for monitoring security alerts and findings from the underlying services (such as AWS WAF or AWS Shield Advanced), adjusting rules and policies over time, and ensuring that configurations meet their compliance requirements.

**Patching responsibilities:** AWS patches the physical infrastructure, network, and managed Firewall Manager service components. There is no customer-managed operating system or runtime within Firewall Manager itself. Customers remain responsible for patching guest operating systems, applications, and any other resources being protected (such as Amazon EC2 instances or container workloads), as well as updating any custom WAF rule sets or security group configurations that are referenced by Firewall Manager policies. If customer applications or configurations require changes in response to identified threats, the customer must implement and maintain those changes using the relevant services or automation tools.

## 🎯 Commonly Used With

- AWS WAF
- AWS Shield Advanced
- AWS Organizations
- Amazon VPC
- AWS Security Hub

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    O["AWS Organizations (management account)"]
    FM["AWS Firewall Manager (central policies)"]
    WAF["AWS WAF (web ACLs)"]
    SH["AWS Shield Advanced"]
    SG["Amazon VPC security groups"]
    ALB["Application Load Balancer"]
    CF["Amazon CloudFront"]
    ACC1["Member account 1"]
    ACC2["Member account 2"]
    O --> FM
    FM --> WAF
    FM --> SH
    FM --> SG
    ACC1 --> WAF
    ACC1 --> SH
    ACC1 --> SG
    ACC2 --> WAF
    ACC2 --> SH
    ACC2 --> SG
    CF --> WAF
    CF --> SH
    CF --> ALB
    ALB --> SG
```

## 💡 Top 5 Features

- Centralized policy management for AWS WAF, AWS Shield Advanced, and certain VPC security group configurations across multiple accounts.
- Integration with AWS Organizations to define and enforce policies by organization, account, OU, region, or resource tags.
- Ability to automatically apply security policies to newly created, in-scope resources so that protections remain consistent as the environment grows.
- Support for detecting policy violations and reporting noncompliant resources to help security teams identify gaps in protection.
- Capability to group security policies by use case, such as requiring specific WAF rule groups or mandating that certain resources are protected by AWS Shield Advanced.

## ✅ Top 5 Use Cases

- Enforcing a mandatory set of AWS WAF rules on all public-facing load balancers and CloudFront distributions across every account in an organization.
- Ensuring that all eligible internet-facing resources in member accounts are enrolled in AWS Shield Advanced according to central security policies.
- Standardizing VPC security group rules so that only approved ports and CIDR ranges are allowed across production accounts.
- Supporting compliance initiatives by centrally defining security policies and identifying accounts or resources that do not meet required protections.
- Scaling a security operations model where a central team defines guardrails, while individual application teams create resources that automatically inherit those protections.

## 🏗 Architecture Placement

AWS Firewall Manager sits at the management and governance layer, usually operated from an AWS Organizations management or delegated administrator account. It does not sit in the data path; instead, it configures and coordinates underlying protection services like AWS WAF, AWS Shield Advanced, and Amazon VPC security groups in member accounts. Security or platform teams interact with Firewall Manager via the console, CLI, or API, and it in turn pushes or validates configurations in the connected services. It is typically used in multi-account environments where consistent network and application-layer protections are required.

## 🌍 5 Real-World Examples

- A financial services organization uses AWS Firewall Manager to require that all public APIs behind Application Load Balancers have a standard WAF web ACL, reducing inconsistent security configurations.
- A healthcare provider centrally enables AWS Shield Advanced protections for all internet-facing resources and relies on Firewall Manager to keep new resources enrolled automatically.
- A global retailer applies organization-wide VPC security group policies through Firewall Manager to prevent common misconfigurations, such as wide-open SSH access.
- A telecommunications company uses Firewall Manager to identify CloudFront distributions that are missing required WAF protections and to bring them into compliance.
- An education platform operator delegates security policy management to a central security team that uses Firewall Manager to enforce guardrails while individual teams manage their own accounts.

## 🎓 AWS Exam Clues

- Requirement to centrally manage AWS WAF or Shield Advanced policies across many AWS accounts points strongly to AWS Firewall Manager.
- Mention of AWS Organizations and automatically applying security protections to new in-scope resources is a key indicator for AWS Firewall Manager.
- A scenario asking for identification of noncompliant resources relative to centrally defined WAF or security group policies aligns with AWS Firewall Manager.
- If the question is about defining individual web ACL rules for a single application only, that is typically AWS WAF rather than AWS Firewall Manager.
- When the requirement is central security governance for multiple accounts instead of just detecting threats, AWS Firewall Manager is distinct from services like Amazon GuardDuty.

## 📝 Quick Revision

> AWS Firewall Manager is used to centrally configure and enforce security policies for supported services such as AWS WAF, AWS Shield Advanced, and certain VPC security groups across multiple accounts. It is appropriate when you use AWS Organizations and need consistent network and application-layer protections applied automatically to in-scope resources. Key fundamentals include IAM and Organizations access control for who can manage policies, and the fact that charges come from the underlying protection services you enable rather than from Firewall Manager alone.

## 🏷 Keywords

`centralized security policy` • `multi-account governance` • `AWS WAF policies` • `Shield Advanced integration` • `VPC security group policies` • `AWS Organizations integration` • `policy scope and tagging` • `noncompliant resources` • `delegated administrator` • `network protection governance` • `automatic policy application` • `multi-account compliance`
