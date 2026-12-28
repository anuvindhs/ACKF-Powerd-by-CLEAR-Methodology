# AWS IAM Identity Center

`AWS IAM Identity Center is a managed service for centralized workforce access to multiple AWS accounts and cloud applications using single sign-on. It connects your existing identity source or its own built-in directory to AWS account roles and supported applications. It typically sits at the organization level to control who can sign in to which AWS accounts and applications with one set of credentials.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Workforce single sign-on to multiple AWS accounts and apps = AWS IAM Identity Center"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the IAM Identity Center service infrastructure, including the control plane, authentication endpoints, and underlying compute, storage, and networking. AWS manages the service software, replication, high availability of the service endpoints, and integration plumbing with AWS Organizations and other AWS services. AWS also maintains service-level logging hooks so that activity can be sent to services such as AWS CloudTrail when configured by the customer.

**Customer responsibilities:** The customer configures users and groups (either in the built-in identity store or via an external identity provider), permission sets, assignments to AWS accounts, and application access. The customer designs and enforces access policies, separation of duties, and governance processes, including approvals and reviews. The customer is responsible for monitoring access activity, responding to security findings, integrating with existing identity lifecycle tools, and managing credentials and security policies in any external identity provider that is connected.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and hypervisor layers that run IAM Identity Center, along with the managed service software and runtime components. The customer does not manage any operating systems or runtimes for the service itself. The customer remains responsible for patching and maintaining any external identity provider, user devices, corporate directories, and any custom applications that trust or integrate with IAM Identity Center. If customers deploy additional components (such as custom provisioning tools or automation using AWS Lambda or AWS Systems Manager), they are responsible for patching and maintaining those components and their application dependencies.

## 🎯 Commonly Used With

- AWS Organizations
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS CloudTrail
- Amazon Cognito

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Workforce user"]
    IdP["Corporate IdP (e.g., external SAML/OIDC)"]
    SSO["AWS IAM Identity Center"]
    ORG["AWS Organizations"]
    ACC1["AWS account A (roles)"]
    ACC2["AWS account B (roles)"]
    APP["Cloud application (SAML/OIDC)"]

    U --> IdP
    IdP --> SSO
    SSO --> ORG
    SSO --> ACC1
    SSO --> ACC2
    SSO --> APP
```

## 💡 Top 5 Features

- Centralized single sign-on for workforce users to multiple AWS accounts without separate IAM user credentials in each account.
- Integration with external identity providers so organizations can use existing corporate identities for AWS access.
- Permission sets that allow defining reusable access policies which IAM Identity Center maps to roles in member AWS accounts.
- Centralized access assignments across AWS Organizations accounts, reducing manual configuration in individual accounts.
- Built-in support to connect users to certain cloud and SaaS applications using standards such as SAML, when configured.

## ✅ Top 5 Use Cases

- Providing employees with one portal and one login to access multiple AWS accounts with different permission levels based on their role.
- Replacing separate IAM users in each AWS account by assigning centralized access through permission sets in a multi-account environment.
- Integrating AWS access with an existing corporate directory so that onboarding and offboarding of staff automatically changes AWS access when identities change.
- Giving contractors time-bound access to specific AWS accounts and roles without having to manage long-lived IAM user credentials in each account.
- Providing central control and visibility over which users can access which AWS accounts and selected cloud applications for audit and compliance purposes.

## 🏗 Architecture Placement

AWS IAM Identity Center typically operates at the organization and account level, sitting between the identity source (built-in store or external IdP) and AWS accounts or applications. Workforce users authenticate with the identity source, which then interacts with IAM Identity Center to obtain access to assigned AWS accounts and applications. IAM Identity Center maps users and groups to permission sets and roles in member accounts, so it primarily connects to AWS Organizations and AWS Identity and Access Management. It does not sit inside a VPC; instead, it is accessed over the internet or private connectivity as part of a sign-in flow.

## 🌍 5 Real-World Examples

- A financial services company uses IAM Identity Center to give developers and auditors different access levels across dozens of AWS accounts while keeping all identities in its corporate directory.
- A healthcare provider connects its existing single sign-on system to IAM Identity Center so clinicians can access analytics accounts without separate AWS passwords, supporting compliance audits.
- A retail business migrates to a multi-account AWS setup and uses IAM Identity Center permission sets to standardize admin, read-only, and application-operator roles across all accounts.
- A telecommunications operator uses IAM Identity Center to centrally control temporary access for external consultants to specific AWS project accounts and then revoke it when engagements end.
- A technology startup adopts IAM Identity Center so employees can use their corporate login to reach AWS accounts and selected SaaS tools from a single access portal, simplifying onboarding.

## 🎓 AWS Exam Clues

- Scenario mentions workforce single sign-on to multiple AWS accounts and applications from one place, often with a web portal for users.
- Requirement states that existing corporate identities from an external SAML or OIDC provider must be used to access AWS accounts without creating IAM users in each account.
- Question highlights centralized management of access across an AWS Organizations multi-account structure using reusable permission sets.
- Scenario emphasizes onboarding and offboarding employees or contractors with consistent access across multiple AWS accounts through group-based assignments.
- Requirement calls for a workforce-focused sign-in service to AWS and SaaS applications, which is distinct from customer or application-facing authentication handled by Amazon Cognito.

## 📝 Quick Revision

> AWS IAM Identity Center is a managed workforce single sign-on service for centrally controlling user access to multiple AWS accounts and some applications. Use it when you need organization-wide access control based on existing identities and reusable permission sets instead of separate IAM users in each account. Focus for the exam on centralized access management, integration with corporate identity providers, and its role in multi-account governance.

## 🏷 Keywords

`workforce SSO` • `permission sets` • `AWS Organizations integration` • `centralized access management` • `external identity provider` • `SAML integration` • `OIDC integration` • `account assignments` • `access portal` • `group-based access` • `role mapping` • `multi-account governance`
