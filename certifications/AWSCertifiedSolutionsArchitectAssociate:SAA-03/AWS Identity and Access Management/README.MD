# AWS Identity and Access Management

`AWS Identity and Access Management (IAM) is the core AWS service for managing identities and fine-grained permissions to AWS resources. It controls who can access which AWS APIs and under what conditions. It sits at the account level and underpins security for almost every other AWS service.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Who can call which AWS API under which conditions = AWS Identity and Access Management"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying IAM service infrastructure, including physical data centers, networking, storage, and the managed IAM control plane. AWS maintains and patches the hardware, virtualization layers, and IAM service software that stores and evaluates policies. AWS ensures IAM integrates with other AWS services' control planes so that authorization checks are consistently enforced when those services receive API calls.

**Customer responsibilities:** The customer designs their IAM strategy, including accounts, roles, groups, and policies, and defines least-privilege permissions. The customer manages IAM users, roles, access keys, and federated identity configuration, and they are responsible for enabling features such as multi-factor authentication where needed. The customer must regularly review permissions, rotate credentials, monitor IAM activity, and integrate IAM decisions into broader security, compliance, and operations processes.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, storage, and the IAM service software that evaluates policies and performs authorization. There is no customer-managed operating system or runtime layer for the IAM control plane itself. The customer is responsible for patching any applications, SDKs, or tools that use IAM credentials, as well as any identity providers they operate for federation. The customer must also rotate and manage IAM credentials such as access keys and role session tokens according to their security requirements.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon S3
- AWS Organizations
- Amazon VPC
- AWS CloudTrail

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Admin or Application"]
    STS["AWS Security Token Service"]
    IAM["AWS Identity and Access Management (IAM)"]
    S3["Amazon S3 bucket"]
    EC2["Amazon EC2 instance"]
    ORG["AWS Organizations (optional guardrails)"]

    U --> IAM
    IAM --> STS
    STS --> U
    U --> S3
    U --> EC2
    ORG --> IAM

    note right of IAM "Policies attached to users, roles, and groups control which API calls to S3, EC2, and other services are allowed"
```

## 💡 Top 5 Features

- Fine-grained permission policies let you allow or deny specific AWS API actions on specific resources, enabling least-privilege access design.
- IAM roles provide temporary security credentials for AWS services and federated identities, reducing the need for long-lived access keys.
- Policy types such as identity-based policies, resource-based policies, and permissions boundaries let you layer and scope access control for complex organizations.
- Support for external identity federation allows integration with corporate directories or identity providers without creating separate IAM users for each person.
- Service control integration with other AWS services ensures that authorization decisions are consistently enforced when any AWS API request is made using IAM identities or roles.

## ✅ Top 5 Use Cases

- Granting an application running on Amazon EC2 access to a specific Amazon S3 bucket using an instance role instead of embedded credentials.
- Allowing developers read-only access to production resources while granting them broader permissions in non-production accounts via IAM groups and policies.
- Enabling single sign-on from an external identity provider so employees can assume IAM roles for administrative tasks without separate AWS passwords.
- Constraining a delegated admin role in a shared account using permissions boundaries so that it cannot escalate its own privileges or manage restricted resources.
- Designing cross-account access where a role in one account can be assumed from another account to perform tightly scoped operations such as backups or log collection.

## 🏗 Architecture Placement

IAM operates at the AWS account level as the central authorization and identity layer that other services consult when API calls are made. Applications, users, and AWS services obtain permissions by using IAM users, roles, and policies before they call resources such as S3 buckets, EC2 instances, or RDS databases. IAM does not sit inside a VPC; instead it is a global control plane service with policies that reference regional resources. It defines security and access boundaries that become critical failure domains if misconfigured, potentially affecting entire accounts or cross-account access paths.

## 🌍 5 Real-World Examples

- A retail company uses IAM roles for point-of-sale applications so they can upload transaction logs to Amazon S3 without storing long-lived credentials on devices.
- A healthcare provider configures IAM and identity federation so clinicians use existing corporate logins to access patient-reporting dashboards hosted on AWS within strict permission scopes.
- A financial services organization uses IAM roles and tightly scoped policies for automated batch jobs on Amazon EC2 that process trades and write results into managed databases.
- A media streaming platform separates production and test accounts and uses IAM cross-account roles to let operations teams manage both while limiting direct data access.
- A government agency applies IAM policies and permissions boundaries to restrict which resources contractors can manage, supporting compliance controls over privileged access.

## 🎓 AWS Exam Clues

- Scenario requires controlling which AWS APIs can be called on which resources with explicit allow or deny statements, pointing to IAM policies and roles.
- Requirement mentions temporary credentials for workloads on EC2, Lambda, or containers without storing access keys, indicating IAM roles and AWS Security Token Service.
- Question highlights enforcing least privilege, separating duties, or limiting admin delegation within an account, suggesting combinations of IAM policies, roles, and permissions boundaries.
- Design asks to integrate corporate logins or SSO with AWS without separate AWS passwords, which typically involves IAM federation and assuming roles.
- Prompt discusses cross-account access where a role in one account is assumed from another to perform specific actions on shared resources, pointing to IAM role trust policies.

## 📝 Quick Revision

> AWS Identity and Access Management controls who can access which AWS resources and under what conditions using users, roles, and policies. Use it to implement least-privilege access, temporary credentials, and cross-account permissions across nearly all AWS services. Design carefully because misconfigurations can impact entire accounts, and remember that AWS runs the IAM platform while you own identities, policies, and credential hygiene.

## 🏷 Keywords

`IAM user` • `IAM role` • `Identity-based policy` • `Resource-based policy` • `Permissions boundary` • `Temporary credentials` • `AWS STS` • `Federation` • `Least privilege` • `Inline policy` • `Managed policy` • `Trust policy`
