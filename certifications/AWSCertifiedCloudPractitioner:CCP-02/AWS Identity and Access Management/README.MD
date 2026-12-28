# AWS Identity and Access Management

`AWS Identity and Access Management (IAM) is a global AWS service that controls who can access which AWS resources and how. It lets you define users, groups, roles, and policies to manage permissions securely across an AWS account. It typically sits at the account level and is used by all other AWS services for authentication and authorization decisions.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Who can do what on which AWS resource = AWS Identity and Access Management"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying IAM service infrastructure, including the physical hardware, networking, and AWS-managed control plane. AWS maintains and patches the IAM service software that evaluates policies, issues temporary credentials, and integrates with other AWS services. AWS is responsible for the durability and availability of the IAM control plane and securely storing IAM configuration data, such as policies and metadata about users, groups, and roles.

**Customer responsibilities:** The customer is responsible for designing and managing IAM identities (users, groups, roles), assigning appropriate permissions through policies, and applying least-privilege access. The customer must secure their root user credentials, manage multi-factor authentication settings, rotate access keys, and remove unused credentials. The customer monitors IAM usage, reviews access patterns and logs, and integrates IAM with their operational processes, governance, and compliance requirements, including periodic permission reviews.

**Patching responsibilities:** AWS patches the physical infrastructure, network, and service software that implement IAM. There is no customer-managed operating system or runtime layer for IAM itself, because IAM is a managed control-plane service. The customer is responsible for keeping their own applications, SDKs, and tools that use IAM credentials up to date, and for updating any embedded credentials or trust policies as their security requirements change. The customer also manages and updates IAM configurations such as policies, roles, and access keys rather than patching the IAM platform itself.

## 🎯 Commonly Used With

- AWS Organizations
- Amazon EC2
- Amazon S3
- AWS CloudTrail
- AWS Lambda

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Admin or Developer"]
    A["AWS Management Console / CLI / SDK"]
    IAM["AWS Identity and Access Management (policies, roles, users)"]
    APP["Application in AWS (EC2, Lambda, etc.)"]
    S3["Amazon S3 bucket"]
    EC2["Amazon EC2 instance"]
    LAMBDA["AWS Lambda function"]

    U --> A
    A --> IAM
    IAM --> APP
    APP --> S3
    APP --> EC2
    APP --> LAMBDA

An administrator or developer uses the console, CLI, or SDK to configure IAM identities and policies, which AWS services use when applications attempt to access resources like S3, EC2, or Lambda.
```

## 💡 Top 5 Features

- Centralized definition of IAM users, groups, and roles to represent people and applications that need access to AWS resources.
- Policy-based access control using JSON documents that specify allowed or denied actions on specific AWS resources under certain conditions.
- Fine-grained permissions that can restrict access down to individual API actions and specific resources, supporting least-privilege designs.
- Support for temporary security credentials through IAM roles so applications and services can access resources without long-term passwords or access keys.
- Integration with many AWS services for resource-based policies so permissions can also be attached directly to resources such as S3 buckets or KMS keys.

## ✅ Top 5 Use Cases

- Granting employees access to the AWS Management Console with only the permissions they need for their job role.
- Allowing an application running on Amazon EC2 to securely read from an Amazon S3 bucket using an IAM role instead of embedded credentials.
- Enforcing separation of duties by creating IAM roles for administrators, developers, and auditors with distinct permissions and access paths.
- Setting up cross-account access so that resources in one AWS account can be accessed securely from another account using IAM roles and trust policies.
- Controlling and auditing automated access for CI/CD pipelines and operational tools that use the AWS CLI or SDK against AWS resources.

## 🏗 Architecture Placement

AWS Identity and Access Management operates at the AWS account level as a global service that underpins access control to nearly all other AWS services. Console users, scripts, and applications authenticate using IAM identities or temporary credentials which are then evaluated when they call service APIs. Other AWS services reference IAM roles and policies when deciding whether to allow specific actions on resources. IAM itself does not run inside a VPC and instead acts as a central control-plane component that all regions and services in the account consult for authorization decisions.

## 🌍 5 Real-World Examples

- A financial services company defines IAM roles for developers that allow read-only access to production logs while restricting any permissions to change production resources, supporting compliance requirements.
- A healthcare provider assigns IAM roles to their data analytics jobs so they can read encrypted data from Amazon S3 without storing long-term credentials on compute instances.
- A retail business configures IAM roles for its customer-facing web application on Amazon EC2 so it can access product images in Amazon S3 while blocking access to other buckets.
- An education technology platform uses IAM with AWS Organizations to set permission boundaries and service control policies, reducing the risk of overly broad permissions across multiple student-facing accounts.
- A telecommunications company integrates IAM roles with its automation tools so maintenance scripts can make controlled changes to network resources without using shared administrator passwords.

## 🎓 AWS Exam Clues

- Scenario mentions controlling who can perform which AWS API actions on which resources within an account, pointing to permission management with IAM policies.
- Requirement to avoid long-term credentials on EC2 instances or Lambda functions and use temporary permissions instead, suggesting IAM roles.
- Question focuses on least-privilege access or separating administrative duties between teams inside the same AWS account, relating to IAM users, groups, and policies.
- Need to set up secure cross-account access between two AWS accounts using trust relationships rather than sharing access keys, indicating IAM roles and policies.
- Scenario contrasts identity-based policies on people or applications with resource-based policies on services like Amazon S3, highlighting IAM as the access control system.

## 📝 Quick Revision

> AWS Identity and Access Management is the core AWS service for defining who can access which AWS resources and under what conditions. Use it to create users, groups, roles, and policies that enforce least-privilege access and support cross-account and application permissions. There are no direct IAM usage charges, but misconfigured permissions can affect the security and operation of billable services that IAM protects.

## 🏷 Keywords

`IAM user` • `IAM group` • `IAM role` • `IAM policy` • `Identity-based policy` • `Resource-based policy` • `Least privilege` • `Temporary credentials` • `Access keys` • `Permission boundaries` • `Cross-account access` • `Global service`
