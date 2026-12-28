# AWS CloudFormation

`AWS CloudFormation is an infrastructure as code service that lets you define AWS resources in template files and deploy them as stacks. It automates creating, updating, and deleting groups of resources in a predictable and repeatable way. It typically sits as a control-plane service that provisions resources across one or more AWS accounts and Regions based on your templates.`

## 🗂 Resource Category

Management and Governance • Developer Tools

## 🧠 Exam Memory Hook

> **Think: "Repeatable AWS environment + template-driven infrastructure as code = AWS CloudFormation"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the CloudFormation control plane, APIs, console, and underlying infrastructure that processes templates and orchestrates resource creation. AWS maintains and patches the service platform that interprets templates, calls other AWS services, tracks stack state, and records events. AWS ensures integration with supported AWS resource types follows the documented behaviour and manages the reliability of the orchestration engine.

**Customer responsibilities:** The customer designs, writes, validates, and maintains CloudFormation templates, including resource definitions, parameters, mappings, and outputs. The customer defines stack configurations such as parameter values, tags, IAM roles used by CloudFormation, and stack policies, and is responsible for change control when updating or deleting stacks. The customer secures access through IAM, reviews and controls what resources the templates create, monitors stack events and failures, and manages drift and lifecycle of the deployed resources.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisors, and the managed CloudFormation service software that parses templates and orchestrates API calls. For the resources that CloudFormation creates, patching responsibility follows each underlying service: for example, AWS patches the Amazon EC2 host infrastructure and managed database engines, while the customer patches EC2 guest operating systems, application runtimes, containers, and application code. CloudFormation itself does not patch deployed resources; it only applies changes defined in updated templates or stack operations initiated by the customer.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- Amazon EC2
- Amazon VPC
- Amazon RDS
- Amazon S3

---

## 🏗 Typical Architecture

```mermaid
flowchart TD
    U["Engineer / DevOps user"]
    T["CloudFormation template (YAML/JSON)"]
    CFN["AWS CloudFormation"]
    IAM["AWS Identity and Access Management (roles/policies)"]
    VPC["Amazon VPC (networking)"]
    EC2["Amazon EC2 (compute)"]
    RDS["Amazon RDS (database)"]
    S3["Amazon S3 (storage)"]
    CW["Amazon CloudWatch (monitoring)"]

    U --> T
    T --> CFN
    CFN --> IAM
    CFN --> VPC
    CFN --> EC2
    CFN --> RDS
    CFN --> S3
    EC2 --> CW
    RDS --> CW
    CFN --> CW
```

## 💡 Top 5 Features

- Template-driven infrastructure as code using JSON or YAML, allowing you to describe AWS resources and their relationships in files that can be version-controlled.
- Stack management that treats a collection of resources as a single unit for create, update, and delete operations, simplifying environment lifecycle management.
- Support for parameters, mappings, conditions, and outputs so templates can be reused across environments such as development, test, and production.
- Change set capability that lets you preview proposed changes to a running stack before applying them, reducing the risk of unexpected impact.
- Drift detection that can identify differences between the stack template configuration and the actual deployed resources to help maintain consistency.

## ✅ Top 5 Use Cases

- Provisioning complete application environments, such as VPCs, subnets, security groups, EC2 instances, and databases, from a single reusable template.
- Standardising infrastructure across multiple accounts and Regions by using the same templates, helping organisations enforce architecture and security patterns.
- Automating deployment of development, test, and production environments so teams can quickly recreate or tear down stacks as needed.
- Capturing infrastructure design in code for compliance, auditing, and change tracking through integration with source control and change management processes.
- Rebuilding or recovering environments in a controlled way if resources are accidentally deleted or corrupted, by redeploying from known-good templates.

## 🏗 Architecture Placement

AWS CloudFormation operates as a control-plane orchestration service that sits above other AWS services and calls their APIs to create, update, or delete resources. Users, CI/CD systems, or automation tools send templates and stack operations to CloudFormation via the console, CLI, or APIs. CloudFormation then interacts with services such as Amazon EC2, Amazon VPC, Amazon RDS, and Amazon S3 to provision and manage resources according to the template. It does not sit in the data path of applications; instead, it manages the lifecycle of the underlying infrastructure those applications run on.

## 🌍 5 Real-World Examples

- A retail company defines its entire web store architecture in CloudFormation so new test environments can be spun up and torn down quickly using the same template as production.
- A financial services organisation uses CloudFormation to standardise VPC, subnet, and security group layouts across multiple AWS accounts managed by different teams.
- A healthcare provider builds CloudFormation templates to provision Amazon RDS databases and associated backup configurations in a consistent, auditable way.
- A media company integrates CloudFormation into its CI/CD pipeline so new microservices automatically deploy required IAM roles, Lambda functions, and API endpoints from templates.
- A government agency uses CloudFormation templates reviewed by security teams to ensure that every new environment follows approved network segmentation and logging configurations.

## 🎓 AWS Exam Clues

- Scenario mentions defining AWS infrastructure in code using JSON or YAML templates that can be version-controlled and reused across accounts.
- Requirement is to create, update, and delete groups of related AWS resources as a single unit called a stack.
- Question highlights the need to preview infrastructure changes before applying them to a running environment using change sets.
- Organisation wants a repeatable, auditable way to provision the same architecture in multiple Regions or accounts without manual console steps.
- Need to detect when manually changed resources no longer match their original infrastructure definition, pointing to drift detection features.

## 📝 Quick Revision

> AWS CloudFormation is the infrastructure as code service that provisions and manages groups of AWS resources using templates and stacks. Use it when you need repeatable, version-controlled environments and centralised management of resource creation and updates. Access is controlled through IAM, and costs are driven mainly by the underlying resources that stacks create rather than by CloudFormation itself.

## 🏷 Keywords

`infrastructure as code` • `template` • `YAML` • `JSON` • `stack` • `change set` • `drift detection` • `parameters` • `outputs` • `stack policy` • `orchestration` • `resource provisioning`
