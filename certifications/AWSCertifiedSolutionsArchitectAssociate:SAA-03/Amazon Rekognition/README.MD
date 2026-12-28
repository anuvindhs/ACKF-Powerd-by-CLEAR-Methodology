# Amazon Rekognition

`Amazon Rekognition is a managed computer vision service that analyzes images and videos using pretrained machine learning models. It can detect objects, faces, text, unsafe content, and perform face comparison and recognition. Applications typically call it through an API from web, mobile, analytics, and backend services to add visual analysis without building custom models.`

## 🗂 Resource Category

Artificial Intelligence and Machine Learning

## 🧠 Exam Memory Hook

> **Think: "Image or video analysis + no ML model training = Amazon Rekognition"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying infrastructure, storage, networking, and managed computer vision platform that powers Amazon Rekognition. AWS maintains and patches the service control plane, data processing pipeline, pretrained machine learning models, and associated runtimes. AWS is responsible for physical security, hardware lifecycle, and the scalability and availability of the managed Rekognition API endpoints within the shared responsibility model.

**Customer responsibilities:** The customer integrates Rekognition APIs into their applications, decides what images and videos to send, and configures features such as collections, labels, and confidence thresholds. Customers manage IAM policies, encryption settings where applicable, and data handling practices to meet privacy, compliance, and regulatory requirements. Customers also design how detection results are stored, interpreted, and acted on in downstream systems, and they must monitor usage, costs, and access logs.

**Patching responsibilities:** AWS patches the physical infrastructure, operating systems, hypervisors, managed runtimes, and the Rekognition service software and ML models. The customer does not patch the Rekognition platform itself but must patch and maintain any client applications, SDKs, servers, containers, or serverless functions that call Rekognition. There is no guest operating system to manage within Rekognition; OS and runtime patching apply only to the customer's surrounding compute environment such as Amazon EC2, AWS Lambda, or container workloads that integrate with the service.

## 🎯 Commonly Used With

- Amazon S3
- AWS Lambda
- Amazon Kinesis Video Streams
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User app (web or mobile)"]
    APIGW["Amazon API Gateway"]
    LAMBDA["AWS Lambda (backend logic)"]
    S3["Amazon S3 (image storage)"]
    KV["Amazon Kinesis Video Streams (live video)"]
    REK["Amazon Rekognition"]
    DB["Amazon DynamoDB (metadata)"]
    CW["Amazon CloudWatch (logs/metrics)"]

    U --> APIGW
    APIGW --> LAMBDA
    LAMBDA --> S3
    LAMBDA --> KV
    LAMBDA --> REK
    S3 --> REK
    KV --> REK
    REK --> LAMBDA
    LAMBDA --> DB
    LAMBDA --> CW
```

## 💡 Top 5 Features

- Pretrained image and video label detection identifies common objects, scenes, and activities without requiring customers to train models, helping applications understand visual content quickly.
- Face detection and analysis can locate faces in images or video frames and return attributes such as estimated emotions or pose for user experience and monitoring use cases.
- Face comparison and search features can compare a face in an image to another image or to a stored collection to support identity verification workflows where appropriate.
- Text detection in images can read printed text in photos or screenshots, enabling extraction of captions, signage information, or simple document content for downstream processing.
- Unsafe and inappropriate content detection helps flag or filter images and videos against a predefined set of categories to support content moderation workflows.

## ✅ Top 5 Use Cases

- Social or media platforms analyzing uploaded images to automatically tag content with labels so it becomes searchable without manual annotation, supporting large and bursty user traffic.
- Online marketplaces using unsafe content detection to moderate user-submitted product photos, reducing manual review workload while meeting policy and brand safety requirements.
- Access control systems comparing a live captured face image with a stored reference to support step-up verification flows where latency and accuracy are important design constraints.
- Customer service or analytics teams using text detection on screenshots or signage images to extract key strings for routing, search, or reporting when documents are unstructured.
- Smart city or operations monitoring solutions analyzing video streams through Rekognition for face or object detection, then driving alerts or workflows via backend services when thresholds are met.

## 🏗 Architecture Placement

Amazon Rekognition sits as a regional, managed AI service that applications call over HTTPS to analyze images and videos stored in services such as Amazon S3 or streamed through Amazon Kinesis Video Streams. It typically receives requests from backend compute such as AWS Lambda, containers, or Amazon EC2 after user uploads or scheduled processing events. Rekognition returns structured metadata that is then stored in databases or search services and can trigger downstream actions or dashboards. It does not store application data by default beyond what is required for processing and any explicitly configured resources such as face collections.

## 🌍 5 Real-World Examples

- A retail loyalty application uses Amazon Rekognition to verify member photos against stored profiles during high-value transactions, reducing manual checks while keeping latency within user expectations.
- A media sharing platform processes user-uploaded images through Amazon Rekognition to detect unsafe or inappropriate content before publishing, reducing reliance on human moderation queues.
- A transportation hub analyzes security camera feeds using Amazon Rekognition to detect specific objects such as unattended luggage and sends alerts to an operations dashboard.
- An education platform uses Amazon Rekognition text detection to read whiteboard photos uploaded by students and index the extracted text for search within course materials.
- A customer support team uses Amazon Rekognition to automatically detect and label device types in uploaded troubleshooting images, speeding up triage and routing workflows.

## 🎓 AWS Exam Clues

- Scenario mentions adding image or video analysis such as object, face, or unsafe content detection without building or training ML models, pointing to Amazon Rekognition.
- Requirement calls for detecting inappropriate or unsafe user-uploaded images at scale for moderation, which is a strong indicator for Rekognition over generic compute services.
- Question describes comparing a user selfie against a stored reference face to support identity verification, suggesting Rekognition face comparison and collections rather than Amazon Comprehend or Amazon Textract.
- Workload involves analyzing video streams from cameras for face or object detection, especially when Amazon Kinesis Video Streams is mentioned as the ingestion layer, which aligns with Rekognition video APIs.
- Exam text highlights managed, API-driven computer vision with no model training and per-request cost considerations, distinguishing Rekognition from Amazon SageMaker where custom models are built and hosted.

## 📝 Quick Revision

> Amazon Rekognition is a managed computer vision service that provides image and video analysis through APIs using pretrained models. Use it when you need object, face, text, or unsafe content detection without building ML models. Design around data privacy, per-request and per-minute usage costs, and how detection results are stored and acted on in downstream systems.

## 🏷 Keywords

`Computer vision` • `Image analysis` • `Video analysis` • `Label detection` • `Face detection` • `Face search collections` • `Face comparison` • `Content moderation` • `Text in image detection` • `Kinesis Video Streams integration` • `Pretrained ML models` • `API-based inference`
