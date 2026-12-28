# AWS Firewall Manager

`AWS Firewall Manager is a security management service that lets you centrally configure and manage supported network protection policies across multiple AWS accounts and resources. It works with services such as AWS WAF, AWS Shield Advanced, Amazon VPC security groups, and AWS Network Firewall to apply consistent rules. It is typically used in multi-account, multi-region environments governed through AWS Organizations.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Central, organization-wide policy management for WAF, Shield, and network protections = AWS Firewall Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying infrastructure, control plane, and service APIs for AWS Firewall Manager, including scaling and availability of the policy management service. AWS maintains and patches the hardware, networking, and virtualization layers that support the service as well as the managed service platform that stores policy metadata and orchestrates deployment to integrated services. AWS also manages authentication and authorization mechanisms for the service interface through AWS IAM and integration with AWS Organizations.

**Customer responsibilities:** The customer designs and defines security policies in AWS Firewall Manager, including which resources and accounts are in scope, rule groups to associate, and remediation behaviors. The customer configures and secures the integrated protections themselves (for example specific AWS WAF rules, Network Firewall rule groups, or security group configurations), sets appropriate IAM permissions, and monitors findings and compliance status. The customer must ensure policies do not block legitimate traffic, review changes before broad rollout, integrate alerts into their monitoring processes, and maintain any automation or incident response procedures that act on Firewall Manager signals.

**Patching responsibilities:** AWS is responsible for patching the physical infrastructure, networking devices, and virtualization layers that support AWS Firewall Manager, and for updating the managed service platform itself. There is no customer-managed operating system, container runtime, or middleware layer inside Firewall Manager, so those patching responsibilities do not apply to the customer. The customer is responsible for updating their own applications, operating systems, and network configurations on protected resources, as well as keeping their rule definitions, security policies, and any custom automation up to date when new threats or architectural changes arise.

## 🎯 Commonly Used With

- AWS WAF
- AWS Shield Advanced
- AWS Network Firewall
- Amazon VPC
- AWS Organizations

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    OU["AWS Organizations (multiple accounts)"]
    SEC["Security account (Firewall Manager admin)"]
    FMS["AWS Firewall Manager"]
    WAF["AWS WAF"]
    SH["AWS Shield Advanced"]
    NF["AWS Network Firewall"]
    SG["Amazon VPC security groups"]
    ALB["Application Load Balancer"]
    CF["Amazon CloudFront"]
    VPC["Amazon VPC (workloads)"]

    OU --> SEC
    SEC --> FMS
    FMS --> WAF
    FMS --> SH
    FMS --> NF
    FMS --> SG
    CF --> WAF
    CF --> SH
    ALB --> WAF
    VPC --> NF
    VPC --> SG

    note1["Firewall Manager centrally defines and deploys security policies across accounts to WAF, Shield Advanced, Network Firewall, and VPC security groups protecting CloudFront, ALBs, and VPC workloads."]
```

## 💡 Top 5 Features

- Centralized policy management for AWS WAF, AWS Shield Advanced, AWS Network Firewall, and VPC security groups across multiple accounts in an AWS Organization.
- Automatic policy enforcement that can bring new and existing in-scope accounts and resources into compliance based on configured rules.
- Integration with AWS Organizations to scope policies at the organization, organizational unit, or account level for consistent governance.
- Compliance reporting that shows which resources are protected by required policies and which are out of compliance for follow-up action.
- Support for different policy types, such as WAF web ACL policies, Shield Advanced protection policies, network firewall policies, and security group policies, enabling layered defenses.

## ✅ Top 5 Use Cases

- Enforcing a mandatory AWS WAF web ACL on all internet-facing Application Load Balancers and Amazon CloudFront distributions across every account in an AWS Organization.
- Requiring AWS Shield Advanced protections for critical public-facing resources in multiple production accounts with consistent policy and easier onboarding.
- Standardizing Amazon VPC security group configurations by detecting or remediating overly permissive rules across many application accounts.
- Rolling out AWS Network Firewall policies centrally to segment traffic between VPCs in a multi-account environment while keeping rule management in one place.
- Providing security operations teams with a single pane of glass to see whether newly created resources in any account meet required network protection standards.

## 🏗 Architecture Placement

AWS Firewall Manager operates as an organization-level control plane that sits above individual protection services like AWS WAF, AWS Shield Advanced, Amazon VPC security groups, and AWS Network Firewall. It is typically administered from a designated security or tooling account and uses AWS Organizations to discover and target member accounts and resources. Requests do not pass through Firewall Manager at data path time; instead, the service deploys and manages policies on the underlying enforcement services that inspect or filter the traffic. Its main failure boundary is the management layer for creating and updating policies, while the actual traffic handling resilience depends on each integrated protection service.

## 🌍 5 Real-World Examples

- A financial services company uses AWS Firewall Manager to ensure that every internet-facing API behind Application Load Balancers has a standard AWS WAF ruleset applied across multiple regulated accounts.
- A healthcare provider configures Firewall Manager to require AWS Shield Advanced protections on all public-facing endpoints in production accounts, helping security teams maintain consistent DDoS defenses.
- A global retail organization uses Firewall Manager to detect and optionally remediate overly permissive VPC security groups, reducing the risk of accidental wide-open network access in development accounts.
- A telecommunications provider centralizes AWS Network Firewall policies through Firewall Manager so that inter-VPC traffic across dozens of accounts follows the same inspection and blocking rules.
- A technology startup that rapidly spins up new accounts via AWS Organizations uses Firewall Manager to automatically bring new CloudFront distributions and load balancers into compliance with corporate WAF policies.

## 🎓 AWS Exam Clues

- Scenario mentions centrally managing AWS WAF rules or web ACLs for many accounts or resources through AWS Organizations, pointing to AWS Firewall Manager.
- Requirement is that any new internet-facing load balancer or CloudFront distribution must automatically receive a standard WAF policy across all accounts, suggesting Firewall Manager.
- Question highlights enforcing consistent VPC security group or network firewall policies at scale in a multi-account environment, which aligns with Firewall Manager capabilities.
- Clue mentions security administrators working from a dedicated security account to govern protections for member accounts, indicating use of Firewall Manager with AWS Organizations.
- If the requirement is only to define rules for a single WAF web ACL, AWS WAF alone may be enough, but multi-account, organization-wide policy control suggests Firewall Manager.

## 📝 Quick Revision

> AWS Firewall Manager is a central policy management service for AWS WAF, AWS Shield Advanced, Amazon VPC security groups, and AWS Network Firewall across AWS Organizations accounts. Use it when you need consistent, organization-wide network and application-layer protections that automatically apply to new and existing resources. Key considerations are that it relies on AWS Organizations, affects multiple accounts at once, and that actual traffic filtering and availability depend on the integrated enforcement services.

## 🏷 Keywords

`centralized security policy` • `organization-wide enforcement` • `WAF policy management` • `Shield Advanced onboarding` • `Network Firewall policy` • `VPC security group policy` • `multi-account governance` • `automatic compliance` • `security account admin` • `AWS Organizations integration` • `web ACL policies` • `network protection at scale`
