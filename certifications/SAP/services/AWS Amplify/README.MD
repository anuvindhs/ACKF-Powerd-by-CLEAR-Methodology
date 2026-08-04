# AWS Amplify

`AWS Amplify is a set of tools and managed services for building, deploying, and hosting web and mobile applications, including libraries, a CLI, an admin UI, and hosting with CI/CD. It operates by connecting frontend code and developer workflows to managed backend services and build/deploy pipelines. Amplify typically sits at the frontend and application delivery layer, orchestrating code builds, deployments, and client-side integration with services such as authentication, APIs, and storage.`

## 🗂 Resource Category

Developer Tools • Application Integration

## 🧠 Exam Memory Hook

> **Think: "Frontend code + Git CI/CD + managed hosting = AWS Amplify"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the Amplify service control plane, hosted build and deployment infrastructure, managed hosting platform, the Amplify Console, and the underlying physical infrastructure and service platform. AWS is responsible for securing and patching the physical hardware, network, hypervisor where applicable, and the managed build/hosting runtime components that it provides. AWS maintains the service availability of the Amplify control plane and hosting service platform according to its managed service model.

**Customer responsibilities:** The customer configures application code, build settings, environment variables, IAM permissions, custom domains, and integrations with other AWS services; secures repository credentials and secrets used in builds; and configures application-level security (authentication, authorization) and monitoring. The customer is responsible for securing application data, application logic, access controls for the Amplify project, and monitoring build logs and runtime behavior of their deployed application. Customers must also manage and rotate any credentials, third-party integrations, and application configuration supplied to the build and hosting process.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed service platform components that run Amplify, including the hosted build environments and hosting runtime provided by the service. AWS is responsible for hypervisor and underlying host patching. The customer is responsible for patching and updating their application code, packaged dependencies, libraries, and any custom build images or containers they supply; if the customer runs build steps that install runtimes or packages during a build, the customer is responsible for those artifacts and their patching. If a customer deploys backend resources (for example Amazon EC2 instances or managed databases) those resources follow their respective patching responsibilities rather than Amplify's patching model.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Internet users"]
    AMPLIFY["AWS Amplify (hosting & CI/CD)"]
    S3["Amazon S3 (assets)"]
    COGNITO["Amazon Cognito (auth)"]
    APPSYNC["AWS AppSync / APIs"]
    U --> AMPLIFY
    AMPLIFY --> S3
    AMPLIFY --> COGNITO
    AMPLIFY --> APPSYNC
```

## 💡 Top 5 Features

- Managed hosting with Git-based continuous build and deploy pipeline for web and mobile frontends.
- Branch deployments and feature-branch previews that map repository branches to isolated deployment environments.
- Provisioning and management of custom domains with managed TLS certificates for served endpoints.
- Front-end libraries, CLI, and Admin UI/Amplify Studio for generating client code and configuring backend integrations.
- Integration helpers for authentication, storage, GraphQL/REST APIs, and analytics enabling quicker client-to-backend wiring.

## ✅ Top 5 Use Cases

- Provide CI/CD and managed hosting for single-page applications and static web assets with automated builds triggered by Git events.
- Rapidly prototype and iterate full-stack applications using Amplify Studio to configure auth, storage, and APIs without hand-coding all backend resources.
- Deploy feature-branch previews to validate frontend changes against isolated backend endpoints and test flows before merging.
- Distribute frontend assets and manage custom domains with managed certificates while using Amplify libraries to connect to Cognito and AppSync.
- Enable frontend developers to bootstrap client apps with ready-made authentication, storage, and API client code to reduce integration time.

## 🏗 Architecture Placement

Amplify sits at the application front-end and CI/CD layer; it receives code from source repositories and runs builds to produce hosted web assets. It deploys those assets to managed hosting and coordinates client-side integrations with backend services such as Amazon Cognito for auth, AWS AppSync or API Gateway/Lambda for APIs, and Amazon S3 for storage. Depending on configuration, Amplify-hosted assets are served through CDN infrastructure and routes runtime API requests to the configured backend services.

## 🎯 Commonly Used With

```
- Amazon Cognito
- AWS AppSync
- AWS Lambda
- Amazon S3
- Amazon API Gateway
```

## 🌍 5 Real-World Examples

- A retail web storefront uses Amplify to build and deploy a React single-page app; Cognito provides customer authentication and AppSync handles product queries, enabling rapid frontend releases.
- A healthcare appointment portal uses Amplify hosting and managed branch previews to validate UI changes, while secure backend APIs run in Lambda with access controls enforced by Cognito.
- A media company uses Amplify to host static marketing sites and to provide preview environments for editorial teams to review content before publishing.
- An education platform prototypes new mobile and web features with Amplify Studio to configure authentication and data models, shortening developer onboarding for new courses.
- A logistics dashboard deploys its frontend via Amplify CI/CD and connects to API Gateway and Lambda for real-time operational data, accelerating deployment cadence for UI changes.

## 🎓 AWS Exam Clues

- Use Amplify when you need integrated frontend CI/CD, branch previews, and quick client libraries for auth and storage.
- Amplify focuses on the frontend build/deploy and client integration; heavy backend orchestration or VPC-bound services should be handled by backend services directly.
- Security considerations include managing IAM permissions for build roles, securing repository credentials, and protecting environment variables used in builds.
- Choose Amplify Studio or the CLI when you want low-code or CLI-driven backend resource scaffolding paired with client libraries.
- Amplify hosting simplifies custom domain and TLS management, but certificate and DNS configuration still require correct domain ownership and DNS records.

## 📝 Quick Revision

> AWS Amplify provides managed frontend tooling: libraries, CLI, Admin UI, and hosting with Git-based CI/CD to build and deploy web and mobile apps. Use it when you want integrated frontend deployment and client-side integrations with services like Cognito and AppSync, and remember to secure build credentials, IAM roles, and application dependencies in production.

## 🏷 Keywords

`Amplify Console` • `Amplify CLI` • `Amplify Studio` • `Hosting` • `CI/CD` • `Branch deployments` • `Feature previews` • `Custom domains` • `Automatic TLS` • `Amplify Libraries` • `DataStore` • `GraphQL`
