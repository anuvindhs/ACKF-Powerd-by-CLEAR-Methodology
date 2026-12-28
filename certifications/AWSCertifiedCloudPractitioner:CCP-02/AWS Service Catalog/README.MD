# AWS Service Catalog

`AWS Service Catalog is a managed service for creating and managing approved collections of AWS resources called portfolios and products. It lets central IT or platform teams define standardized, compliant templates that other users can self-service deploy without needing deep AWS knowledge. It typically sits between governance teams and end users, acting as a controlled front door to AWS resources.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Pre-approved cloud products + self-service catalog for teams = AWS Service Catalog"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and maintains the underlying Service Catalog control plane, APIs, consoles, and integration points with other AWS services. AWS manages the infrastructure hosting the service, including physical hardware, networking, hypervisors, and the managed service platform. AWS patches and updates the Service Catalog software components and scales the service backend as needed.

**Customer responsibilities:** The customer designs and maintains portfolios, products, and versions, including the underlying CloudFormation or other infrastructure templates used by Service Catalog. The customer defines permissions for who can create and manage catalogs and who can launch products, using AWS Identity and Access Management, AWS Organizations, or other access controls. The customer is responsible for the configuration, security, compliance, and lifecycle of the provisioned resources, including monitoring, data protection, and access controls for those resources.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, networking, hypervisor, and the AWS Service Catalog control plane. The customer is responsible for patching and maintaining any resources created through Service Catalog, such as Amazon EC2 instances, databases, or applications, according to the shared responsibility model for each underlying service. Service Catalog itself does not patch launched resources; it only orchestrates and governs their provisioning based on customer-defined templates and constraints.

## 🎯 Commonly Used With

- AWS CloudFormation
- AWS Identity and Access Management
- AWS Organizations
- AWS Service Catalog AppRegistry
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["End user (developer/business user)"]
    P["Portfolio in AWS Service Catalog"]
    PRD["Product (CloudFormation template)"]
    CFN["AWS CloudFormation"]
    RES["Provisioned resources (EC2, RDS, S3, etc.)"]
    ADM["Central IT / platform team"]
    IAM["AWS IAM and AWS Organizations policies"]

    ADM --> P
    P --> PRD
    U -->|Launch product| P
    P -->|Uses template| CFN
    CFN --> RES
    IAM --> U
    IAM --> P
    IAM --> RES
```

## 💡 Top 5 Features

- Lets you create portfolios of approved products (such as application stacks or environments) that users can self-service deploy within defined permissions and limits.
- Supports products based on AWS CloudFormation templates, enabling consistent and repeatable provisioning of complex multi-resource solutions.
- Provides constraints to control product configuration options, such as allowed instance types or network settings, to enforce governance and compliance.
- Integrates with AWS Identity and Access Management and AWS Organizations to control which users, groups, or accounts can access specific portfolios and products.
- Tracks and manages product versions, so users can update provisioned products to newer, centrally approved versions under governance controls.

## ✅ Top 5 Use Cases

- Central IT defines approved application stacks and environments that developers can launch on demand without needing full administrative access to AWS.
- An enterprise creates standardized dev, test, and production environments so project teams can deploy them consistently across multiple accounts.
- A finance or compliance team uses Service Catalog constraints to limit which sizes of instances or types of storage business units can deploy.
- A managed services provider offers curated infrastructure packages to internal or external customers while maintaining centralized control of templates and updates.
- An organization builds a governed internal cloud marketplace where business users can request analytics workspaces, data platforms, or line-of-business applications as products.

## 🏗 Architecture Placement

AWS Service Catalog sits at the management and governance layer of an AWS environment between central administrators and end users. Administrators use it to define portfolios and products backed by infrastructure templates, while end users access it through the console, APIs, or integrations to launch approved resources. It typically integrates with AWS Identity and Access Management and AWS Organizations for access control and uses AWS CloudFormation to provision underlying resources in target accounts. The provisioned resources then participate in the broader application architecture like any other AWS infrastructure components.

## 🌍 5 Real-World Examples

- A bank’s central cloud team publishes a catalog of compliant application blueprints so development squads can quickly set up regulated environments while meeting internal policies.
- A healthcare provider uses Service Catalog to offer pre-approved data analytics workspaces, ensuring that every deployment follows strict network and encryption standards.
- A large retailer’s IT department creates a catalog of standardized branch-office infrastructure stacks so regional teams can provision environments consistently in multiple accounts.
- A telecommunications company offers internal self-service products for API platforms, where Service Catalog provisions the necessary compute, networking, and logging resources through templates.
- A public sector agency uses Service Catalog to control which services and configurations staff can deploy, helping meet governance requirements across many projects and departments.

## 🎓 AWS Exam Clues

- Scenario mentions a central team providing pre-approved infrastructure or application stacks that other teams can self-service deploy under governance controls.
- Requirement is to standardize how environments are provisioned across many accounts while limiting what settings end users can change.
- Question refers to an internal cloud marketplace or catalog of approved products rather than ad hoc provisioning by individual users.
- Need to enforce configuration constraints, such as limiting instance types or networks, on what users can deploy even if they have permissions to launch products.
- Distinguish from AWS CloudFormation: Service Catalog focuses on curated, governed self-service products built on templates rather than raw template deployment by engineers.

## 📝 Quick Revision

> AWS Service Catalog provides a governed, self-service catalog of approved AWS infrastructure and application products built from templates. Use it when a central team must standardize and control what other users or accounts can deploy. Access control is managed through IAM and Organizations, and costs are driven by the underlying resources provisioned by launched products rather than the catalog itself.

## 🏷 Keywords

`portfolio` • `product` • `provisioned product` • `constraints` • `self-service` • `governance` • `approved templates` • `versioning` • `central IT` • `internal marketplace` • `CloudFormation-based` • `multi-account control`
