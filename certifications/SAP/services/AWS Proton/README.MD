# AWS Proton

`AWS Proton is a managed application delivery service that enables platform teams to define and publish standardized environment and service templates for application teams. It operates as a control plane that provisions infrastructure and coordinates deployments using centrally defined templates. It normally fits between platform engineering (who define templates) and application teams or CI/CD pipelines (which request service instances).`

## 🗂 Resource Category

Developer Tools • Management and Governance

## 🧠 Exam Memory Hook

> **Think: Platform team templates + developer CI/CD requests = AWS Proton**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the Proton control plane, service API endpoints, console, service availability of the Proton service itself, and the underlying AWS physical infrastructure that runs Proton; AWS secures and patches the Proton service platform and underlying infrastructure. AWS provides the management functions for template lifecycle APIs and the hosted control plane. AWS does not modify, patch, or operate customers' provisioned resources beyond standard AWS service behaviours.

**Customer responsibilities:** The customer designs, uploads, and maintains environment and service templates, configures IAM permissions and service roles used by Proton, defines the infrastructure and application resources in templates, integrates Proton with their CI/CD pipelines, secures and monitors resources provisioned by Proton, and defines compliance controls within templates. The customer is responsible for monitoring template deployments, logs, application health, and any resources (for example EC2 instances, container images, or databases) created by Proton.

**Patching responsibilities:** AWS patches the physical infrastructure and the Proton control plane service platform. For resources provisioned by Proton, the patching responsibility depends on the resource type: AWS patches managed runtimes (for example serverless managed runtimes) and the AWS-managed service platforms, while the customer patches guest operating systems, installed runtimes, container images, application libraries, and application code where those resources are customer-managed (for example EC2 instances or self-managed Kubernetes nodes). If Proton provisions a managed AWS service, patching of that managed service platform follows the managed service's patching model rather than Proton itself.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    Dev["Developer"]
    Repo["Source repository"]
    Pipeline["CI/CD pipeline"]
    Proton["AWS Proton"]
    Tmpl["Service templates"]
    ECS["Amazon ECS (target)"]
    Dev --> Repo
    Repo --> Pipeline
    Pipeline --> Proton
    Proton --> Tmpl
    Proton --> ECS
```

## 💡 Top 5 Features

- Provides a managed control plane for offering environment and service templates to application teams.
- Separates platform team responsibilities (template authoring) from application team responsibilities (service instantiation).
- Supports template versioning and lifecycle management to enforce standardised provisioning patterns.
- Integrates with external CI/CD pipelines to coordinate build and deployment workflows triggered by template-based deployments.
- Exposes role-based access through IAM to control who can publish templates and who can instantiate services.

## ✅ Top 5 Use Cases

- Platform teams providing self-service, templated environments so application teams can provision compliant stacks without needing direct infra access.
- Standardising microservice deployments by using service templates that create consistent compute and networking configurations.
- Coordinating deployments from developer or CI/CD pipelines to provision resources and trigger application releases using a central control plane.
- Enforcing organization-wide infrastructure patterns and approved resource configurations through centrally managed templates.
- Managing lifecycle operations (create, update, delete) for environment and service instances with visibility for platform and application teams.

## 🏗 Architecture Placement

AWS Proton functions as a control plane and platform layer between platform engineering and application teams; developers or CI/CD pipelines request service instances from Proton, which then provisions resources using infrastructure-as-code templates (for example CloudFormation templates) and coordinates deployments to compute targets. Proton typically operates at the account and region level where the provisioned resources live and relies on IAM for access control. The service connects to CI/CD systems, template storage, and the AWS resources described by templates.

## 🎯 Commonly Used With

```
- AWS CloudFormation
- AWS CodePipeline
- AWS CodeBuild
- Amazon ECS
- AWS Identity and Access Management
```

## 🌍 5 Real-World Examples

- A financial services platform team publishes approved environment templates that provision secure compute and networking for application teams to deploy payment microservices, reducing manual infra configuration.
- A healthcare platform uses Proton templates to provide compliant serverless environments for patient data processors, enabling application teams to deploy without managing infrastructure configuration.
- A retail engineering organisation standardises backend service deployments to Amazon ECS by using Proton service templates to ensure consistent logging, monitoring, and networking across teams.
- A telecommunications operations team offers preconfigured environments for streaming ingestion services through Proton so teams can instantiate services with organisational defaults.
- A government agency platform team centralises template management with Proton to maintain repeatable, auditable infrastructure patterns for citizen-facing applications.

## 🎓 AWS Exam Clues

- Use when a platform team must provide self-service, template-driven provisioning and lifecycle management to many application teams.
- Suitable when you need versioned, centrally managed environment and service templates rather than ad-hoc CloudFormation stacks per team.
- Expect integration points with CI/CD pipelines because Proton coordinates deployments but does not replace external build systems.
- Proton is focused on template and lifecycle control; for low-level, bespoke infrastructure provisioning teams may still use CloudFormation or other IaC directly.
- Ownership split: Proton manages the control plane while customers remain responsible for template contents, provisioned resources, and runtime patching where applicable.

## 📝 Quick Revision

> AWS Proton is a managed control plane for platform teams to publish environment and service templates and for application teams or CI/CD pipelines to instantiate them. Use when you need standardized, versioned provisioning and lifecycle management; plan for template design, CI/CD integration, IAM controls, and responsibility for patching provisioned resources.

## 🏷 Keywords

`Service templates` • `Environment templates` • `Platform team` • `Application team` • `Self-service provisioning` • `Infrastructure as code` • `Template versioning` • `Lifecycle management` • `CI/CD integration` • `Control plane` • `Provisioned resources` • `IAM delegation`
