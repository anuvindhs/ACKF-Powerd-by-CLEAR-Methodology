# AWS Marketplace

`AWS Marketplace is a digital catalog for discovering, buying, and deploying third-party software that runs on AWS. It fits into an AWS account as a procurement and deployment entry point rather than a compute or storage service. Customers use it to find software, subscribe, and then launch or integrate the product into their own AWS architecture.`

## 🗂 Resource Category

Business Applications • Management and Governance

## 🧠 Exam Memory Hook

> **Think: Software catalog + subscribe and deploy = AWS Marketplace**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the Marketplace service platform, including the catalog, transaction workflow, and the AWS account and billing integration that supports subscriptions. AWS maintains and patches the underlying infrastructure and the Marketplace service components it operates. AWS does not manage the third-party software itself; that product remains governed by the independent software vendor's operating model and the customer's deployment choices.

**Customer responsibilities:** The customer evaluates offers, subscribes or cancels subscriptions, accepts terms, configures the purchased software, and controls how it is deployed in the AWS account. The customer remains responsible for securing the software configuration, IAM permissions, data, network placement, monitoring, and any resources used to run the product. The customer also manages the software lifecycle tasks that apply to the selected product model, including configuration changes, upgrades, and operational monitoring.

**Patching responsibilities:** AWS patches the AWS Marketplace service platform and the AWS-owned infrastructure that supports the catalog and subscription system. Patching of the software acquired through AWS Marketplace depends on the product and deployment model: the independent software vendor or the customer may provide updates, while the customer is responsible for applying patches to any customer-managed operating system, runtime, libraries, dependencies, containers, or application components that run in their account. If the product is delivered as a managed service, patching of that managed service is handled by the vendor or service operator, not by AWS Marketplace itself.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- Amazon Elastic Compute Cloud
- Amazon VPC
- Amazon CloudWatch
- AWS Billing and Cost Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Buyer"]
    M["AWS Marketplace"]
    I["AWS Identity and Access Management"]
    A["Amazon Elastic Compute Cloud"]
    V["Amazon VPC"]
    C["Amazon CloudWatch"]
    U --> M
    M --> I
    M --> A
    A --> V
    A --> C
```

## 💡 Top 5 Features

- Catalogs third-party software offerings that can be discovered and subscribed to from an AWS account.
- Supports software delivery models such as AMIs, container products, SaaS subscriptions, and related professional listings.
- Centralizes subscription and entitlement management so customers can track approved software purchases.
- Integrates with AWS billing so eligible purchases can appear on the AWS bill and related cost reports.
- Provides a procurement path that lets organisations standardize software selection through AWS accounts.

## ✅ Top 5 Use Cases

- A procurement team wants a controlled way to subscribe to approved security software and deploy it in AWS accounts.
- A platform team needs licensed infrastructure software as an Amazon EC2 image rather than building the environment manually.
- A business unit wants to subscribe to a SaaS product and connect it to AWS resources used by the application.
- A technology team wants to discover analytics tools that can run inside a VPC under company-controlled settings.
- A finance team needs software subscriptions to flow through AWS billing instead of separate vendor purchasing processes.

## 🏗 Architecture Placement

AWS Marketplace sits outside the application data path as a procurement and subscription layer. Users or administrators interact with it to discover software, subscribe, and then deploy the chosen product into services such as Amazon EC2, Amazon EKS, or a SaaS integration, depending on the listing model. It commonly connects to AWS Identity and Access Management for access control and to AWS billing and account governance processes for subscription management.

## 🌍 5 Real-World Examples

- A healthcare organisation uses AWS Marketplace to subscribe to a compliance tool and deploy it into a controlled AWS account for internal teams.
- A retail company purchases a network appliance from AWS Marketplace and launches it in a VPC to inspect traffic for branch connectivity.
- A media team subscribes to a production asset-management application from AWS Marketplace and integrates it with AWS storage and compute resources.
- A financial services team procures security software through AWS Marketplace so subscriptions are tracked through existing AWS billing processes.
- A government project team uses AWS Marketplace to standardize approved software purchases across multiple AWS accounts.

## 🎓 AWS Exam Clues

- The requirement mentions buying or subscribing to third-party software through AWS rather than building the software yourself.
- The question focuses on software procurement, licensing, and deployment options instead of raw compute, storage, or networking.
- The scenario includes software listings such as AMIs, container products, or SaaS subscriptions.
- The key clue is a catalog or marketplace for software selection, not a runtime service that executes applications by itself.
- The architecture involves software purchase and entitlement management plus separate AWS services for deployment and operation.

## 📝 Quick Revision

> AWS Marketplace is a software catalog for finding, subscribing to, and deploying third-party products that run on AWS. Use it when the task is procurement and subscription management rather than building infrastructure from scratch. Remember that access control and software patching depend on the chosen product model, and charges are driven by the listing’s pricing terms and the way the software is deployed or consumed.

## 🏷 Keywords

`third-party software` • `software catalog` • `subscriptions` • `product listings` • `AMI listings` • `container products` • `SaaS subscriptions` • `entitlements` • `procurement` • `billing integration` • `vendor software` • `AWS account`
