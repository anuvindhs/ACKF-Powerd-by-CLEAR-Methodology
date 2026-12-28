# Amazon Cognito

`Amazon Cognito is a service that enables user authentication, authorization, and user management for web and mobile applications. It provides sign-up, sign-in, and access control features. It typically fits into an application architecture to handle user identity and access management at scale.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "User authentication + access control + scalable mobile and web app identity = Amazon Cognito"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying infrastructure, service platform, and managed runtime for Amazon Cognito, including security of the service control plane and the authentication mechanisms it provides.

**Customer responsibilities:** Customers configure user pools, identity pools, authentication and authorization settings, policies, user attributes, custom workflows, and integration with their applications. They secure the user data, monitor authentication activity, and manage application-specific access permissions.

**Patching responsibilities:** AWS patches the physical infrastructure, managed service platform, and runtime environment. Customers patch custom code, application logic, and dependencies outside the service-managed environment as applicable.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon API Gateway
- Amazon CloudWatch
- AWS Identity and Access Management
- Amazon DynamoDB

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User Device"]
    A["Amazon Cognito"]
    L["Application Backend"]
    DB["Amazon DynamoDB"]
    M["AWS Lambda"]
    U --> A
    A --> L
    L --> DB
    L --> M
```

## 💡 Top 5 Features

- Provides user sign-up, sign-in, and password recovery features for applications.
- Supports social identity providers and enterprise identity federation through SAML and OIDC.
- Manages and issues JSON Web Tokens (JWT) for user authentication and authorization.
- Includes multi-factor authentication (MFA) and adaptive authentication options.
- Scales automatically to handle millions of users without customer infrastructure management.

## ✅ Top 5 Use Cases

- Enabling user authentication and access control for a mobile app without building custom backend login systems.
- Federating user identities from social or corporate identity providers for single sign-on.
- Securing APIs and backend services by issuing and validating tokens via Cognito user pools.
- Implementing multi-factor authentication to increase security for user sign-in.
- Managing user profiles and preferences securely within an application backend.

## 🏗 Architecture Placement

Amazon Cognito typically sits at the authentication and authorization layer in an application architecture. User devices send sign-in or sign-up requests to Cognito, which authenticates and issues tokens. These tokens are then used by application backends or APIs to authorize user access. It integrates with other AWS services such as API Gateway, Lambda, and IAM for secure access control.

## 🌍 5 Real-World Examples

- A healthcare application uses Amazon Cognito to securely sign in patients and manage their profiles.
- A retail mobile app uses Cognito to authenticate millions of customers and integrate social login options.
- An enterprise uses Cognito for workforce single sign-on integrating with corporate identity providers via SAML.
- A media streaming service secures API requests with Cognito-issued tokens to control content access.
- A logistics platform uses Cognito user pools and identity pools to authenticate drivers and partners accessing the system.

## 🎓 AWS Exam Clues

- Requirements mention user sign-in, sign-up, and centralized user management for web or mobile apps.
- Auth solution involves user pools, tokens (JWT), and integration with social or enterprise identity providers.
- Need for multi-factor authentication and secure token-based access control.
- Service commonly appears with API Gateway or Lambda in secure application architectures.
- Distinguish from AWS IAM which manages AWS account access, not application users.

## 📝 Quick Revision

> Amazon Cognito provides user authentication and access control for web and mobile applications. It handles user sign-up, sign-in, and issues authentication tokens used by app backends. It is appropriate for managing user identities securely without building custom authentication systems, with costs driven by number of users and authentication operations.

## 🏷 Keywords

`User authentication` • `User pool` • `Identity pool` • `JWT tokens` • `Multi-factor authentication` • `Federation` • `Social identity providers` • `SAML` • `OIDC` • `Access tokens` • `Refresh tokens` • `Scalability`
