# AWS Elastic Beanstalk

`AWS Elastic Beanstalk is a managed application deployment service for web applications and APIs. You provide code and a configuration, and it provisions and coordinates resources such as Amazon EC2, Auto Scaling, load balancers, and Amazon RDS for you. It fits between your application code and core AWS infrastructure, acting as an orchestration and lifecycle management layer.`

## 🗂 Resource Category

Compute • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Deploy web app code + AWS auto-provisions EC2 and related resources = AWS Elastic Beanstalk"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and maintains the Elastic Beanstalk service itself, including the control plane, service APIs, consoles, and orchestration logic used to create and manage environments. AWS provisions and patches the underlying AWS-managed infrastructure layers it controls, such as the physical servers, networking hardware, and hypervisors that host EC2 instances and other resources. AWS provides and updates supported platform versions (for example, specific combinations of operating system and runtime) and applies platform updates when you choose them, as defined by the Elastic Beanstalk platform lifecycle.

**Customer responsibilities:** The customer designs the application architecture, selects the platform, and defines environment configuration such as capacity, instance types, networking, and scaling policies. The customer is responsible for securing and managing application data, setting IAM roles and permissions, configuring VPC, security groups, and any attached services such as RDS or S3 buckets. The customer must monitor application health, review logs and metrics, decide when to apply platform updates, and maintain application code, dependencies, and any custom AMIs or container images used with Elastic Beanstalk.

**Patching responsibilities:** AWS patches the physical servers, networking equipment, and hypervisor layers where Elastic Beanstalk resources run, and it maintains the core Elastic Beanstalk service platform. For standard managed platforms, AWS releases updated platform versions (including operating system and runtime patches), but the customer chooses when to deploy those new platform versions to their environments. The customer patches and updates the application code, third-party libraries, and any custom software installed on instances, and remains responsible for patching operating systems and runtimes when using custom images or unmanaged components connected to the environment.

## 🎯 Commonly Used With

- Amazon EC2
- Elastic Load Balancing
- Amazon RDS
- Amazon VPC
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User browser or mobile app"]
    D["DNS resolver"]
    R53["Amazon Route 53"]
    ALB["Application Load Balancer"]
    EB["AWS Elastic Beanstalk environment"]
    ASG["Auto Scaling group (EC2 instances)"]
    RDS["Amazon RDS (optional database)"]
    CW["Amazon CloudWatch (monitoring)"]

    U --> D
    D --> R53
    R53 --> ALB
    ALB --> EB
    EB --> ASG
    ASG --> RDS
    ASG --> CW

    U2["Developer"]
    EBM["Elastic Beanstalk management console/CLI"]
    U2 --> EBM
    EBM --> EB
```

## 💡 Top 5 Features

- Provides an application-centric deployment model where you upload code and configuration, and the service orchestrates underlying AWS resources for you.
- Supports multiple preconfigured platforms, such as specific language runtimes and web servers, to reduce manual environment setup for common web application stacks.
- Integrates with Auto Scaling groups and load balancers so environments can scale based on load when correctly configured.
- Offers environment management capabilities such as blue/green style deployments using separate environments and CNAME swapping.
- Exposes configuration through environment tiers, configuration files, and console or CLI settings so you can tune capacity, networking, and environment variables without rewriting your application.

## ✅ Top 5 Use Cases

- Deploying a web application or API where a team wants AWS to handle provisioning and wiring of EC2, load balancing, and scaling while they focus on code.
- Migrating an existing on-premises web app stack to AWS using familiar runtimes without needing to design every infrastructure component from scratch.
- Creating separate development, test, and production environments for the same application with consistent configurations managed through Elastic Beanstalk.
- Running a customer-facing portal or line-of-business web tool where predictable deployment workflows and simplified rollback are important.
- Hosting an internal API that needs Auto Scaling and load balancing but where the team does not want to build CI/CD and orchestration from low-level building blocks alone.

## 🏗 Architecture Placement

AWS Elastic Beanstalk sits between your application code and core infrastructure services such as Amazon EC2, load balancers, Auto Scaling, and databases inside a VPC. Developers interact with Elastic Beanstalk through the console, CLI, or APIs to create and manage environments, and the service then creates and configures the underlying resources. Incoming user traffic usually flows through DNS and a load balancer to the EC2 instances or containers that Elastic Beanstalk manages. The service can connect to other AWS components such as RDS databases, S3 buckets, and CloudWatch for storage, data, and monitoring, depending on how the environment is configured.

## 🌍 5 Real-World Examples

- A retail company deploys its e-commerce web front end on Elastic Beanstalk so developers push code while the platform manages EC2 capacity and load balancing.
- A healthcare analytics provider hosts a secure physician portal on Elastic Beanstalk, using separate environments for testing and production to reduce deployment risk.
- A financial services firm moves its legacy Java web application to Elastic Beanstalk to standardise deployments and centralise environment configuration.
- A media company runs a content management API on Elastic Beanstalk, allowing the team to increase capacity during marketing campaigns by adjusting environment settings.
- An education platform uses Elastic Beanstalk to deploy multiple regional environments for its learning portal, reusing the same configuration templates across accounts.

## 🎓 AWS Exam Clues

- Scenario mentions deploying web applications or APIs by uploading code while AWS provisions EC2 instances, load balancers, and Auto Scaling groups.
- The question highlights the need to manage full-stack infrastructure but with simplified orchestration compared to building directly with EC2, Auto Scaling, and Elastic Load Balancing alone.
- You see references to application environments (for example, dev, test, prod) that should be cloned, versioned, or swapped with minimal manual setup.
- The requirement is to retain control of the underlying EC2 instances and operating system while still using a managed deployment and scaling service.
- The scenario contrasts a fully serverless approach like AWS Lambda with a need for traditional host-based runtime environments, pointing towards Elastic Beanstalk as a fit.

## 📝 Quick Revision

> AWS Elastic Beanstalk is a managed application deployment service that provisions and coordinates resources like EC2, load balancers, and Auto Scaling for your code. Use it when you want simplified web app deployment but still need control of underlying instances and configuration. Access control is handled through IAM roles and policies, and costs are mainly driven by the underlying resources Elastic Beanstalk creates, not the service itself.

## 🏷 Keywords

`Managed application deployment` • `Environment configuration` • `Platform versions` • `Auto Scaling integration` • `Load balancer integration` • `EC2-based hosting` • `Web application stack` • `Application environments` • `Configuration files` • `Blue green style deployment` • `Application health monitoring` • `Code-centric deploys`
