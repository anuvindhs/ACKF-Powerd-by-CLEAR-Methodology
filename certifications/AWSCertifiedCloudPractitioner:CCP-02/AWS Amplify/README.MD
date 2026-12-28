# AWS Amplify

`AWS Amplify is a set of managed services and tools for building, deploying, and hosting web and mobile applications on AWS. It provides opinionated workflows to connect front-end apps to back-end resources such as authentication, APIs, and storage. It typically sits between your application code and underlying AWS services, simplifying configuration and deployment tasks.`

## 🗂 Resource Category

Developer Tools • Application Integration

## 🧠 Exam Memory Hook

> **Think: "Build and host web or mobile apps with an opinionated AWS toolkit = AWS Amplify"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Amplify service platform, including the hosting infrastructure, build and deployment pipelines, managed configuration engine, and integration endpoints to other AWS services. AWS patches and secures the underlying physical infrastructure, network, virtualization layer where used, and managed runtimes that support the Amplify service features. AWS also manages the web hosting environment for Amplify-hosted applications and the control plane APIs and consoles used to configure Amplify projects.

**Customer responsibilities:** The customer designs and writes the web or mobile application code, configures Amplify projects, selects and connects back-end services (such as authentication, APIs, and storage), and manages access permissions using AWS Identity and Access Management and related services. The customer is responsible for securing application data, defining authentication and authorization logic, setting environment variables, and managing secrets through appropriate AWS services. The customer must monitor application behaviour, review logs and metrics, configure alarms where needed, and adjust capacity or architecture of connected services like databases or APIs according to workload needs.

**Patching responsibilities:** AWS patches the physical servers, networking, storage, and managed service platform that runs Amplify, including the managed hosting environment and CI/CD pipelines. The customer is responsible for updating and patching the front-end frameworks, libraries, and dependencies used in their applications, as well as any back-end code they deploy through services such as AWS Lambda, Amazon API Gateway integrations, or container services. When Amplify connects to other managed AWS services, AWS patches those service platforms, while the customer remains responsible for configuration, schema, and application-level updates in those dependent services.

## 🎯 Commonly Used With

- Amazon Cognito
- AWS AppSync
- Amazon S3
- AWS Lambda
- Amazon CloudFront

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User device (web or mobile app)"]
    H["AWS Amplify (hosting and build)"]
    CF["Amazon CloudFront (content delivery)"]
    S3["Amazon S3 (static assets)"]
    COG["Amazon Cognito (user authentication)"]
    API["AWS AppSync or Amazon API Gateway (APIs)"]
    LAMBDA["AWS Lambda (business logic)"]
    DB["Amazon DynamoDB or Amazon RDS (data store)"]

    U --> CF
    CF --> H
    H --> S3
    U --> COG
    U --> API
    API --> LAMBDA
    LAMBDA --> DB
```

## 💡 Top 5 Features

- Provides managed hosting for static and serverless web applications, including build and deploy pipelines from connected code repositories.
- Offers an opinionated workflow and CLI for provisioning and integrating back-end services such as authentication, APIs, and storage with front-end applications.
- Supports integration with frameworks commonly used for single-page and mobile applications, helping teams connect them to AWS resources with less manual setup.
- Includes environment and configuration management features so that developers can manage multiple app environments such as development and production from a central workflow.
- Integrates with monitoring and logging services so that hosted applications and build processes can emit metrics and logs for operational visibility.

## ✅ Top 5 Use Cases

- Hosting a static or single-page web application that connects to serverless back-end services without manually configuring each AWS resource.
- Rapidly building a proof-of-concept mobile or web app that needs sign-up, sign-in, and user data storage using integrated AWS services.
- Setting up an automated build and deployment pipeline for a front-end application that deploys changes when code is pushed to a connected repository.
- Standardizing how multiple development teams configure authentication and APIs for customer-facing web apps using a consistent AWS toolkit.
- Migrating an existing front-end application to a managed hosting platform on AWS while keeping or modernizing the back-end services separately.

## 🏗 Architecture Placement

AWS Amplify typically sits close to the application front end, acting as the hosting and configuration layer between developer code repositories and underlying AWS back-end services. Web and mobile clients access applications hosted via Amplify, often fronted by Amazon CloudFront for content delivery. Amplify connects to services such as Amazon Cognito for authentication, Amazon S3 for asset storage, and API endpoints provided by services like AWS AppSync or Amazon API Gateway. It is configured at the AWS account and Region level, depending on how projects and environments are created.

## 🌍 5 Real-World Examples

- A retail business hosts its marketing and shopping web front end with AWS Amplify, connecting it to serverless APIs so that new features can be released with streamlined deployments.
- A financial services provider prototypes a customer dashboard mobile app using Amplify to quickly integrate user sign-in, data APIs, and storage without building custom deployment tooling.
- A university delivers an information portal built as a single-page application using Amplify hosting, allowing the web team to manage updates through connected code repositories.
- A healthcare analytics vendor uses Amplify to host an admin console that calls secure APIs, while relying on other AWS services to store and process sensitive data under strict controls.
- A media company runs event microsites using Amplify hosting so that development teams can spin up, update, and retire sites quickly while AWS manages the underlying hosting platform.

## 🎓 AWS Exam Clues

- Scenario mentions hosting modern web or mobile front ends with an opinionated toolkit rather than configuring each underlying AWS service individually.
- Requirement focuses on quickly connecting a front-end app to authentication, APIs, and storage using guided workflows and a CLI.
- Question describes developers needing managed hosting and CI/CD for static or single-page apps sourced from a code repository on AWS or an external provider.
- Context highlights front-end development teams who want to work primarily in their frameworks while still using AWS back-end services.
- Scenario contrasts Amplify with services like Amazon S3 static website hosting or Amazon CloudFront by emphasizing an integrated developer experience and project-centric management.

## 📝 Quick Revision

> AWS Amplify is a managed set of tools and services for building, hosting, and deploying web and mobile applications that connect to AWS back-end resources. Use it when teams want an opinionated, simplified way to integrate authentication, APIs, and storage without manually wiring every AWS service. Access control is handled through IAM and related services, and costs are typically driven by hosted app resources, build and deployment activity, and usage of connected back-end services.

## 🏷 Keywords

`front-end hosting` • `static web apps` • `single-page applications` • `mobile app back end` • `opinionated workflows` • `Amplify CLI` • `integrated CI/CD` • `authentication integration` • `API integration` • `serverless back end` • `code repository connection` • `developer tooling`
