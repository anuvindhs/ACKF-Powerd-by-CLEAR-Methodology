# Amazon Cognito

`Amazon Cognito is a managed identity service for user sign-up, sign-in, and access control for web and mobile applications. It provides user directories, authentication flows, and token-based authorization using standards such as OAuth 2.0 and OpenID Connect. It commonly sits in front of application backends to issue and validate JSON Web Tokens for authenticated clients.`

## 🗂 Resource Category

Security, Identity, and Compliance • Application Integration

## 🧠 Exam Memory Hook

> **Think: "App users + managed sign-up/sign-in + JWT tokens = Amazon Cognito"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying Amazon Cognito service platform, including physical infrastructure, network, storage, service control plane, and managed identity engine. AWS maintains and patches the infrastructure, service runtime, and built-in authentication workflows and endpoints. AWS is responsible for the durability and availability of the managed user directory data within the constraints of the service design.

**Customer responsibilities:** The customer designs the identity model, configures user pools and identity pools, chooses authentication flows, sets password policies and multi-factor authentication options, and integrates applications using SDKs and standards-based protocols. The customer is responsible for configuring IAM roles and policies that Cognito uses to grant access to AWS resources, managing application-side session handling, securing client applications and backend APIs, and monitoring authentication events and logs. The customer must also manage lifecycle operations for users and groups, implement appropriate data protection controls for user attributes, and ensure compliance with legal and regulatory requirements for identity data.

**Patching responsibilities:** AWS patches the physical infrastructure, network devices, storage, hypervisors, and the managed Amazon Cognito service runtime. There is no customer-accessible operating system or database layer to patch within Cognito itself. The customer patches their client applications, backend services that validate Cognito tokens, any custom authentication or trigger code (for example, AWS Lambda functions) and associated libraries and dependencies. The customer also maintains and updates any SDKs or integration components used to communicate with Amazon Cognito from web, mobile, or server-side code.

## 🎯 Commonly Used With

- Amazon API Gateway
- AWS Lambda
- AWS Identity and Access Management
- Amazon CloudWatch
- Amazon S3

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User browser or mobile app"]
    C["Amazon Cognito user pool"]
    IDP["External IdP (SAML/OIDC)"]
    APIGW["Amazon API Gateway"]
    L["AWS Lambda (backend)"]
    S3["Amazon S3 (static website)"]

    U --> S3
    U --> C
    C --> IDP
    C --> U
    U --> APIGW
    APIGW --> C
    APIGW --> L

    subgraph Auth Flow
        U --> C
        C --> U
    end

    subgraph API Access
        U --> APIGW
        APIGW --> L
    end
```

## 💡 Top 5 Features

- Managed user pools provide a scalable user directory with sign-up, sign-in, and user profile management without requiring a custom identity store.
- Support for standards-based authentication protocols such as OAuth 2.0, OpenID Connect, and SAML enables integration with web, mobile, and enterprise identity providers.
- Federated identities via identity pools allow temporary AWS credentials to be issued to authenticated users for accessing AWS resources through IAM roles.
- Configurable security features such as password policies and multi-factor authentication help meet application security requirements without building custom authentication logic.
- Triggers and Lambda integrations allow custom logic to run during authentication and user lifecycle events to meet advanced workflow or compliance needs.

## ✅ Top 5 Use Cases

- Providing sign-up and sign-in for a multi-tenant web application where the team wants to avoid building and operating its own identity stack.
- Adding social login through external identity providers while issuing consistent JWT tokens that backend APIs can validate for authorization decisions.
- Issuing temporary AWS credentials to mobile app users so they can securely upload or download objects in Amazon S3 without embedding long-term keys.
- Centralising user management for several related applications so that shared user pools and groups can control access to different client apps and APIs.
- Enforcing consistent password policies and optional multi-factor authentication across a portfolio of customer-facing applications to meet security requirements.

## 🏗 Architecture Placement

Amazon Cognito typically sits at the edge of an application architecture as the identity and authentication layer between end-user clients and backend APIs. Client applications redirect users to Cognito-hosted sign-in pages or call its authentication endpoints, then include the returned tokens when calling services such as Amazon API Gateway. Backend services validate Cognito-issued tokens to authorize access to protected resources or AWS services. It operates as a regional service and integrates with account-level IAM roles and policies to control access to AWS resources for authenticated identities.

## 🌍 5 Real-World Examples

- A retail e-commerce platform uses Amazon Cognito user pools to manage customer accounts and authentication so development teams can focus on catalog and checkout features.
- A healthcare portal integrates Amazon Cognito with an external SAML identity provider so clinicians can use existing corporate credentials while accessing protected APIs.
- A media streaming service uses Amazon Cognito identity pools to grant temporary access for users to stream content from Amazon S3 and related backend services.
- A logistics tracking application uses Amazon Cognito to authenticate drivers via a mobile app and to control which shipments and routes each driver can view.
- An education platform uses Amazon Cognito user groups and app clients to segment student and instructor experiences while using the same backend API stack.

## 🎓 AWS Exam Clues

- Requirement for managed user sign-up and sign-in with user profiles for web or mobile apps often points to Amazon Cognito user pools.
- Scenario mentioning social logins or enterprise federation with a need to issue JWT tokens for APIs commonly suggests Amazon Cognito integrated with external identity providers.
- Need to provide temporary AWS credentials directly to mobile or browser clients without exposing long-term keys is a strong fit for Amazon Cognito identity pools with IAM roles.
- Clues about offloading authentication complexity while keeping fine-grained authorization in application code indicate using Amazon Cognito for auth and custom logic for access control.
- When a question contrasts building custom authentication on Amazon EC2 or AWS Lambda versus using a managed identity service, Amazon Cognito reduces operational management for user auth.

## 📝 Quick Revision

> Amazon Cognito is a managed identity service for user authentication, user directories, and federated access for applications. Use it when you need standards-based sign-up and sign-in, token issuance, and optional AWS resource access without running your own identity servers. Consider integration with IAM roles and backend token validation for security, and account for regional placement and dependency on Cognito availability in your application resilience design.

## 🏷 Keywords

`User pool` • `Identity pool` • `JWT tokens` • `OAuth 2.0` • `OpenID Connect` • `SAML federation` • `Hosted UI` • `MFA` • `User groups` • `App client` • `IAM roles` • `Federated identities`
