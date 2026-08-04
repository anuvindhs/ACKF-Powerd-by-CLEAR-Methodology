# Amazon Kinesis Video Streams

`Amazon Kinesis Video Streams is a managed service for ingesting, storing, and consuming video and audio streams from connected devices and applications. It operates by accepting media from producer SDKs or APIs, storing media as time-ordered fragments, and exposing APIs for playback and consumer applications or analytics. It typically sits between camera or device producers and downstream consumers such as analytics, transcoding, or archival systems.`

## 🗂 Resource Category

Internet of Things • Analytics

## 🧠 Exam Memory Hook

> **Think: "Live or recorded video ingestion + producer SDKs + analytics consumers = Amazon Kinesis Video Streams"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the underlying service control plane, regional API endpoints, service platform, storage infrastructure, networking infrastructure, and the managed runtime that implements ingestion, fragment storage, playback endpoints, and consumer APIs. AWS is responsible for the durability and availability of the service infrastructure, physical data center hardware, and patching of the service platform and underlying operating systems used by the managed service. AWS provides integration points and metrics (for example, CloudWatch metrics) but does not operate customer consumer applications or third-party analytics.

**Customer responsibilities:** The customer configures streams, access control (IAM policies and resource policies), encryption settings (KMS keys), retention and lifecycle settings, producer implementations (device firmware or SDK usage), and consumer applications that read or process media. Customers are responsible for monitoring usage and metrics, implementing authentication and authorization for consumers and producers, designing consumer scaling, exporting or archiving media if required, and securing any client devices or applications that produce or consume streams.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed service platform, including the operating systems and runtimes that host the Kinesis Video Streams control plane and storage service. The customer patches and maintains device firmware, producer application code, runtime libraries and dependencies used by their producers and consumers, and any applications they deploy to process media. Patching the hypervisor is managed by AWS as part of infrastructure responsibilities; guest OS patching is not applicable to customers for the managed service, but is applicable for customer-managed hosts that run producer or consumer software.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DEV["Camera or IoT device (producer)"]
    KVS["Amazon Kinesis Video Streams"]
    LAMBDA["AWS Lambda (consumer)"]
    REK["Amazon Rekognition Video"]
    S3["Amazon S3 (archive)"]
    DEV --> KVS
    KVS --> LAMBDA
    KVS --> REK
    LAMBDA --> S3
    REK --> S3
```

## 💡 Top 5 Features

- Managed ingestion of video and audio streams via producer SDKs and APIs.
- Fragmented, time-indexed storage of media that enables frame-level access for consumers.
- Playback and streaming session APIs (for example GetMedia and HLS/DASH session URLs) for real-time and on-demand consumption.
- Support for low-latency two-way media via WebRTC signaling channels.
- Integration points for downstream analytics or processing by consumer applications and services.

## ✅ Top 5 Use Cases

- Real-time video analytics for security or operational monitoring where cameras stream to a managed ingestion and storage layer for downstream processing.
- Live or recorded media ingestion for media workflows that require playback, transcoding, or archival to object storage.
- Two-way, low-latency video interactions (for example WebRTC) between devices and cloud applications for remote assistance or remote control scenarios.
- Compliance or audit recording where time-indexed fragments must be retained and made available to consumer applications for review.
- Edge device video capture where devices use the producer SDK to reliably upload media to cloud consumers for machine learning-based analysis.

## 🏗 Architecture Placement

Amazon Kinesis Video Streams is a regional managed media ingestion and storage service that typically receives media from device or application producers via SDKs or API endpoints. It stores media as fragments and exposes APIs that consumer applications, analytics services, or serverless functions call to read or analyze media. Downstream components commonly archive processed media to object storage or send events and metrics to monitoring services. Placement depends on whether producers are edge devices, on-premises gateways, or cloud applications connecting to regional endpoints.

## 🎯 Commonly Used With

```
- Amazon Rekognition
- AWS Lambda
- Amazon S3
- AWS Identity and Access Management
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A retail chain captures CCTV streams to ingest into a managed stream for loss-prevention analytics and to archive suspicious clips for investigation.
- A broadcast production pipeline ingests live camera feeds into a central stream for automated clipping and editorial workflows before storing masters in object storage.
- An industrial inspection setup sends video from inspection drones to the cloud for automated defect detection and operator review.
- A telemedicine solution records consultation sessions into a managed stream for later clinical review and secure archival with encryption.
- A public transit operator collects dashcam video into streams for incident analysis and to provide evidence for operations teams.

## 🎓 AWS Exam Clues

- Use when you need a managed service to ingest and persist time-ordered video/audio fragments from producers for downstream consumers.
- Look for producer SDKs, GetMedia playback APIs, or HLS/DASH streaming session requirements in the scenario.
- Choose when integration with real-time or batch video analytics (for example computer vision) is required and media must be retained for review.
- Consider consumer scaling and how serverless functions or analytics services will read fragments when assessing architecture and cost.
- Verify security requirements such as KMS encryption, IAM resource policies, and network paths from edge devices to regional endpoints.

## 📝 Quick Revision

> Kinesis Video Streams ingests, stores, and provides frame-level access to video/audio streams using producer SDKs and consumer APIs; use it for managed media ingestion and analytics. In production consider retention costs, encryption and IAM controls, and how consumers scale and read fragments for real-time or batch processing.

## 🏷 Keywords

`Producer SDK` • `GetMedia` • `HLS` • `MPEG-DASH` • `WebRTC` • `Media fragments` • `Time-indexed fragments` • `StreamARN` • `Data retention` • `Real-time analytics` • `KMS encryption` • `CloudWatch metrics`
