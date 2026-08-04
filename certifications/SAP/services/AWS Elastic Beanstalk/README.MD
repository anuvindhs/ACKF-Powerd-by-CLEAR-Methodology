# AWS Elastic Beanstalk

`A platform-as-a-service (PaaS) that automates provisioning, deployment, and orchestration of application environments by creating and managing underlying AWS resources. It operates by taking application code and an environment configuration, storing application versions, and orchestrating resources such as Amazon EC2, load balancers, and Auto Scaling to run the application. It typically fits between developer CI/CD processes and the AWS infrastructure layer to reduce manual environment lifecycle tasks.`

## 🗂 Resource Category

Compute • Developer Tools

## 🧠 Exam Memory Hook

> **Think: "Upload application code + managed environment provisioning + minimal infra ops = AWS Elastic Beanstalk"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and maintains the Elastic Beanstalk control plane, APIs, console, and orchestration logic; AWS manages the underlying physical infrastructure and hypervisor and publishes managed platform versions and platform image updates. AWS also maintains service availability of the Elastic Beanstalk control plane and the storage used for application version bundles when those are stored in AWS-managed locations. AWS does not automatically patch customer EC2 guest operating systems created by Elastic Beanstalk without a customer action or configured managed update.

**Customer responsibilities:** The customer configures environment settings, chooses platform versions, deploys application code and dependencies, configures VPC, security groups, IAM roles, instance profiles, scaling and health check settings, and integrates monitoring and logging. The customer secures access to application data, application credentials, and runtime dependencies, monitors environment health and metrics, and implements backup and recovery for application data and databases. When Elastic Beanstalk creates EC2 instances, the customer is responsible for guest OS patching and application-level patching unless they adopt platform version upgrades provided by AWS and apply them to their environment.

**Patching responsibilities:** AWS patches AWS-owned physical infrastructure and the hypervisor. For EC2 instances provisioned by Elastic Beanstalk, the customer is responsible for patching the guest operating system, installed runtimes, packages, libraries, and application code. AWS maintains and publishes updates to Elastic Beanstalk platform versions (managed runtime images) but applying platform upgrades to an environment is controlled by the customer; application libraries, dependencies, and customer-deployed applications must be patched by the customer.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Internet users"]
    R53["Amazon Route 53"]
    ALB["Application Load Balancer"]
    EB["AWS Elastic Beanstalk"]
    EC2["Amazon EC2 (instances)"]
    RDS["Amazon RDS (optional DB)"]
    U --> R53
    R53 --> ALB
    ALB --> EB
    EB --> EC2
    EC2 --> RDS
```

## 💡 Top 5 Features

- Provision and manage application environments that create and configure underlying AWS resources based on platform and environment definitions.
- Support for preconfigured platform stacks and platform versions (language runtimes, web servers, and application containers) that Elastic Beanstalk packages for deployment.
- Application version management that stores deployment bundles and orchestrates deployments to environment instances.
- Integration with load balancers and Auto Scaling to enable environment scaling and traffic distribution when configured.
- Environment health monitoring, event logs, and deployment policies (including rolling and immutable deployment options) to manage updates.

## ✅ Top 5 Use Cases

- Rapidly deploy web applications when teams want a managed environment lifecycle without building bespoke provisioning automation.
- Deploy standard language/runtime stacks (for example Java, .NET, Node.js, Python) using Elastic Beanstalk platform versions to reduce environment setup effort.
- Host web application tiers fronted by an Application Load Balancer with Auto Scaling without manually configuring each underlying resource.
- Run worker tiers that poll queues or process background jobs using the Elastic Beanstalk worker environment type.
- Deploy single-container or multicontainer Docker-based applications using Elastic Beanstalk Docker platforms for simpler container deployments without full orchestration tooling.

## 🏗 Architecture Placement

AWS Elastic Beanstalk sits as an application orchestration layer in a region and is invoked by developers or CI/CD pipelines that upload application versions; it provisionally creates and configures VPC-based resources such as Amazon EC2 instances, load balancers, and Auto Scaling groups, and can connect to services such as Amazon RDS and Amazon S3. It normally receives application bundles (stored in S3) and environment configuration and delegates runtime operations to the underlying compute and networking resources it manages.

## 🎯 Commonly Used With

```
- Amazon EC2
- Amazon S3
- Amazon RDS
- Amazon VPC
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A retail team deploys a customer-facing storefront application using Elastic Beanstalk to speed application rollouts while delegating load balancer and Auto Scaling configuration to the service.
- A healthcare provider deploys a secure patient portal on an Elastic Beanstalk environment inside a VPC to reduce environment lifecycle tasks while integrating with a managed database instance for records.
- An internal fintech dashboard is delivered via Elastic Beanstalk so developers can push application updates through CI/CD without owning detailed EC2 provisioning code.
- A media company runs background media-transcoding workers in an Elastic Beanstalk worker environment to process uploads and manage worker fleet lifecycle.
- An education technology team uses Elastic Beanstalk Docker platform to deploy containerized tutoring applications while retaining direct access to instance logs and environment configuration.

## 🎓 AWS Exam Clues

- Use when developers need managed environment provisioning for applications but may still require SSH access to underlying EC2 instances.
- Choose Elastic Beanstalk when you want a PaaS that orchestrates EC2, load balancers, and Auto Scaling without building custom automation.
- Not ideal when you require full-featured container orchestration (Kubernetes) or advanced custom scheduling; consider dedicated container services in that case.
- Be mindful that platform version upgrades and guest OS patching for EC2 instances are operational considerations the customer must plan for.
- Elastic Beanstalk environments commonly integrate with S3 for application bundles, CloudWatch for logs/metrics, and RDS for persistent relational storage when configured.

## 📝 Quick Revision

> Elastic Beanstalk is a PaaS that automates provisioning and deployment of application environments by orchestrating underlying AWS resources; use it to let developers deploy code with reduced infrastructure tasks. Consider platform version management, guest OS patching for EC2 instances, VPC configuration, and how application data is backed up when planning production use.

## 🏷 Keywords

`platform as a service` • `environment` • `application version` • `platform version` • `worker tier` • `web server tier` • `managed platform` • `configuration templates` • `environment health` • `rolling deployments` • `swap CNAMEs` • `CI/CD integration`
