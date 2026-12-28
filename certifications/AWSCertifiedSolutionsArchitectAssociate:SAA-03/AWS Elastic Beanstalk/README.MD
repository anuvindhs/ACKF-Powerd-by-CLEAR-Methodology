# AWS Elastic Beanstalk

`AWS Elastic Beanstalk is an application orchestration service that provisions and manages the infrastructure needed to run web applications and background workers. You provide code and a platform choice, and it creates and operates resources such as Amazon EC2, Auto Scaling groups, and load balancers for you. It fits between your application and the underlying AWS infrastructure, offering opinionated but configurable environments in a single AWS Region and VPC.`

## 🗂 Resource Category

Compute • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Web app + want EC2 but not all the plumbing = AWS Elastic Beanstalk"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS Elastic Beanstalk operates the managed service control plane that creates, updates, and deletes environment resources such as Amazon EC2 instances, Auto Scaling groups, and load balancers according to the selected platform and configuration. AWS maintains and patches the underlying infrastructure for the Elastic Beanstalk service itself and provides managed platform versions that bundle operating systems, language runtimes, and web servers. AWS secures the service endpoints, applies patches to the Beanstalk service and its supported platform images, and integrates with other AWS services through defined APIs.

**Customer responsibilities:** The customer designs and configures the environment, including platform selection, capacity, scaling policies, network placement, and security group rules. The customer remains responsible for application code, dependencies, configuration files, secrets management, IAM roles and policies, data protection, and monitoring and alerting using services such as Amazon CloudWatch. The customer chooses when to upgrade platform versions, validates compatibility, manages blue/green or rolling deployments, and handles backup, disaster recovery, and incident response for the deployed workload.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and hypervisors on which the Elastic Beanstalk service and underlying instances run. For managed platform images, AWS releases updated platform versions that include operating system, runtime, and web server patches, but the customer is responsible for initiating environment updates or applying custom AMIs when needed. The customer patches any additional software installed on the EC2 instances, application frameworks, libraries, and the application itself, and is responsible for testing and coordinating deployment and rollback strategies when updating these components.

## 🎯 Commonly Used With

- Amazon EC2
- Elastic Load Balancing
- Amazon RDS
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User (browser/mobile)"]
    D["DNS resolver"]
    R53["Amazon Route 53"]
    ALB["Application Load Balancer"]
    EB["AWS Elastic Beanstalk environment"]
    EC2["Amazon EC2 instances (Beanstalk managed)"]
    RDS["Amazon RDS (application database)"]
    S3["Amazon S3 (assets/logs)"]
    CW["Amazon CloudWatch (metrics/logs)"]

    U --> D
    D --> R53
    R53 --> ALB
    ALB --> EB
    EB --> EC2
    EC2 --> RDS
    EC2 --> S3
    EC2 --> CW
```

## 💡 Top 5 Features

- Environment orchestration that automatically creates and wires resources such as EC2 instances, load balancers, Auto Scaling groups, and security groups for supported application platforms.
- Support for multiple application platforms such as specific language runtimes and web servers through versioned platform stacks, reducing manual environment construction effort.
- Built-in deployment policies such as all-at-once, rolling, rolling with additional batch, and immutable updates to help control risk and availability during releases.
- Native integration with Auto Scaling groups so environments can scale EC2 capacity based on metrics to handle variable traffic without manual resizing.
- Environment cloning and configuration templates that allow you to replicate or promote environments across stages while preserving key settings.

## ✅ Top 5 Use Cases

- Hosting a web application for a team that wants EC2-level control but prefers AWS to orchestrate networking, scaling groups, and load balancers.
- Running stateless REST APIs where the priority is quick provisioning and managed scaling on EC2 rather than building and wiring infrastructure from scratch.
- Deploying worker-tier applications that process background jobs from queues while Beanstalk manages the worker fleet and instance lifecycle.
- Supporting development and test environments where developers frequently recreate or clone stacks to test configuration or application changes with minimal operations work.
- Migrating an existing monolithic application into AWS where the application expects an EC2-like host and standard web server stack, but the team wants simplified management.

## 🏗 Architecture Placement

AWS Elastic Beanstalk sits in the application layer within a VPC, orchestrating infrastructure such as EC2 instances, load balancers, and Auto Scaling groups for each environment. Traffic typically reaches the environment through an Application Load Balancer that receives requests from clients after DNS resolution with a service such as Amazon Route 53. The Beanstalk-managed instances commonly connect to downstream services like Amazon RDS, Amazon S3, or internal APIs, and are monitored via Amazon CloudWatch. Failure boundaries are usually per environment and per Availability Zone, depending on how the environment and Auto Scaling groups are configured.

## 🌍 5 Real-World Examples

- A retail company deploys its ecommerce web application on AWS Elastic Beanstalk so developers focus on code while the service manages EC2 capacity and deployments.
- A healthcare analytics provider runs its internal web dashboards on Elastic Beanstalk, benefiting from controlled deployment strategies and simplified environment cloning between test and production.
- A media streaming service uses Elastic Beanstalk worker environments to process encoding jobs from a queue while the platform replaces unhealthy instances automatically.
- A government agency hosts internal line-of-business applications on Elastic Beanstalk to standardize platform stacks while still retaining control over EC2 instances and networking.
- A technology startup uses Elastic Beanstalk to quickly stand up multiple staging environments for a monolithic API while deferring a later migration to containers or serverless.

## 🎓 AWS Exam Clues

- Scenario mentions deploying a web or worker application where the team wants underlying EC2 instances but prefers AWS to manage load balancers, scaling groups, and provisioning.
- Requirement to perform rolling or immutable deployments across EC2 instances without building a custom deployment pipeline can point toward Elastic Beanstalk environments.
- Need to clone or promote complete application environments across stages, preserving configuration and capacity settings, aligns with Elastic Beanstalk capabilities.
- Team with limited operations capacity wants an easy on-ramp to AWS for an existing monolith, with Auto Scaling and health monitoring but not a full container or serverless redesign.
- Comparison with AWS Lambda or AWS Fargate where the requirement explicitly states control over the EC2 host or installation of custom OS-level components suggests Elastic Beanstalk.

## 📝 Quick Revision

> AWS Elastic Beanstalk is an orchestration service that provisions and manages EC2-based environments for web and worker applications from your code and platform choice. Use it when you want EC2 control but prefer AWS to handle much of the wiring, scaling, and deployment logic. Consider environment fault domains, dependency placement such as databases, and the effort to keep platform versions and application dependencies patched and compatible.

## 🏷 Keywords

`Environment orchestration` • `Application platform` • `Managed EC2 provisioning` • `Auto Scaling groups` • `Load-balanced web tier` • `Worker environment` • `Platform version` • `Rolling deployments` • `Immutable deployments` • `Environment cloning` • `Configuration templates` • `Health monitoring`
