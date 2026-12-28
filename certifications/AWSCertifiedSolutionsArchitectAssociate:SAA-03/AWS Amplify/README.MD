# AWS Amplify

`AWS Amplify is a managed service that helps you build, deploy, and host web and mobile applications connected to AWS backends. It provides opinionated workflows, CLIs, and libraries for front-end frameworks to integrate with services such as authentication, storage, and APIs. It typically sits between your application code and underlying AWS services, simplifying configuration and deployment rather than replacing them.`

## 🗂 Resource Category

Developer Tools • Application Integration

## 🧠 Exam Memory Hook

> **Think: "Front-end app + guided AWS backend integration and hosting = AWS Amplify"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying Amplify service platform, including the control plane, managed hosting infrastructure, and deployment pipelines it provisions. AWS manages the networking, storage, and compute resources that Amplify itself uses to orchestrate builds and host front-end assets. AWS also maintains the Amplify Admin UI and service APIs that configure integrations with supported AWS services.

**Customer responsibilities:** The customer designs the application architecture, chooses which AWS services to integrate (for example, authentication, APIs, and storage), and configures those services correctly. The customer remains responsible for front-end and backend code, IAM policies and roles used by Amplify, environment variables and secrets, and security of any data stored in integrated services. The customer must monitor application health, configure logging and alarms using other AWS services, and operate any non-managed components such as custom backends on Amazon EC2 or containers.

**Patching responsibilities:** AWS patches the physical infrastructure, underlying operating systems, and managed runtime environment used by the Amplify service and its hosting platform. When Amplify provisions managed backends such as AWS AppSync, Amazon Cognito, or Amazon DynamoDB, AWS manages patching of those managed services according to their own shared responsibility models, while the customer manages schemas, data, and configuration. The customer patches any custom backend compute (such as Amazon EC2 instances, containers, or Lambda code), front-end dependencies, JavaScript frameworks, libraries, and any application-level components packaged and deployed through Amplify.

## 🎯 Commonly Used With

- Amazon Cognito
- AWS AppSync
- Amazon DynamoDB
- AWS Lambda
- Amazon S3

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User device (web/mobile)"]
    DNS["Amazon Route 53 (DNS)"]
    CDN["Amazon CloudFront (CDN)"]
    AMP["AWS Amplify (hosting and CI/CD)"]
    API["AWS AppSync or API Gateway (API)"]
    AUTH["Amazon Cognito (auth)"]
    DB["Amazon DynamoDB (data store)"]
    S3["Amazon S3 (file storage)"]

    U --> DNS
    DNS --> CDN
    CDN --> AMP
    U --> AUTH
    U --> API
    API --> DB
    API --> S3

    subgraph "Amplify-managed app"
        AMP
    end

    subgraph "Backend services"
        API
        AUTH
        DB
        S3
    end
```

## 💡 Top 5 Features

- Managed hosting for static and server-side rendered web front-ends, removing the need to manually provision and operate web servers or object storage for site assets.
- Integrated CI/CD pipelines that connect to source repositories and automatically build and deploy web applications on code changes, reducing deployment friction.
- Amplify libraries and UI components that simplify connecting front-ends to AWS services for authentication, storage, and APIs, reducing custom integration code.
- Environment and branch-based configuration support, allowing separate staging, test, and production deployments with different backend settings from a single codebase.
- Admin tools and configuration workflows that can provision and connect to services like authentication and APIs, providing guided backend integration without requiring deep service-by-service setup.

## ✅ Top 5 Use Cases

- Hosting a single-page application that needs user sign-in, file uploads, and API access, where developer speed and simplified AWS integration are key constraints.
- Supporting a product team building a React or Vue web front-end that must connect to a serverless backend using services such as AWS AppSync and AWS Lambda.
- Providing CI/CD and hosting for marketing or documentation sites that frequently change, where teams want automatic builds from a Git repository rather than managing infrastructure.
- Powering an internal dashboard that needs fine-grained authentication and real-time data from managed APIs, with minimal DevOps overhead for the front-end hosting layer.
- Rapidly prototyping and iterating on a cloud-connected mobile or web application for a startup that needs to move quickly without first designing every AWS resource manually.

## 🏗 Architecture Placement

AWS Amplify typically sits between your source code repository and the AWS resources that host and power your application, acting as a deployment and integration layer. It pulls code from a repository, builds the front-end, and deploys it to a managed hosting environment that is often fronted by Amazon CloudFront and DNS. Amplify project configuration then links the front-end to backend services such as authentication, APIs, and data stores that run in your AWS account. Failure boundaries include the Amplify hosting layer for static assets and each independent backend service, which can be designed and scaled separately.

## 🌍 5 Real-World Examples

- A retail company hosts its customer-facing web storefront with AWS Amplify, using Cognito for sign-in and DynamoDB for product data to reduce infrastructure management overhead.
- A healthcare provider builds a patient portal front-end with Amplify hosting and connects it to secure APIs, allowing the engineering team to focus on compliance controls in backend services.
- A media business runs a marketing landing-page platform on Amplify with CI/CD from a Git repository, enabling frequent content and design updates without server management.
- A logistics organisation develops an internal tracking dashboard front-end on Amplify that calls APIs running on AWS Lambda, speeding up delivery of new operational features.
- An education platform uses Amplify to host its learning portal web app, integrating Cognito for student authentication and S3 for course content storage while keeping front-end deployment simple.

## 🎓 AWS Exam Clues

- Scenario highlights front-end hosting, Git-based CI/CD, and rapid integration with Cognito, AppSync, or serverless backends without managing web servers.
- Requirement mentions a modern JavaScript framework front-end that must be automatically built and deployed from a repository with minimal infrastructure operations.
- Workload describes a static or single-page web app that needs global content delivery, where you only want to manage code and not the hosting infrastructure.
- The question emphasises quickly wiring authentication, APIs, and storage into a web or mobile client using AWS tooling and libraries rather than building integrations from scratch.
- Design trade-off compares building a custom deployment pipeline and S3/CloudFront hosting versus using an opinionated managed service to simplify front-end delivery and integration.

## 📝 Quick Revision

> AWS Amplify is a managed service that streamlines building, integrating, and hosting web and mobile front-ends on top of AWS backends. Use it when you want Git-based CI/CD and simplified connections to services like authentication, APIs, and storage without managing the hosting infrastructure. Consider how tightly you want to couple to Amplify’s opinionated workflows and how you will design resilience and cost at the level of the underlying backend services it integrates.

## 🏷 Keywords

`front-end hosting` • `CI/CD for web apps` • `static site hosting` • `single-page application` • `Amplify libraries` • `Cognito integration` • `AppSync integration` • `Git repository integration` • `environment branches` • `managed hosting` • `serverless backend integration` • `developer experience`
