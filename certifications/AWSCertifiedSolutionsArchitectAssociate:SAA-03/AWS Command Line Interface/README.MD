# AWS Command Line Interface

`AWS Command Line Interface (AWS CLI) is a unified tool to manage AWS services from a terminal or command prompt using commands instead of the console. It calls AWS service APIs over HTTPS using your IAM credentials and configuration. It is typically used from developer machines, CI/CD systems, and operations hosts to script and automate AWS management tasks.`

## 🗂 Resource Category

Developer Tools • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Scriptable AWS API access from your terminal = AWS Command Line Interface"**

---

## 📖 Ownership

**Classification:** User Managed Service

**AWS responsibilities:** AWS designs, develops, and maintains the AWS CLI software, publishes installers and container images, and operates the AWS service APIs that the CLI calls. AWS secures and patches the AWS-managed infrastructure behind those APIs, including physical hosts, networking, and AWS service control planes. AWS maintains the authentication and authorization systems such as AWS Identity and Access Management that the CLI integrates with for request signing and access control.

**Customer responsibilities:** The customer installs, configures, and updates the AWS CLI on their own devices, servers, and CI/CD runners, including version management and retirement of outdated versions. The customer is responsible for securing IAM users, roles, and access keys used by the CLI, including credential rotation, least-privilege permissions, and local key protection. The customer must design scripts, automation, and operational procedures that use the CLI safely, including logging, change control, and monitoring of actions performed through CLI commands.

**Patching responsibilities:** AWS patches the AWS CLI source code repository and publishes new versions, and patches the AWS infrastructure and service APIs that the CLI invokes. The customer is responsible for upgrading installed AWS CLI binaries on their machines or images, and for patching the underlying operating systems, shells, and automation tools that host the CLI. The customer also maintains and patches any scripts or applications that wrap the CLI, including their dependencies and libraries; there is no separate managed runtime layer for the CLI beyond what the customer operates.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS CloudFormation
- AWS Systems Manager
- AWS CloudTrail
- AWS CodePipeline

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DEV["Developer workstation"]
    CI["CI/CD runner"]
    CLI["AWS Command Line Interface"]
    IAM["AWS Identity and Access Management (credentials)"]
    API["AWS service APIs"]
    CFN["AWS CloudFormation (stacks)"]

    DEV --> CLI
    CI --> CLI
    CLI --> IAM
    CLI --> API
    API --> CFN
```

## 💡 Top 5 Features

- Provides a consistent command-line interface that maps to AWS service APIs, enabling scripted and repeatable infrastructure and operations tasks.
- Supports configuration profiles and credential sources so different accounts and roles can be targeted safely from the same environment.
- Integrates with AWS Identity and Access Management for request signing and authorization, enforcing least-privilege access when policies are designed correctly.
- Supports pagination, filtering, and structured JSON input and output, which helps automate bulk operations and integrate with other command-line tools.
- Includes higher-level features such as waiters for resource state changes that reduce the need to manually poll AWS APIs in scripts.

## ✅ Top 5 Use Cases

- Automating infrastructure provisioning in CI/CD pipelines where build runners call the AWS CLI to deploy or update AWS CloudFormation stacks.
- Running ad-hoc operational commands from an engineer's workstation to investigate resources, adjust configuration, or trigger maintenance tasks with auditability via AWS CloudTrail.
- Bulk-managing resources such as tagging, snapshot creation, or cleanup by scripting repeated CLI operations with loops and filters.
- Bootstrapping new environments by executing scripted sequences of AWS CLI commands that consistently apply security, networking, and logging baselines.
- Integrating with existing automation frameworks or configuration management tools that shell out to the AWS CLI instead of directly embedding SDK logic.

## 🏗 Architecture Placement

AWS Command Line Interface runs on customer-controlled hosts such as laptops, bastion servers, automation hosts, or CI/CD runners and communicates with AWS over the public AWS service endpoints or private endpoints when configured. It does not sit inside a VPC or region as a managed service; instead, it is a client that invokes regional or global AWS APIs. IAM credentials, configuration profiles, and network routing determine which accounts, roles, and regions it operates against. Its actions are recorded at the AWS account level through services such as AWS CloudTrail when properly configured.

## 🌍 5 Real-World Examples

- A financial services operations team uses AWS Command Line Interface on a hardened bastion host to rotate IAM access keys and apply standardized tags across Amazon EC2 instances.
- A healthcare analytics group integrates AWS Command Line Interface into their CI pipeline to deploy AWS CloudFormation templates that define compliant data-processing environments.
- A retail company uses AWS Command Line Interface scripts to snapshot and copy production Amazon RDS backups to a separate account for testing under controlled conditions.
- A telecommunications provider runs scheduled jobs using AWS Command Line Interface to adjust Auto Scaling group settings before and after expected peak traffic periods.
- An education platform's engineering team uses AWS Command Line Interface to quickly inspect and modify Amazon S3 bucket policies during incident response with all actions logged through AWS CloudTrail.

## 🎓 AWS Exam Clues

- Requirement to automate AWS operations from scripts or CI/CD pipelines using the same permissions model as the console often points to AWS Command Line Interface.
- Scenarios mentioning multiple named profiles, credential sources, or switching between accounts and roles from one environment align with AWS Command Line Interface capabilities.
- When the question highlights that all actions must be auditable at the API level and triggered from a terminal or automation host, AWS Command Line Interface is a likely tool.
- If a workload constraint mentions no custom code or SDK but still needs programmatic control of AWS, using AWS Command Line Interface is a natural fit.
- When distinguishing between AWS Software Development Kits and a generic shell-based tool for operators, the presence of shell scripts and terminals suggests AWS Command Line Interface.

## 📝 Quick Revision

> AWS Command Line Interface is a user-installed tool that calls AWS APIs from terminals and automation systems using IAM-based authentication. Use it when you need scriptable, repeatable, and auditable control of AWS without writing full applications against an SDK. Design considerations include how you manage and secure IAM credentials and how you control change scope and blast radius when running powerful commands.

## 🏷 Keywords

`Command-line tool` • `aws configure` • `Profiles` • `IAM credentials` • `API calls` • `Automation scripts` • `CI/CD integration` • `JSON output` • `Waiters` • `Cross-account access` • `Bastion operations` • `CloudTrail auditing`
