# AWS Firewall Manager

`AWS Firewall Manager is a centralized security policy management service that helps create, apply, and monitor firewall and related security policies across multiple AWS accounts and resources through AWS Organizations. It operates as a management plane that defines policies which are enforced by integrated protective services such as AWS WAF, AWS Shield Advanced, and AWS Network Firewall. It normally sits in the security management layer of an AWS architecture to enforce consistent protections and report policy compliance across accounts and resources.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Centralized multi-account security policy management + WAF/Shield/Network Firewall = AWS Firewall Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Firewall Manager control plane, console, APIs, service platform, and the underlying AWS infrastructure that hosts the service; AWS ensures the availability and security of the managed service platform and its integrations with other AWS service control planes. AWS also maintains and patches the infrastructure and managed runtime that run Firewall Manager. Enforcement of protections is performed by the integrated services (for example AWS WAF, AWS Shield, AWS Network Firewall), which are separate services operated by AWS according to their own responsibility models.

**Customer responsibilities:** The customer configures policies, scopes, resource targeting, account and organizational units, remediation options, and IAM permissions; the customer also enables and configures the integrated protective services (for example create WAF web ACLs or Network Firewall rule groups) or selects managed rules to be applied. The customer monitors policy compliance, reviews policy-driven changes, ensures correct resource tagging and account structure, and implements any application-level changes required to support the policies. The customer must also manage and patch any resources they own such as EC2 instances, container images, application code, and libraries.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and the managed service platform that runs the Firewall Manager control plane. AWS patches the managed runtime and service components for Firewall Manager itself. The customer is responsible for patching guest operating systems, application runtimes, libraries, dependencies, and customer-deployed applications on resources they own (for example EC2 instances or self-managed container hosts). If protections are applied to managed services (for example AWS Lambda or managed load balancers), the customer remains responsible for their application code and configuration while AWS manages the underlying managed service platform patching.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    Admin["Security admin account"]
    FWM["AWS Firewall Manager"]
    ORG["AWS Organizations"]
    WAF["AWS WAF (Web ACLs)"]
    NF["AWS Network Firewall"]
    RES["Member account resources"]
    Admin --> FWM
    FWM --> ORG
    FWM --> WAF
    FWM --> NF
    WAF --> RES
    NF --> RES
```

## 💡 Top 5 Features

- Centralized creation and deployment of security policies that target AWS WAF, AWS Shield Advanced, AWS Network Firewall, and supported resource types.
- Integration with AWS Organizations to apply and enforce policies across multiple accounts and organizational units when enabled.
- Policy evaluation and compliance reporting that shows which accounts and resources are compliant or noncompliant with defined policies.
- Capability to automatically apply policies to newly created or discovered resources in scope when configured.
- Support for multiple policy types including WAF policies, Shield Advanced protections, Network Firewall policies, and security group policies.

## ✅ Top 5 Use Cases

- Enforcing consistent WAF web ACLs across many accounts and application endpoints to maintain a standard web protection posture.
- Applying Shield Advanced protections and DDoS-related policy settings organization-wide when Shield Advanced is enabled.
- Deploying and maintaining AWS Network Firewall rulesets across VPCs in multiple accounts to standardize network perimeter controls.
- Detecting and remediating overly permissive security group rules across an organization by applying security group policies.
- Providing central visibility and compliance reporting of firewall and protection policy status across an enterprise AWS environment.

## 🏗 Architecture Placement

AWS Firewall Manager sits in the central security management layer, typically operated from a designated administrator account within an AWS Organization; it receives administrator configuration and uses AWS Organizations information to target member accounts. It does not itself inspect or block traffic — instead it configures and manages protections provided by services such as AWS WAF, AWS Shield Advanced, and AWS Network Firewall and reports compliance status. Depending on policy configuration, Firewall Manager can automatically apply those protective configurations to resources in member accounts and selected regions.

## 🎯 Commonly Used With

```
- AWS WAF
- AWS Shield
- AWS Network Firewall
- Amazon VPC
- AWS Organizations
```

## 🌍 5 Real-World Examples

- A bank centralizes WAF web ACLs and managed rule deployment across its development, staging, and production accounts to ensure consistent web application protections and simplify audits.
- A global retailer uses Firewall Manager to deploy and monitor AWS Network Firewall rule groups across VPCs in multiple accounts to enforce a standardized network filtering baseline.
- A healthcare provider applies security group policies across numerous accounts to detect and remediate overly permissive inbound rules that could expose protected systems.
- A telecommunications operator coordinates Shield Advanced protections and emergency response settings from a central account to ensure consistent DDoS protection coverage across high-value endpoints.
- A SaaS vendor uses Firewall Manager to automatically apply WAF web ACLs to newly created application endpoints across customer-dedicated accounts to maintain uniform application-layer protections.

## 🎓 AWS Exam Clues

- Use Firewall Manager when you need centralized, organization-wide policy management and enforcement across multiple AWS accounts.
- Firewall Manager requires an AWS Organizations structure and a delegated administrator account to manage policies across member accounts.
- Firewall Manager defines and deploys policies but relies on integrated services (for example AWS WAF, Shield, Network Firewall) to perform traffic inspection or blocking.
- Choose Firewall Manager when you want automated application of protections to new accounts or resources to reduce manual configuration drift.
- Firewall Manager provides compliance reporting and policy evaluation useful for governance and audit workflows in multi-account environments.

## 📝 Quick Revision

> AWS Firewall Manager centralizes the creation, application, and monitoring of firewall and protection policies across multiple AWS accounts using AWS Organizations. Use it when you need organization-level policy enforcement and compliance reporting; ensure integrated services (WAF, Shield, Network Firewall) are configured and that IAM, account structure, and monitoring are correctly set up.

## 🏷 Keywords

`centralized policy management` • `organization-level enforcement` • `AWS Organizations` • `WAF policy` • `Shield Advanced` • `Network Firewall policy` • `security group policy` • `policy compliance reporting` • `auto-apply policies` • `delegated administrator` • `multi-account security` • `policy remediation`
