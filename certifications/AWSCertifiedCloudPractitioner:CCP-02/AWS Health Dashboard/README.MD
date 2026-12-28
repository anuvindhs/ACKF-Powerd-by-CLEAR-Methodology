# AWS Health Dashboard

`AWS Health Dashboard is an AWS-managed console and API that shows the health and availability of AWS services and your AWS resources. It provides both public service status information and account-specific events that may affect your workloads. It is typically used by operations, support, and management teams to monitor AWS-impacting issues and plan responses.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "AWS service or resource impact alerts for your account = AWS Health Dashboard"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and secures the AWS Health Dashboard platform, including the consoles, APIs, backend data collection, and integration with AWS internal health systems. AWS is responsible for generating and publishing service health events, maintaining the infrastructure that gathers status information, and ensuring the dashboard is available according to its service design. AWS also patches and maintains the underlying physical infrastructure, networks, hypervisors, and managed runtime components that deliver the console and APIs.

**Customer responsibilities:** The customer is responsible for viewing and acting on health events, configuring integrations such as notifications through related services, and using the information to adjust their architectures or operations. Customers must manage IAM access to AWS Health data, define which users or roles can see health information, and interpret events in the context of their own workloads. Customers also remain responsible for the configuration, resilience, and recovery of their applications and resources when an AWS Health event is reported.

**Patching responsibilities:** AWS handles patching of the physical infrastructure, networking, hypervisors, and the managed application platform that runs the AWS Health Dashboard. There is no customer-managed guest operating system or runtime inside AWS Health itself, so customers do not patch the service. Customers continue to patch and maintain the operating systems, runtimes, libraries, and applications of their own AWS resources (such as Amazon EC2 instances or containers) that might be affected by events reported through AWS Health Dashboard.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Organizations
- AWS Support
- Amazon EventBridge

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Operations engineer"]
    HD["AWS Health Dashboard"]
    EB["Amazon EventBridge (rules)"]
    CW["Amazon CloudWatch (monitoring dashboards)"]
    SNS["Amazon SNS (notifications)"]
    WRK["Operations runbooks / incident tools"]

    U --> HD
    HD --> EB
    EB --> SNS
    EB --> CW
    SNS --> WRK
```

## 💡 Top 5 Features

- Provides a central view of AWS service health and account-specific events that may impact your resources.
- Shows historical and current health events to help understand when and how issues affected your account.
- Integrates with identity and access management so that only authorised users can see account-specific health information.
- Supports programmatic access through APIs so events can be integrated into existing monitoring or incident management tools.
- Can be integrated with event routing services so you can trigger alerts or workflows when new health events occur.

## ✅ Top 5 Use Cases

- Monitoring current AWS service status to understand whether a regional issue might be affecting your applications.
- Giving operations and support teams visibility into account-specific events such as maintenance notifications or resource issues.
- Feeding AWS health events into existing incident management tools so teams can coordinate response activities.
- Supporting communication with stakeholders during outages by providing an authoritative view of AWS service impact and timelines.
- Reviewing past AWS health events to support post-incident reviews and planning for additional resilience in architectures.

## 🏗 Architecture Placement

AWS Health Dashboard operates at the AWS account level and exposes information through the console and APIs, rather than running inside a VPC. Users, operations tools, or automation typically query it or receive events routed through other AWS services. It does not process application traffic directly; instead, it provides status and event information about AWS services and your resources that other monitoring and notification components can consume. It is commonly used alongside monitoring dashboards and alerting systems to give context on AWS-related issues.

## 🌍 5 Real-World Examples

- A retail company’s operations team uses AWS Health Dashboard during a regional service disruption to confirm scope and plan traffic failover using their existing architecture.
- A healthcare provider subscribes to account-specific health information to be notified of upcoming maintenance on managed database services that host patient applications.
- A financial services organisation integrates AWS Health events into its incident management tool to automatically create tickets when critical AWS issues affect production accounts.
- A media streaming platform reviews historical AWS Health events after a major incident to refine its multi-region resilience strategy.
- A public sector agency uses AWS Health Dashboard to keep leadership informed about AWS platform events that may affect availability of citizen-facing portals.

## 🎓 AWS Exam Clues

- Scenario mentions needing AWS-generated information about service status or account-specific events that may impact resources.
- Requirement to see both general AWS service health and how those events affect a particular account.
- Need for operational teams to monitor AWS-impacting issues without deploying additional monitoring software.
- Desire to integrate AWS health information into existing alerting or incident management workflows using AWS-native events or APIs.
- Distinguish from CloudWatch: CloudWatch monitors metrics and logs from your resources, while AWS Health Dashboard reports AWS service and account health information.

## 📝 Quick Revision

> AWS Health Dashboard provides visibility into the health of AWS services and your specific AWS resources, accessible via console and APIs. Use it when you need to understand how AWS platform events may impact your workloads and to support operational decision-making. Access is controlled through IAM, and there are no direct resource usage charges for viewing the dashboard, though related notification or integration services may incur costs.

## 🏷 Keywords

`service health` • `account-specific events` • `maintenance notifications` • `AWS service status` • `incident response` • `operations visibility` • `health events API` • `status dashboard` • `event integration` • `IAM access control` • `historical health data` • `multi-account monitoring`
