# Amazon Rekognition

`Amazon Rekognition is an API-based image and video analysis service that provides pre-trained and custom model inference for objects, scenes, faces, text, and content moderation. It operates as a regional managed service that accepts images or video (direct API calls, S3 objects, or Kinesis Video Streams) and returns detection and metadata results. It typically fits in architectures where application components, ingestion pipelines, or event-driven processors send media to Rekognition and store or act on the returned labels and metadata.`

## 🗂 Resource Category

Artificial Intelligence and Machine Learning • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Image/video analysis API + pre-trained and custom models + S3/Kinesis input = Amazon Rekognition"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the managed Rekognition service platform, including the underlying physical infrastructure, networking, service control plane, managed runtime, and service APIs, and is responsible for patching and securing that infrastructure and platform.

**Customer responsibilities:** The customer configures access controls, IAM policies, VPC endpoints where applicable, submits media data and training images for Custom Labels, secures and retains input/output data (for example in Amazon S3), monitors usage and costs, designs application-level remediation or workflows, and ensures compliance with legal and privacy requirements.

**Patching responsibilities:** AWS patches the physical infrastructure, the hypervisor layer, and the managed service runtime and platform components that run Rekognition. Customer patching responsibilities for guest operating systems and hypervisors are not applicable because Rekognition is a managed API service; the customer remains responsible for patching any EC2 instances, containers, or other compute they run to integrate with Rekognition, and for patching application libraries, dependencies, and customer-deployed code used to call the service or process results.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Client application"]
    S3["Amazon S3 (uploads)"]
    L["AWS Lambda"]
    RK["Amazon Rekognition"]
    DB["Amazon DynamoDB"]
    SNS["Amazon Simple Notification Service"]
    U --> S3
    S3 --> L
    L --> RK
    RK --> DB
    RK --> SNS
```

## 💡 Top 5 Features

- Pre-trained image and video label detection for objects and scenes in media assets.
- Face detection, facial analysis, face comparison, and face collection-based search (face search).
- Text-in-image OCR detection to extract printed text from images and video frames.
- Content moderation APIs that return labels for potentially explicit or unsafe content.
- Asynchronous video analysis APIs for processing large video files and returning job results via notifications.

## ✅ Top 5 Use Cases

- Automated moderation of user-generated images and videos by detecting explicit or unsafe content and triggering review workflows.
- Indexing and metadata extraction for media assets (labels, faces, text) to support search and media management systems.
- Building identity verification or watchlist matching workflows using face comparison and face collections with application-level controls and auditing.
- Retail and inventory analysis by detecting products, shelf placement, and object counts from images or video for operational insights.
- Video analytics for security or operations by processing continuous streams or recorded video and sending detection events to downstream processing systems.

## 🏗 Architecture Placement

Amazon Rekognition sits as a regional, API-driven ML inference service in the application tier and is normally invoked by application servers, Lambda functions, or stream processors. Common data flows include direct SDK/API calls, objects stored in Amazon S3, or frames delivered from Kinesis Video Streams; results are typically persisted to databases or used to trigger notifications and downstream workflows. When processing large video files, Rekognition’s asynchronous APIs are used and notifications (SNS/SQS/EventBridge) typically coordinate job completion.

## 🎯 Commonly Used With

```
- Amazon S3
- AWS Lambda
- AWS Identity and Access Management
- Amazon CloudWatch
- Amazon Simple Notification Service
```

## 🌍 5 Real-World Examples

- A media company automatically extracts labels and faces from uploaded video to populate searchable metadata for their content catalog, improving content discoverability.
- An online marketplace runs content-moderation checks on seller image uploads to detect prohibited items and route suspect content to human review, helping enforce policy compliance.
- A retail operations team analyses in-store camera feeds to detect product placement and stock issues, integrating detection events with inventory systems for operational response.
- A security operations center uses face search against an authorized face collection to assist access control workflows while recording audit logs for investigation.
- A logistics provider detects and extracts text from photos of shipping labels to automate parcel routing and exception handling in the delivery pipeline.

## 🎓 AWS Exam Clues

- Choose Rekognition when you need API-based image/video analysis using pre-trained or user-trained models rather than building and hosting custom computer-vision models.
- Consider Rekognition Custom Labels when pre-trained labels don’t meet requirements and you need to train a model with your own labeled images.
- For large or streaming video, prefer Rekognition’s asynchronous video APIs and integrate SNS/SQS/EventBridge for job notifications and orchestration.
- Protect sensitive image or video data with IAM, encryption at rest (S3), VPC endpoints, and appropriate data-retention and access logging controls.
- Rekognition results are inference outputs; treat accuracy, bias, and legal/privacy considerations as application-level responsibilities and validate outputs before automated enforcement.

## 📝 Quick Revision

> Amazon Rekognition is a regional managed API for image and video analysis offering pre-trained and custom label models for face, object, text, and moderation detection. Use it when you need inference as a service integrated with S3, Kinesis Video Streams, Lambda, and event-driven workflows, and consider data residency, access control, and inference accuracy when designing production pipelines.

## 🏷 Keywords

`face detection` • `face search` • `custom labels` • `object detection` • `text detection` • `content moderation` • `label detection` • `video analysis` • `asynchronous jobs` • `synchronous APIs` • `Amazon S3 integration` • `Kinesis Video Streams`
