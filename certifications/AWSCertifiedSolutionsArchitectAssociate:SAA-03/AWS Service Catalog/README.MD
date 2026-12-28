# AWS Service Catalog

`AWS Service Catalog lets you define, govern, and distribute approved cloud products (like CloudFormation stacks, EC2 images, and applications) for your users to deploy. It provides a central catalog of standardized, preconfigured offerings with constraints and guardrails. It is commonly used by platform and operations teams to enable self-service provisioning while maintaining control and compliance across accounts and organizations.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Preapproved self-service cloud products with guardrails = AWS Service Catalog"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying Service Catalog control plane, APIs, console, and supporting infrastructure. AWS manages scaling, availability, and patching of the Service Catalog service components that store portfolio, product, and constraint metadata. AWS protects the underlying physical infrastructure, networking, and service platform on which Service Catalog runs and integrates it with AWS Identity and Access Management for authentication and authorization enforcement at the service boundary.

**Customer responsibilities:** The customer designs portfolios, products, and versions, including the underlying CloudFormation templates, AMIs, and configuration of each product. The customer defines IAM roles, launch constraints, tagging rules, and other constraints that control who can launch what, in which accounts and regions. The customer remains responsible for the security, configuration, patching, and compliance of any provisioned resources (such as EC2 instances, RDS databases, or Lambda functions) created from Service Catalog products, along with monitoring, logging, and lifecycle management of those resources.

**Patching responsibilities:** AWS patches the physical servers, networking, storage, and managed Service Catalog platform components. There is no customer-managed operating system for the Service Catalog control plane itself. The customer is responsible for patching and updating all resources deployed by Service Catalog products, such as guest operating systems on EC2, database engines on self-managed databases, application runtimes, libraries, and application code. When products are defined through CloudFormation templates, the customer must update templates and product versions to roll out new configurations or patched AMIs to consuming users.

## 🎯 Commonly Used With

- AWS CloudFormation
- AWS Identity and Access Management
- AWS Organizations
- AWS Lambda
- AWS Service Catalog AppRegistry

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    Admin["Platform admin / Cloud engineering"]
    SC["AWS Service Catalog (portfolios & products)"]
    CFN["AWS CloudFormation (product templates)"]
    ORG["AWS Organizations (multi-account)"]
    IAM["AWS Identity and Access Management (roles & permissions)"]
    USER["End user / Developer"]
    PRODACC["Target AWS account (workload account)"]
    RES["Provisioned resources (EC2, RDS, etc.)"]

    Admin --> SC
    SC --> CFN
    Admin --> IAM
    ORG --> SC
    USER --> SC
    SC --> PRODACC
    PRODACC --> RES
    IAM --> USER
    IAM --> SC
```

## 💡 Top 5 Features

- Portfolio and product management lets you group approved CloudFormation-based products and control which users or groups can access them across accounts and regions.
- Launch constraints and IAM role constraints enforce that products are provisioned using specific roles, controlling permissions and separation of duties between requesters and executors.
- Versioned products allow you to publish updated infrastructure definitions while keeping older versions available or deprecating them in a controlled way.
- Tag options and constraint policies can enforce consistent tagging and configuration standards to support cost allocation, governance, and automation requirements.
- Integration with AWS Organizations enables centralized definition of portfolios that can be shared and consumed across multiple member accounts for standardized environments.

## ✅ Top 5 Use Cases

- Enterprise platform teams providing a self-service catalog of standardized VPC, network, and baseline infrastructure stacks so application teams can deploy environments consistently.
- Regulated environments where only preapproved database or compute configurations can be deployed, with IAM and tagging constraints to meet compliance requirements.
- Multi-account setups where central IT defines standard landing zones, application patterns, or data platform stacks for use across development, test, and production accounts.
- Managed service providers exposing curated portfolios of infrastructure and application stacks to different customer accounts while retaining control over templates and updates.
- Organizations migrating workloads that want to encapsulate complex CloudFormation templates into simpler selectable products for non-expert users to deploy repeatable stacks.

## 🏗 Architecture Placement

AWS Service Catalog sits at the account or organization governance layer, in front of the services that actually provision resources such as AWS CloudFormation. Administrators define products and constraints in a central catalog, and end users access these through the AWS Management Console, CLI, or APIs. When a user launches a product, Service Catalog triggers provisioning in the target account using CloudFormation and specified IAM roles, resulting in resources like EC2, RDS, or VPC components. Its main failure boundaries relate to its regional service control plane and the individual provisioned stacks in each target account.

## 🌍 5 Real-World Examples

- A financial services platform team defines portfolios for standard three-tier application stacks so developers can launch compliant environments without needing direct CloudFormation expertise.
- A healthcare organization uses Service Catalog to offer prehardened EC2 and RDS patterns with required encryption and tagging for clinical applications.
- A retail company centralizes landing zone network and logging setups as Service Catalog products to ensure every new workload account is created with the same controls.
- A telecommunications provider uses Service Catalog with AWS Organizations to share standardized analytics platform stacks to multiple business units while controlling IAM roles used for provisioning.
- A technology startup adopts Service Catalog so internal teams can request sandbox, staging, and production environments from a curated catalog instead of manually crafting infrastructure templates.

## 🎓 AWS Exam Clues

- Requirement mentions a central catalog of preapproved cloud products or blueprints for self-service provisioning with guardrails and standardization.
- Scenario highlights separation of duties where end users request environments but provisioning must occur through specific IAM roles managed by a platform team.
- Organization needs to share standardized infrastructure stacks across many AWS accounts managed through AWS Organizations while maintaining governance in one place.
- Question talks about managing versions of infrastructure templates and rolling out updated configurations in a controlled, governed manner.
- Need to enforce consistent tags and configuration rules whenever infrastructure is provisioned, tied to cost allocation or compliance governance.

## 📝 Quick Revision

> AWS Service Catalog provides a governed, self-service catalog of approved infrastructure and application products, typically backed by CloudFormation templates. Use it when platform teams must let users deploy standardized stacks while keeping control over configuration, permissions, and compliance. Consider how IAM roles, cross-account sharing with AWS Organizations, and product versioning affect blast radius, rollout strategy, and operational overhead.

## 🏷 Keywords

`portfolio` • `product` • `versioning` • `launch constraints` • `tag options` • `self-service provisioning` • `governed catalog` • `CloudFormation templates` • `cross-account sharing` • `AWS Organizations integration` • `AppRegistry` • `constraints`
