# AWS Network Firewall

`AWS Network Firewall is a managed, stateful network firewall and intrusion prevention service for Amazon VPC. It inspects and controls traffic at the VPC perimeter using rule groups and policies. It typically sits between subnets or VPCs to enforce centralized network security controls.`

## 🗂 Resource Category

Networking and Content Delivery • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Managed, stateful VPC perimeter firewall with advanced rules = AWS Network Firewall"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying hardware, network infrastructure, and managed AWS Network Firewall service control plane. AWS manages availability, scalability of the service endpoints, and the internal firewall engine software that processes traffic. AWS also maintains integrations with services such as Amazon VPC and AWS CloudFormation for provisioning and management.

**Customer responsibilities:** The customer designs the VPC architecture, selects which subnets use the firewall, and configures firewall policies and rule groups. The customer defines allowed and denied traffic patterns, logging configuration, IAM access controls, and integrates alerts with monitoring or SIEM tools. The customer must monitor logs, tune rules to reduce false positives or negatives, test changes, and ensure compliance with organizational security requirements.

**Patching responsibilities:** AWS patches the physical infrastructure, networking fabric, and the managed firewall software platform that runs AWS Network Firewall. There is no guest operating system for the customer to patch because the firewall endpoints are managed resources, not customer-managed instances. The customer remains responsible for updating and maintaining any rule sets, domain lists, and configurations, as well as patching any applications, operating systems, or appliances behind the firewall that the service helps to protect.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Transit Gateway
- Amazon CloudWatch
- AWS Firewall Manager
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    IGW["Internet Gateway"]
    TGW["AWS Transit Gateway"]
    FW["AWS Network Firewall endpoint"]
    PUB["Public subnet (NAT/ALB)"]
    APP["Private app subnets"]
    VPC["Amazon VPC"]

    IGW --> VPC
    VPC --> TGW
    TGW --> FW
    FW --> PUB
    FW --> APP

    CW["Amazon CloudWatch (logs/metrics)"]
    S3["Amazon S3 (log storage)"]

    FW --> CW
    FW --> S3

    FM["AWS Firewall Manager (policy mgmt)"]
    FM --> FW
```

## 💡 Top 5 Features

- Managed, stateful inspection of VPC traffic using firewall policies and rule groups to centrally control allowed and denied flows.
- Support for deep packet inspection and intrusion prevention-style rules using pattern-based and protocol-aware inspection within the managed firewall engine.
- Tight integration with Amazon VPC and AWS Transit Gateway to route traffic through centralized inspection points for multiple subnets or VPCs.
- Flexible logging of accepted, dropped, and alert traffic to destinations such as Amazon CloudWatch Logs or Amazon S3 for monitoring and forensics.
- Rule groups that support stateless and stateful rules, enabling layered evaluation of traffic for both simple packet filtering and connection-aware policies.

## ✅ Top 5 Use Cases

- Centralizing outbound internet egress inspection from multiple private subnets to enforce organization-wide security and compliance policies.
- Protecting workloads in multiple VPCs by routing traffic through a shared inspection VPC using AWS Transit Gateway and AWS Network Firewall.
- Segmenting sensitive application tiers within a VPC and inspecting east–west traffic between subnets to reduce lateral movement risk.
- Enforcing strict outbound domain or IP allowlists for regulated workloads that must only access approved external services.
- Capturing detailed network traffic logs for security operations and incident investigations without managing firewall appliances on Amazon EC2.

## 🏗 Architecture Placement

AWS Network Firewall operates inside an Amazon VPC, typically in dedicated firewall subnets that sit on the traffic path between resources and their destinations. Traffic is routed to the firewall endpoints using VPC route tables or AWS Transit Gateway routing, so that packets pass through the firewall before reaching the internet or other VPCs. It connects to logging services such as Amazon CloudWatch Logs or Amazon S3 for telemetry and may be controlled centrally through AWS Firewall Manager. Failure boundaries are tied to the regional, VPC, and AZ placement of firewall endpoints and the correctness of routing configuration.

## 🌍 5 Real-World Examples

- A financial services provider routes all outbound traffic from trading applications through AWS Network Firewall to enforce strict egress controls and capture detailed logs for audits.
- A healthcare analytics platform uses a central inspection VPC with AWS Network Firewall to inspect traffic between multiple application VPCs connected via AWS Transit Gateway.
- An online retail platform segments payment-processing subnets and inspects all traffic between web, application, and database tiers with AWS Network Firewall to reduce lateral attack paths.
- A media streaming service uses AWS Network Firewall to enforce domain-based rules for content distribution backends while keeping application teams from managing individual firewall appliances.
- A public sector agency deploys AWS Network Firewall in a shared services VPC to provide standardized network security controls for multiple project VPCs with separate applications.

## 🎓 AWS Exam Clues

- Requirement for a managed, stateful firewall at the VPC or Transit Gateway level that inspects traffic flows, not just security group rules, points to AWS Network Firewall.
- Scenario describing centralized inspection for many VPCs through a shared inspection VPC and Transit Gateway often aligns with AWS Network Firewall plus routing changes.
- Need for both stateless packet filtering and stateful, connection-aware rules in a managed service, beyond security groups and NACLs, suggests AWS Network Firewall.
- Requirement to send detailed firewall logs of accepted and dropped traffic to Amazon S3 or Amazon CloudWatch Logs without managing EC2-based appliances fits AWS Network Firewall.
- Comparison between simple edge protections like AWS WAF for HTTP and deeper VPC-level network inspection including non-HTTP protocols indicates AWS Network Firewall as the choice.

## 📝 Quick Revision

> AWS Network Firewall is a managed, stateful network firewall that inspects and controls VPC traffic using rule groups and policies. Use it when you need centralized, scalable network-layer and transport-layer inspection for many subnets or VPCs without managing firewall instances. Consider routing design, logging destinations, and how firewall placement affects failover behaviour and data transfer cost.

## 🏷 Keywords

`VPC firewall` • `stateful inspection` • `stateless rules` • `stateful rule groups` • `centralized inspection VPC` • `egress filtering` • `east-west inspection` • `transit gateway integration` • `firewall endpoints` • `network security policy` • `traffic logging` • `AWS Firewall Manager integration`
