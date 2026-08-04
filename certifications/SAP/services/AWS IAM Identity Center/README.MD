# AWS IAM Identity Center

`AWS IAM Identity Center is a managed service that provides centralized single sign-on (SSO) and permission management for access to AWS accounts and supported cloud applications. It operates as a control plane that maps users and groups from a built-in identity store or external SAML/OIDC identity providers to permission sets and account-level access. It normally sits at the organization or account management layer to enable federated, temporary access across multiple AWS accounts and applications.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Centralized SSO + permission sets + multi-account access = AWS IAM Identity Center"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, hosts, and patches the underlying service platform, control plane APIs, console endpoints, and the physical infrastructure that runs the service; AWS is responsible for the availability and security of the IAM Identity Center service infrastructure and managed runtime. AWS also manages the service configuration interfaces and any built-in identity store provided by the service. AWS does not manage customer account-level resources or customer-managed identity providers.

**Customer responsibilities:** The customer configures identity sources, permission sets, account assignments, attribute mappings, and service behaviour; the customer integrates external identity providers when required and manages user and group lifecycle either in the built-in store or in their external IdP. The customer is responsible for defining permissions, reviewing and rotating access, monitoring access events, and implementing any automation for remediation or lifecycle management.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisor, and the managed service platform or runtime that implements IAM Identity Center. The customer patches guest operating systems, applications, libraries, and dependencies for any self-managed identity provider or tooling they run outside of the managed service. If using the service's built-in identity store or the managed control plane, the customer does not patch that managed runtime; if integrating a self-hosted IdP, the customer is responsible for patching that host and its software.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Users"]
    IDP["External IdP (SAML OIDC)"]
    IIC["AWS IAM Identity Center"]
    ORG["AWS Organizations"]
    ACCT["AWS Account"]
    U --> IDP
    IDP --> IIC
    IIC --> ORG
    ORG --> ACCT
    U --> ACCT
```

## 💡 Top 5 Features

- Centralized single sign-on for AWS accounts and supported cloud applications using permission sets.
- Support for a built-in identity store and for integration with external SAML or OIDC identity providers.
- Permission sets that define a reusable set of permissions which can be assigned to users or groups across accounts.
- Integration with AWS Organizations to assign and manage access across multiple AWS accounts.
- Support for automated provisioning protocols such as SCIM when integrated with compatible identity providers.

## ✅ Top 5 Use Cases

- Provide centralized SSO and role-based access to a multi-account AWS environment to reduce per-account credential management.
- Integrate an enterprise identity provider (SAML/OIDC) to enable existing user lifecycle and authentication flows for AWS access.
- Define and reuse permission sets for consistent cross-account permissions for teams, contractors, or CI/CD systems.
- Provision users and groups into a managed identity store or synchronize identities from an external IdP using SCIM-compatible provisioning.
- Enable temporary, federated console and API access to AWS accounts without issuing long-term IAM user credentials.

## 🏗 Architecture Placement

AWS IAM Identity Center sits at the access management layer that centrally maps identities to permissions and account assignments; it receives authentication requests from users or external identity providers and issues federated access into AWS accounts and supported applications. It commonly integrates with AWS Organizations for account-level assignments and relies on account-level IAM roles or permissions to enforce permission sets. Monitoring and audit events for Identity Center operations are typically collected alongside other control-plane logs.

## 🎯 Commonly Used With

```
- AWS Organizations
- AWS Identity and Access Management
- AWS CloudTrail
- Amazon CloudWatch
- AWS Directory Service
```

## 🌍 5 Real-World Examples

- A financial services team integrates the corporate SAML IdP with IAM Identity Center to give analysts temporary console access to multiple AWS accounts, enforcing permission sets for least privilege.
- A healthcare provider uses the built-in identity store for contractors and assigns permission sets to control access to development and testing AWS accounts, simplifying onboarding and revocation.
- A retail platform links AWS Organizations with IAM Identity Center to manage developer and operations access across separate accounts for production, staging, and sandbox environments.
- A government agency integrates a centralized identity provider with IAM Identity Center to provide auditors and operators with federated access while maintaining centralized permission definitions.
- A technology operations team uses SCIM provisioning through a corporate identity provider to keep user and group membership in sync with IAM Identity Center for automated access changes.

## 🎓 AWS Exam Clues

- Choose when requirement is centralized SSO and permission sets across multiple AWS accounts.
- Use external IdP integration when an organization requires existing identity lifecycle and MFA policies to be enforced.
- Permission sets are used to define reusable, account-level permissions rather than per-account IAM user credentials.
- Integration with AWS Organizations is a common architecture decision for multi-account assignment and management.
- Not intended as an application user auth solution for customer-facing apps; use a purpose-built service like Amazon Cognito for that use case.

## 📝 Quick Revision

> AWS IAM Identity Center provides centralized SSO and permission-set based access to AWS accounts and supported applications and is used when you need consistent cross-account access control. In production consider identity provisioning (SCIM or external IdP), permission set design, audit logging, and account-level IAM role mappings.

## 🏷 Keywords

`Single sign-on` • `Permission sets` • `Federated access` • `SCIM provisioning` • `SAML` • `OIDC` • `AWS Organizations` • `Account assignment` • `Managed identity store` • `Audit logging` • `Temporary credentials` • `Cross-account access`
