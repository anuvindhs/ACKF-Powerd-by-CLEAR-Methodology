# AWS IoT Device Defender

`AWS IoT Device Defender is a managed security service that audits IoT configurations and detects abnormal device behaviour. It operates by collecting telemetry and configuration data (when configured) and evaluating that data against audit checks and behavioural security profiles. It normally sits alongside AWS IoT Core to provide fleet-level security monitoring and findings for IoT deployments.`

## 🗂 Resource Category

Security, Identity, and Compliance • Internet of Things

## 🧠 Exam Memory Hook

> **Think: "IoT fleet security + per-device audit and anomaly detection = AWS IoT Device Defender"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the Device Defender control plane, APIs, telemetry processing back-end, and the managed service infrastructure that performs audits and behavioral analysis. AWS secures and maintains the service platform, the hosted detection engines, and the storage used by the service. AWS provides console, SDK, and API access and ensures the service software and managed runtime are updated.

**Customer responsibilities:** The customer configures audit checks, security profiles, monitored metrics, thing groups, and alerting destinations; grants IAM permissions for Device Defender operations; and defines remediation workflows. The customer is responsible for securing device credentials, provisioning, firmware and OS patching on devices, device-side logging configuration, and responding to findings. The customer must also monitor findings, tune detection thresholds/security profiles, and integrate Device Defender alerts into incident response and automation.

**Patching responsibilities:** AWS patches the underlying physical infrastructure and the managed service platform, including the service runtime and control plane. AWS is responsible for hypervisor and host-level patching where applicable. The customer patches and maintains the guest operating system, device firmware, runtimes, application libraries, dependencies, and customer-deployed applications on their IoT devices. Device Defender is a detection and audit service and does not patch devices; remediation must be implemented by the customer or via separate automation.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DEV["IoT devices"]
    IOT["AWS IoT Core"]
    DEF["AWS IoT Device Defender"]
    CW["Amazon CloudWatch"]
    LMB["AWS Lambda"]
    DEV --> IOT
    IOT --> DEF
    DEF --> CW
    CW --> LMB
```

## 💡 Top 5 Features

- Fleet audit checks that evaluate device and IoT configuration against configurable best-practice rules.
- Behavioral monitoring that compares device telemetry to security profiles and flags anomalies.
- Per-thing and per-thing-group monitoring and reporting of findings and metrics.
- APIs and console views that surface findings, metrics, and audit results for operational review.
- Integration points for exporting findings and metrics to alerting and automation systems such as CloudWatch and Lambda.

## ✅ Top 5 Use Cases

- Detecting compromised or misbehaving devices by identifying deviations from expected telemetry patterns.
- Auditing device certificates, policies, and MQTT topic permissions to identify insecure configurations.
- Monitoring large fleets for unusual connection rates, message frequencies, or unexpected ports/protocols.
- Feeding security findings into automated incident response pipelines using CloudWatch events and Lambda.
- Validating fleet compliance with security baselines during onboarding and after configuration changes.

## 🏗 Architecture Placement

Device Defender is a regional, account-level security monitoring and auditing service that receives telemetry and configuration data (when enabled) from AWS IoT Core and related IoT services. It evaluates data against audit checks and security profiles and produces findings and metrics that are consumed by monitoring and automation tools. Findings are typically exported to CloudWatch, EventBridge/CloudWatch Events, or custom automation for remediation. Placement and data flows depend on whether telemetry and logging are configured on devices and in AWS IoT Core.

## 🎯 Commonly Used With

```
- AWS IoT Core
- AWS IoT Device Management
- Amazon CloudWatch
- AWS Lambda
- AWS Identity and Access Management
```

## 🌍 5 Real-World Examples

- A healthcare provider monitors telemetry from patient-wearable devices to detect anomalous connection patterns and surface security findings for clinical engineering teams.
- A retail company audits point-of-sale device certificates and policies to identify misconfigurations before devices are deployed in stores.
- An industrial manufacturer monitors sensor fleets for anomalous message rates that may indicate compromised gateways and triggers maintenance workflows.
- A logistics operator uses Device Defender findings to feed automated workflows that isolate suspicious trackers and notify security staff.
- A utilities provider audits device provisioning and certificate rotation practices to ensure devices meet operational security baselines.

## 🎓 AWS Exam Clues

- Choose Device Defender when the requirement is per-device or fleet-level IoT audit and behavioural detection rather than network intrusion prevention.
- Use Device Defender for continuous compliance checks of device certificates, policies, and configuration against best-practice rules.
- Device Defender detects and reports issues; remediation requires separate automation or manual intervention (for example, Lambda or Systems Manager where applicable).
- Device Defender depends on telemetry/configuration data from AWS IoT Core and Thing registry entries to evaluate fleet posture.
- Operational planning must include tuning security profiles, defining audit checks, and integrating findings with alerting and incident response.

## 📝 Quick Revision

> AWS IoT Device Defender provides managed audit and behavioural detection for IoT fleets by evaluating telemetry and configurations against security profiles and checks. Use it when you need per-thing monitoring, audit reporting, and findings export; plan for device-side patching, remediation automation, and integration with CloudWatch/Lambda.

## 🏷 Keywords

`device audit` • `audit checks` • `behavioral detection` • `security profiles` • `findings` • `fleet monitoring` • `thing groups` • `certificate monitoring` • `telemetry metrics` • `CloudWatch integration` • `Lambda automation` • `incident response`
