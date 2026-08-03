# AWS IoT 1-Click

`AWS IoT 1-Click is a managed service that maps simple device events (for example, a button press) to AWS Lambda functions. It provides a console and API to register devices, define projects, and configure which Lambda function is invoked when a device event occurs. It typically sits at the edge-to-cloud boundary to convert low-complexity device actions into serverless workflows.`

## 🗂 Resource Category

Internet of Things • Application Integration

## 🧠 Exam Memory Hook

> **Think: "Simple device button + direct Lambda invoke = AWS IoT 1-Click"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and scales the IoT 1-Click control plane, API endpoints, and service platform, and secures and maintains the underlying physical infrastructure and managed service runtime. AWS is responsible for patching and maintaining the underlying hardware, networking, and the managed service components that run the 1-Click control plane. AWS provides the service APIs, console experience, and availability of the managed endpoints.

**Customer responsibilities:** The customer configures device registration, device metadata, projects, and mappings from devices to Lambda functions; writes and deploys the invoked Lambda functions and any backend services; configures IAM permissions and resource policies; monitors device events and application logs; and manages device firmware and on-device credentials. The customer must also implement application-level security, data handling, and monitoring, and any remediation or automation triggered by device events.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and the managed service platform that implements AWS IoT 1-Click. Patching of guest operating systems or hypervisors is not applicable to customers using the managed 1-Click service; AWS manages those layers. Customers are responsible for patching and updating their own Lambda function code, application libraries and dependencies, and any firmware or software running on the physical devices themselves.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    D["Physical button device"]
    I1C["AWS IoT 1-Click"]
    L["AWS Lambda"]
    BE["Backend service"]
    CW["Amazon CloudWatch"]
    D --> I1C
    I1C --> L
    L --> BE
    L --> CW
```

## 💡 Top 5 Features

- Maps simple device events (for example, button presses) directly to AWS Lambda functions.
- Console and API to register and manage devices, device types, and projects.
- Lightweight device-to-cloud event model for low-complexity, single-action devices.
- Integrates with IAM for access control and uses the AWS API surface for automation.
- Event delivery is driven by the service control plane with minimal device-side logic required.

## ✅ Top 5 Use Cases

- Triggering an immediate serverless workflow from a physical button for remote assistance in healthcare facilities.
- Allowing field workers to report status or request help by pressing simple devices that invoke backend automation.
- Providing retail staff with a one-press restock notification workflow that invokes inventory backend services.
- Enabling an elderly assistance pendant to invoke an alert and notification workflow with minimal device firmware.
- Allowing a manufacturing operator to flag equipment for maintenance by pressing a simple device that creates a ticketing workflow.

## 🏗 Architecture Placement

AWS IoT 1-Click sits at the edge-to-cloud boundary as a managed entry point for simple, single-action devices and receives device events which it maps to Lambda functions. Devices or device gateways send events to the 1-Click service, which invokes configured Lambda functions that then call backend services or databases. It is an account-level regional service that relies on IAM for access control and is monitored using CloudWatch or the logs produced by the invoked Lambda functions.

## 🎯 Commonly Used With

```
- AWS Lambda
- AWS Identity and Access Management
- Amazon CloudWatch
- Amazon SNS
- AWS IoT Core
```

## 🌍 5 Real-World Examples

- A healthcare facility uses button devices in patient rooms to invoke a Lambda-based alert workflow that notifies staff and logs the event for follow-up.
- A retail store places shelf-reorder buttons that, when pressed, trigger a Lambda function to create a restock request in the inventory backend.
- A logistics field team uses simple devices to mark a delivery exception, invoking serverless processing that records the incident and notifies coordinators.
- An assisted-living residence issues pendant buttons to residents that trigger a notification workflow to on-site staff and emergency contacts.
- A factory equips operators with one-press devices to flag machinery for maintenance and automatically create a maintenance ticket in the operations system.

## 🎓 AWS Exam Clues

- Use when simple physical devices need to trigger serverless workflows with minimal device-side logic.
- Choose AWS IoT 1-Click when device events map directly to Lambda functions rather than continuous telemetry processing.
- For high-volume telemetry, consider AWS IoT Core instead of 1-Click because 1-Click targets single-action devices.
- Access control and authorization for 1-Click resources and invoked functions are managed through IAM policies and roles.
- Monitoring and operational visibility rely on CloudWatch and the logging of the Lambda functions invoked by the service.

## 📝 Quick Revision

> AWS IoT 1-Click maps simple device actions (like button presses) to AWS Lambda to trigger serverless workflows. Use it for low-complexity devices where the device only needs to invoke a predefined action; plan for device provisioning, IAM permissions, Lambda code maintenance, and monitoring.

## 🏷 Keywords

`one-click device` • `device projects` • `device types` • `device registry` • `Lambda triggers` • `button devices` • `device event mapping` • `device activation` • `console API` • `IAM policies` • `CloudWatch metrics` • `event-driven IoT`
