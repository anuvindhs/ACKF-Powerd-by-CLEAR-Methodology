# AWS CloudFormation

`AWS CloudFormation is an infrastructure as code service that lets you model and provision AWS resources using templates. It creates, updates, and deletes stacks of resources in a predictable, automated way. It typically sits as a control-plane tool used by engineers and CI/CD systems to manage AWS environments consistently across accounts and Regions.`

## 🗂 Resource Category

Management and Governance • Developer Tools

## 🧠 Exam Memory Hook

> **Think: "Repeatable, versioned AWS infrastructure from templates = AWS CloudFormation"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, and patches the CloudFormation service control plane, including the APIs, template processing engine, stack state tracking, and integration with supported AWS resource types. AWS maintains the underlying infrastructure, networking, and service runtimes that execute stack operations and communicate with other AWS services. AWS also maintains documentation, resource type schemas, and service limits for CloudFormation itself.

**Customer responsibilities:** The customer designs and writes CloudFormation templates, defines resources and parameters, and validates that the architecture is secure, resilient, and cost-appropriate. The customer configures IAM roles and permissions used by CloudFormation, controls which stacks are deployed to which accounts and Regions, and monitors stack events and drift. The customer must secure data stored in templates (for example, by using parameters and secrets services), manage change control, and clean up or update stacks when requirements change.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and managed service software that runs CloudFormation, including its APIs and orchestration engine. The customer remains responsible for patching any provisioned resources that require guest OS or application updates, such as Amazon EC2 instances, Amazon RDS databases, or self-managed software deployed through stacks. AWS is responsible for patching managed service platforms (for example, the RDS control plane), while the customer manages configuration, data, and application-level libraries deployed via CloudFormation templates.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS Lambda
- Amazon EC2
- AWS CodePipeline
- AWS Systems Manager

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DEV["Developer / CI-CD system"]
    REPO["Template repository (e.g., version control)"]
    CFN["AWS CloudFormation"]
    IAM["IAM role for CloudFormation"]
    VPC["Amazon VPC"]
    EC2["Amazon EC2"]
    RDS["Amazon RDS"]
    S3["Amazon S3"]

    DEV --> REPO
    DEV --> CFN
    REPO --> CFN
    CFN --> IAM
    CFN --> VPC
    CFN --> EC2
    CFN --> RDS
    CFN --> S3

    note1["Templates describe desired resources; CloudFormation orchestrates create/update/delete operations as a stack using the IAM role."]
    DEV --- note1
```

## 💡 Top 5 Features

- Declarative templates let you describe desired AWS resources and their configuration so CloudFormation can create them in a consistent, repeatable way.
- Stack management groups related resources so you can create, update, or delete them together, simplifying lifecycle and rollback for entire environments.
- Change sets provide a preview of proposed stack changes, helping you assess impact and risk before applying updates in production.
- Integration with many AWS resource types allows CloudFormation to orchestrate dependencies, such as creating networking before compute and databases.
- Drift detection can identify when resources differ from the template configuration, supporting governance and compliance for infrastructure as code.

## ✅ Top 5 Use Cases

- Provisioning complete application environments, such as VPCs, subnets, security groups, compute, and databases, to support consistent dev, test, and production stacks.
- Implementing repeatable, version-controlled deployments driven by CI/CD pipelines that create or update CloudFormation stacks on each release.
- Enforcing standardized infrastructure patterns across accounts and Regions by distributing approved templates to teams for common architectures.
- Managing complex multi-tier applications where dependencies between networking, compute, storage, and IAM must be orchestrated reliably.
- Rebuilding or cloning environments quickly for disaster recovery or testing by reusing the same templates in a different account or Region.

## 🏗 Architecture Placement

AWS CloudFormation operates at the account and Regional control-plane level as an orchestration service that calls other AWS APIs on your behalf. Engineers, CI/CD tools, or automated workflows submit templates to CloudFormation, which then provisions or updates resources such as VPCs, EC2 instances, RDS databases, and S3 buckets. It typically integrates with IAM roles that define what it is allowed to create or modify, and it emits events that can be viewed or integrated into monitoring workflows. Failure boundaries often align with stack operations, IAM permissions, and the availability of downstream AWS services that CloudFormation is orchestrating.

## 🌍 5 Real-World Examples

- A retail company defines its entire ecommerce environment, including VPC, load balancers, EC2 instances, and databases, in CloudFormation so new Regions can be deployed consistently.
- A financial services team uses CloudFormation templates in a CI/CD pipeline to roll out versioned infrastructure changes with change sets reviewed before production updates.
- A healthcare provider standardizes VPC and security configurations across multiple accounts by distributing approved CloudFormation templates to all project teams.
- A media company recreates a staging environment on demand using CloudFormation, allowing short-lived test environments that match production without manual setup.
- A government agency uses CloudFormation drift detection and stack policies to help ensure critical networking and logging resources remain aligned with approved configurations.

## 🎓 AWS Exam Clues

- Scenario mentions infrastructure as code, repeatable environment creation, and managing AWS resources declaratively using templates, indicating AWS CloudFormation.
- Requirement to preview the impact of infrastructure changes before applying them to a production stack points toward CloudFormation change sets.
- Need to manage a group of resources as a single unit, including rollback on failure of part of the deployment, suggests using CloudFormation stacks.
- Question highlights detecting configuration drift between deployed resources and the original infrastructure definitions, which is a CloudFormation drift detection capability.
- Design requires CI/CD integration deploying infrastructure changes alongside application code, with AWS-native orchestration of AWS resources, favoring CloudFormation over manual scripting.

## 📝 Quick Revision

> AWS CloudFormation is an infrastructure as code service that models and manages AWS resources as versionable templates and stacks. Use it when you need consistent, automated provisioning, controlled change management, and integration with CI/CD. Consider stack boundaries, IAM permissions for the execution role, and the blast radius of stack updates or deletions when designing for resilience and governance.

## 🏷 Keywords

`infrastructure as code` • `template` • `stack` • `change set` • `drift detection` • `stack policy` • `parameters` • `mappings` • `outputs` • `nested stacks` • `stack events` • `execution role`
