# AWS Command Line Interface

`AWS Command Line Interface (AWS CLI) is a unified tool to manage AWS services from a terminal or command prompt using commands instead of the AWS Management Console. It sends authenticated API requests to AWS on your behalf based on your configuration. It is typically installed on developer machines, build servers, or automation hosts to script and automate AWS operations.`

## 🗂 Resource Category

Management and Governance • Developer Tools

## 🧠 Exam Memory Hook

> **Think: "Scripted AWS control from terminal using commands = AWS Command Line Interface"**

---

## 📖 Ownership

**Classification:** User Managed Service

**AWS responsibilities:** AWS provides and maintains the AWS CLI software packages, documentation, and underlying AWS service APIs the CLI calls. AWS operates and secures the AWS endpoints that receive CLI requests and processes those API calls within each AWS service. AWS manages authentication and authorization evaluation through AWS Identity and Access Management when the CLI sends signed requests.

**Customer responsibilities:** The customer installs, configures, and upgrades the AWS CLI on their own devices or servers and controls who can access those environments. The customer manages credentials, IAM users, roles, and policies used by the CLI, including protecting access keys or configuring role-based access such as AWS IAM Identity Center. The customer designs and maintains scripts and automation that use the CLI, monitors their impact, and ensures that commands are appropriate, auditable, and compliant with internal policies.

**Patching responsibilities:** AWS maintains and patches the AWS CLI project itself, publishing new versions and security updates, and operates the AWS service endpoints and APIs that the CLI uses. The customer is responsible for updating the installed CLI version on their machines, patching the operating systems where the CLI runs, and maintaining any runtime environments (such as Python when using certain distributions). The customer also maintains and updates any scripts, tooling, or integrations built around the CLI to keep them compatible and secure.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS CloudFormation
- AWS CloudTrail
- Amazon S3
- AWS CloudShell

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Engineer or script"]
    T["Local machine or CI server"]
    C["AWS Command Line Interface"]
    I["AWS Identity and Access Management (IAM)"]
    S3["Amazon S3"]
    CFN["AWS CloudFormation"]
    CT["AWS CloudTrail"]

    U --> T
    T --> C
    C --> I
    C --> S3
    C --> CFN
    C --> CT
```

## 💡 Top 5 Features

- Provides a single unified command-line tool to interact with many AWS services using consistent syntax and options.
- Supports configuration profiles so users can switch between different AWS accounts or roles from the same machine.
- Signs requests using AWS credentials so commands are authorized through IAM permissions instead of storing passwords in scripts.
- Enables scripting and automation of AWS operations by combining commands with shell scripts or other automation tools.
- Supports output formatting options such as JSON or text, which can be piped into other tools for further processing.

## ✅ Top 5 Use Cases

- Automating infrastructure creation and updates by running deployment scripts that call AWS services through the CLI.
- Quickly inspecting or modifying AWS resources from a terminal without logging in to the AWS Management Console.
- Integrating AWS operations into CI/CD pipelines where build servers call the CLI to deploy applications or infrastructure changes.
- Bulk uploading, downloading, or managing objects in Amazon S3 using scripted CLI commands.
- Rotating or managing IAM resources, such as creating users or updating policies, as part of security operations workflows.

## 🏗 Architecture Placement

The AWS Command Line Interface typically runs outside AWS on laptops, servers, or automation environments and communicates with AWS service endpoints over the internet or a network connection. Users or automation tools issue commands to the CLI, which signs and sends API requests to AWS using configured credentials and profiles. Those requests are then processed by the relevant AWS services in one or more Regions, with access controlled by IAM policies. Logging and auditing of these calls can be captured by services such as AWS CloudTrail.

## 🌍 5 Real-World Examples

- A retail company’s DevOps team uses the AWS CLI from a build server to deploy CloudFormation stacks that define their web store infrastructure.
- A financial services analyst uses the AWS CLI on a secure workstation to export Amazon S3 inventory data for cost and usage analysis.
- A media company automates rotation of access keys and updates to IAM policies by running scheduled CLI scripts on a hardened management server.
- A university IT department uses the CLI to quickly create and tear down EC2 instances for short-lived training environments.
- A healthcare organization runs backup scripts that use the AWS CLI to copy important configuration files and logs into encrypted S3 buckets.

## 🎓 AWS Exam Clues

- The scenario mentions running AWS operations from a terminal, shell, or command prompt instead of using the AWS Management Console.
- There is a requirement to script or automate AWS tasks using simple commands integrated with existing tools like shell scripts or CI servers.
- The question highlights switching between multiple AWS accounts or roles from one machine using configuration profiles.
- The scenario involves developers or administrators needing direct, low-level access to AWS APIs without writing full application code.
- The requirement is to interact with AWS programmatically but with minimal coding, often contrasted with SDKs or the web console.

## 📝 Quick Revision

> AWS Command Line Interface is a local tool that sends authenticated API requests to AWS services using commands instead of the web console. Use it when you need scripted, repeatable control of AWS from terminals, automation servers, or CI/CD systems. Access is governed by IAM permissions, and costs are driven by the underlying AWS service calls and resources you create or modify, not by using the CLI itself.

## 🏷 Keywords

`command-line tool` • `API calls` • `profiles` • `access keys` • `IAM permissions` • `scripting` • `automation` • `terminal` • `local installation` • `CI/CD integration` • `JSON output` • `management interface`
