# AWS IAM Identity Center

`AWS IAM Identity Center is a managed service that centrally manages workforce access to multiple AWS accounts and integrated applications. It provides single sign-on, permissions management, and identity federation from external identity providers. It typically sits at the organization or account level as the access hub for users, groups, and permissions to AWS resources and compatible applications.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Central SSO + account and app access management for your workforce = AWS IAM Identity Center"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the IAM Identity Center control plane, including the underlying infrastructure, service software, and global endpoints where applicable. AWS manages availability, scaling, and patching of the Identity Center service components that handle authentication, federation, session management, and permission set orchestration. AWS also maintains integrations with supported AWS services and provides APIs and consoles for configuration and auditing.

**Customer responsibilities:** The customer designs and configures users, groups, and assignments either directly in IAM Identity Center or via an external identity provider. The customer defines permission sets, maps them to AWS accounts and applications, and implements least-privilege policies. The customer integrates enterprise directories where desired, configures authentication policies such as multi-factor authentication, and monitors access activity using logs and events. The customer remains responsible for governing who gets access to which accounts and applications, and for reviewing and revoking access when required.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, storage, and the managed IAM Identity Center service platform, including its operating systems, runtimes, and service-side libraries. There is no customer-managed guest operating system within the IAM Identity Center control plane. The customer patches and maintains any external identity providers, directory services, and applications that are integrated with Identity Center, as well as any client-side software such as custom access portals. IAM Identity Center itself does not host customer application code, so application patching applies to downstream workloads that users access rather than to the service itself.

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
    IDP["External IdP or IAM Identity Center directory"]
    SSO["AWS IAM Identity Center"]
    ORG["AWS Organizations"]
    ACC1["Member account A"]
    ACC2["Member account B"]
    APP["SaaS or custom app (SAML/OIDC)"]
    IAM1["IAM roles and policies (account A)"]
    IAM2["IAM roles and policies (account B)"]

    U --> IDP
    IDP --> SSO
    SSO --> ORG
    SSO --> ACC1
    SSO --> ACC2
    SSO --> APP
    ACC1 --> IAM1
    ACC2 --> IAM2

    note right of SSO["IAM Identity Center issues federated sessions and maps users to permission sets in target AWS accounts and applications."]
```

## 💡 Top 5 Features

- Centralized single sign-on that lets a user authenticate once and access multiple AWS accounts and integrated applications, reducing credential sprawl.
- Integration with AWS Organizations to assign permission sets across multiple member accounts from a single central place, simplifying multi-account governance.
- Support for external identity providers using standards-based federation so enterprises can reuse existing corporate directories and authentication policies.
- Permission sets that bundle IAM policies and session settings, enabling consistent, least-privilege access definitions across accounts for different roles and job functions.
- Built-in activity visibility through integration with AWS logging and monitoring services so access events can be audited and analyzed for security and compliance.

## ✅ Top 5 Use Cases

- Providing employees with one portal to access multiple AWS accounts while enforcing centrally defined permission sets to meet least-privilege and governance requirements.
- Onboarding new teams to a multi-account landing zone by assigning them group-based access to development, test, and production accounts with different permission levels.
- Integrating with an enterprise identity provider so that leaving employees lose AWS access automatically when disabled in the corporate directory, supporting strict offboarding controls.
- Separating duties between operations, security, and development teams by mapping each group to distinct permission sets and account scopes, supporting compliance requirements.
- Granting secure web-based access to AWS Management Console and compatible SaaS applications without requiring users to manage long-lived IAM user credentials.

## 🏗 Architecture Placement

AWS IAM Identity Center typically sits at the organization or account level as the workforce access control layer in front of AWS accounts and supported applications. Users authenticate through Identity Center or an external identity provider, and Identity Center then issues federated access to AWS accounts using permission sets mapped to IAM roles. It integrates closely with AWS Organizations, IAM, and logging services to connect identity, authorization, and auditing. It does not run inside a VPC but coordinates access to resources that may reside in multiple regions and accounts.

## 🌍 5 Real-World Examples

- A financial services organization uses IAM Identity Center with an external identity provider so traders and analysts sign in once and receive time-bound access to specific AWS accounts, supporting access reviews.
- A healthcare provider uses IAM Identity Center permission sets to distinguish read-only, support, and administrator access across production and non-production accounts, improving separation of duties.
- A retail company links IAM Identity Center to its corporate directory so store managers and analysts gain console and CLI access to analytics accounts with predefined data access boundaries.
- A telecommunications provider uses IAM Identity Center and AWS Organizations to onboard new project teams quickly by assigning them to groups that already map to standardized multi-account permission sets.
- A technology startup uses IAM Identity Center as its main workforce access hub so engineers can obtain short-lived federated credentials for CLI and SDK use instead of static IAM user keys.

## 🎓 AWS Exam Clues

- Scenario mentions workforce single sign-on to multiple AWS accounts and applications with central management, pointing toward IAM Identity Center rather than Amazon Cognito.
- Requirement to integrate existing enterprise directory or SAML-based identity provider for AWS console and CLI access often indicates IAM Identity Center.
- Need to assign standardized permission sets across many member accounts in an AWS Organizations hierarchy suggests IAM Identity Center over manually managed cross-account IAM roles.
- Request to remove IAM users and move to centrally managed, short-lived federated access for employees maps well to IAM Identity Center in multi-account environments.
- Question contrasting application end-user authentication versus employee access, where workforce access to AWS resources should lead you to IAM Identity Center instead of Amazon Cognito.

## 📝 Quick Revision

> AWS IAM Identity Center is the central service for workforce single sign-on and permission management across AWS accounts and supported applications. Use it when you need to integrate corporate identities, enforce least-privilege via permission sets, and simplify multi-account access. Consider dependencies on AWS Organizations for broad account coverage and ensure access logs are integrated with your monitoring stack for audit requirements.

## 🏷 Keywords

`workforce SSO` • `permission sets` • `federated access` • `external identity provider` • `AWS Organizations integration` • `multi-account access management` • `short-lived credentials` • `group-based assignments` • `console and CLI access` • `centralized authorization` • `identity federation` • `access governance`
