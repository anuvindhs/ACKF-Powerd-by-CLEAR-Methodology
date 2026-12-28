# AWS IoT Core

`AWS IoT Core is a managed cloud service that lets you securely connect IoT devices to AWS and other devices. It provides message brokering, device identity, and rules to route device data to other AWS services. It typically sits between physical devices in the field and backend applications, analytics, or storage in AWS.`

## 🗂 Resource Category

Internet of Things • Application Integration

## 🧠 Exam Memory Hook

> **Think: "Securely connect and message IoT devices at scale = AWS IoT Core"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying infrastructure, control plane, and managed messaging and device registry platform for AWS IoT Core. AWS manages the scalability, availability characteristics, and durability of the IoT Core service endpoints, including the device gateway and message broker. AWS patches and maintains the physical hardware, networking, hypervisor, and the managed service software that implements the IoT control plane and data plane components.

**Customer responsibilities:** The customer defines IoT things, certificates, and policies, and controls which devices can connect and what actions they can perform. The customer designs topics, message formats, and AWS IoT Core rules, and decides which downstream AWS services receive and process device data. The customer secures device firmware and operating systems, manages device-side credentials, and monitors IoT usage, logs, and security posture using AWS and non-AWS tools. The customer must also implement business logic, analytics, and storage in other services and ensure compliance with organisational and regulatory requirements.

**Patching responsibilities:** AWS patches the physical servers, networking gear, storage, virtualization layers, and the managed IoT Core platform components that provide messaging, device gateway, registry, and rules engine. There is no customer-accessible guest operating system within AWS IoT Core itself, so OS-level patching inside the service is not applicable. The customer is responsible for patching device firmware and operating systems on IoT devices, as well as any compute services they use with IoT data, such as Amazon EC2 instances, containers, or serverless functions where they own the application code and dependencies.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon Kinesis Data Firehose
- Amazon S3
- Amazon DynamoDB
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    D["IoT devices (sensors, gateways)"]
    G["AWS IoT Core (device gateway & message broker)"]
    R["AWS IoT Core (rules engine)"]
    L["AWS Lambda (event processing)"]
    F["Amazon Kinesis Data Firehose (stream delivery)"]
    S3["Amazon S3 (data lake)"]
    DB["Amazon DynamoDB (device state)"]
    APP["Backend apps & dashboards"]
    CW["Amazon CloudWatch (metrics & logs)"]

    D --> G
    G --> R
    R --> L
    R --> F
    R --> DB
    F --> S3
    L --> APP
    G --> CW
    R --> CW
    L --> CW

    APP --> DB
    APP --> S3
```

## 💡 Top 5 Features

- Supports secure device connectivity using protocols such as MQTT and HTTPS so many different IoT devices can connect to AWS endpoints.
- Provides device identities, authentication, and authorization using X.509 certificates and AWS IoT policies so each device can have fine-grained access control.
- Includes a rules engine that can filter, transform, and route device messages in near real time to other AWS services without custom integration code.
- Maintains device shadow documents to store and synchronize device state between physical devices and cloud applications when devices are offline or online.
- Integrates with AWS security and monitoring services so you can log activity, monitor metrics, and apply additional IoT-focused security controls across fleets of devices.

## ✅ Top 5 Use Cases

- Connecting fleets of sensors or embedded devices to securely send telemetry data into AWS for storage, analytics, or monitoring.
- Implementing remote monitoring and control of industrial equipment by synchronizing desired and reported state with device shadows.
- Building smart home or smart building solutions where many small devices publish events to cloud-based applications via MQTT topics.
- Feeding device data streams into analytics or machine learning pipelines by routing messages to streaming and storage services through IoT Core rules.
- Creating alerting and automation flows that trigger serverless functions when specific sensor readings or device events are received on certain topics.

## 🏗 Architecture Placement

AWS IoT Core typically sits at the edge of an AWS architecture between internet-connected devices and backend AWS services, acting as the secure entry point for device data. Devices initiate connections to the IoT Core device gateway and publish or subscribe to topics, while the IoT rules engine routes messages to services such as compute, storage, or analytics. Cloud applications can also interact with device shadows and topics through AWS SDKs or APIs to monitor and control devices. It operates as a regional managed service that integrates with account-level security and logging services.

## 🌍 5 Real-World Examples

- A manufacturing company connects factory sensors through AWS IoT Core to monitor equipment health and reduce unplanned downtime by reacting faster to abnormal readings.
- A utility provider uses AWS IoT Core to ingest data from smart meters and route it to billing and analytics systems for usage-based invoicing and forecasting.
- A hospital system connects medical monitoring devices via AWS IoT Core so central dashboards can see near real-time patient metrics and escalate when thresholds are breached.
- A logistics company tracks refrigerated containers using IoT devices that publish temperature and location data to AWS IoT Core, enabling proactive handling of at-risk shipments.
- A commercial building operator uses AWS IoT Core to connect HVAC and lighting controllers, allowing central optimization of energy usage based on occupancy and schedules.

## 🎓 AWS Exam Clues

- Scenario mentions millions of small devices or sensors securely sending telemetry to AWS over MQTT or HTTPS with identities per device.
- Requirement is to route IoT device messages directly to services like Amazon S3, AWS Lambda, or Amazon DynamoDB using configurable rules rather than custom broker code.
- Need to synchronize desired and reported state for intermittently connected devices so cloud apps can read or update device settings even when devices are offline.
- Discussion of managing certificates and fine-grained policies attached to individual IoT devices instead of users or roles points toward AWS IoT device identities.
- Reference to an IoT message broker or device gateway managed by AWS, separating device connectivity from backend compute and storage services.

## 📝 Quick Revision

> AWS IoT Core is a managed service for securely connecting, authenticating, and messaging IoT devices with AWS backend services. Use it when you need scalable, cloud-based device connectivity and routing without building and operating your own MQTT or HTTPS broker. Focus on how it integrates with IAM-style policies, certificate-based security, and downstream services where storage and compute usage will largely drive costs.

## 🏷 Keywords

`MQTT` • `device gateway` • `device shadow` • `IoT rules engine` • `X.509 certificates` • `IoT policies` • `publish/subscribe topics` • `telemetry ingestion` • `device registry` • `fleet connectivity` • `state synchronization` • `sensor data`
