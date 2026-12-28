# AWS Command Line Interface

`A unified command-line tool that sends authenticated AWS API calls to manage and automate AWS resources. It operates locally or in automation environments using configured credentials and profiles to invoke service APIs. It fits as a client and automation tool used by engineers, CI/CD systems, and scripts to control AWS services.`

## 🗂 Resource Category

Developer Tools • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Scriptable API access from terminals and CI/CD to manage AWS resources = AWS Command Line Interface"**

---

## 📖 Ownership

**Classification:** User Managed Service

**AWS responsibilities:** AWS operates and secures the AWS service endpoints, control plane, and backend infrastructure that the CLI invokes, and maintains and patches those managed service platforms and physical infrastructure.

**Customer responsibilities:** The customer installs, configures, updates, and patches the CLI client and its runtime on their hosts; manages credentials, IAM policies, role assumptions, and local security controls; writes and maintains scripts and automation that use the CLI; and monitors CLI usage and audit logs.

**Patching responsibilities:** AWS patches physical infrastructure and the managed service platforms that provide AWS APIs. The customer patches the host operating system, the CLI executable, any language runtimes the CLI depends on, application libraries and dependencies, and customer-deployed scripts or automation that use the CLI; hypervisor patching is not applicable to the CLI itself.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Operator or CI/CD"]
    CLI["AWS Command Line Interface"]
    IAM["AWS Identity and Access Management"]
    S3["Amazon S3"]
    EC2["Amazon EC2"]
    CW["Amazon CloudWatch"]
    U --> CLI
    CLI --> IAM
    CLI --> S3
    CLI --> EC2
    CLI --> CW
```

## 💡 Top 5 Features

- Unified command set to invoke AWS service APIs from terminals, scripts, and automation.
- Support for named profiles, multiple credential sources, and cross-account role assumption.
- Multiple output formats (JSON, table, text) and parsing-friendly input/output for scripting.
- Service-specific high-level utilities such as S3 transfer commands and CloudFormation helpers.
- Designed for interactive use and automation in CI/CD, with pagination and configurable behaviour for scripting.

## ✅ Top 5 Use Cases

- Automating infrastructure provisioning and updates in CI/CD pipelines by invoking CloudFormation or direct service APIs.
- Performing ad-hoc operational tasks such as starting/stopping instances, describing resources, and collecting logs.
- Bulk data transfer and synchronization to Amazon S3 using high-level transfer commands.
- Bootstrapping and configuration tasks on instances or containers by running CLI commands from user-data or init scripts.
- Cross-account administrative workflows using assumed roles and named profiles for auditing or management.

## 🏗 Architecture Placement

The AWS CLI runs on developer workstations, build servers, bastion hosts, or automation runners and sends authenticated API requests to AWS service endpoints; it obtains credentials from configured profiles, environment variables, or the SDK credential chain and typically interacts directly with service APIs such as Amazon S3, Amazon EC2, and AWS CloudFormation. Depending on the target service, requests are handled by regional or global endpoints. It is a client-side tool that invokes and automates AWS services rather than hosting them.

## 🎯 Commonly Used With

```
- Amazon EC2
- Amazon S3
- AWS Identity and Access Management
- AWS CloudFormation
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A fintech DevOps team uses the CLI in a CI pipeline to deploy CloudFormation stacks for repeatable environment provisioning.
- A healthcare operations engineer runs CLI commands to export CloudWatch logs and copy them to S3 for offline analysis.
- An e-commerce build agent uses the CLI to update Lambda functions and push container image metadata during releases.
- A media processing job uses CLI S3 sync in batch tasks to move large media files to Amazon S3 for archival storage.
- A government IT team runs CLI scripts with assumed roles to collect inventory and configuration across multiple accounts.

## 🎓 AWS Exam Clues

- Use when scriptable, repeatable AWS API calls from terminals or CI/CD are required instead of the web console.
- Requires secure credential management; prefer IAM roles or temporary credentials for automation over long-lived keys.
- Prefer CLI for ad-hoc and scripting tasks; use an SDK when embedding AWS calls inside application code for richer control.
- CLI sends requests to service APIs so behavior such as regional versus global endpoints depends on the target service.
- Design scripts to be idempotent and include error handling because CLI sequences can produce partial changes across resources.

## 📝 Quick Revision

> The AWS CLI is a client tool for invoking AWS APIs from terminals, automation, and CI/CD to manage resources. Use it for scripted provisioning and operational tasks; ensure secure credential handling, keep the CLI and host OS patched, and implement idempotent, well‑handled automation.

## 🏷 Keywords

`aws configure` • `named profile` • `credential chain` • `assume-role` • `S3 sync` • `CloudFormation deploy` • `JSON output` • `pagination` • `retry mode` • `exit codes` • `SSO` • `CI/CD automation`
