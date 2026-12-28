# Amazon Rekognition

`Amazon Rekognition is a managed computer vision service that analyzes images and videos using pretrained machine learning models. It can detect objects, people, text, activities, inappropriate content, and faces without customers having to build or train their own models. Applications typically send images or videos to Rekognition through an API and then use the analysis results in their workflows or user experiences.`

## 🗂 Resource Category

Artificial Intelligence and Machine Learning

## 🧠 Exam Memory Hook

> **Think: "Image or video analysis with prebuilt ML models = Amazon Rekognition"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying infrastructure, storage, and managed machine learning platform that powers Amazon Rekognition. AWS manages and updates the pretrained computer vision models, scaling, and service APIs, and applies security patches to the service software and infrastructure. AWS is responsible for protecting the AWS global network and data centers where Rekognition runs, and for providing access controls that customers can configure.

**Customer responsibilities:** The customer is responsible for deciding which images or videos to send to Rekognition, configuring which analysis features to use, and handling the results in their applications or business processes. Customers configure IAM permissions, encryption settings where applicable, logging, data retention in their own storage, and access controls around any media or results data. The customer must ensure legal and policy compliance, including obtaining any required user consent for facial recognition or biometric-like processing when using Rekognition features. Customers also need to monitor usage, costs, and security posture through AWS tools and their own governance processes.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, operating systems, and managed Rekognition service components, including the underlying ML models and runtimes. There is no customer-managed operating system or runtime layer inside the Rekognition service itself. Customers patch any client applications, libraries, SDKs, and systems that call Rekognition, and control updates to any code that processes or stores analysis results. If Rekognition is used with other services such as Amazon EC2 or AWS Lambda, the customer remains responsible for patching those compute environments according to their respective shared responsibility models.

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
    U["User application (web or mobile)"]
    API["Backend API (e.g., AWS Lambda or Amazon API Gateway)"]
    S3["Amazon S3 (image and video storage)"]
    KVS["Amazon Kinesis Video Streams (live video)"]
    REK["Amazon Rekognition"]
    DB["Database or search index"]
    CW["Amazon CloudWatch (logs and metrics)"]

    U --> API
    API --> S3
    API --> KVS
    S3 --> REK
    KVS --> REK
    REK --> API
    REK --> DB
    API --> DB
    API --> CW
    REK --> CW
```

## 💡 Top 5 Features

- Pretrained image analysis that can detect objects, scenes, and activities in images without customers building or training their own models.
- Face analysis capabilities that can detect faces and return attributes such as estimated age range, emotions, and face landmarks when enabled.
- Face comparison and face search features that can compare a face in an image with another image or with a collection of stored face feature vectors.
- Content moderation analysis for images and videos that can flag potentially inappropriate or unsafe visual content based on built-in categories.
- Text detection in images, which can recognize and extract words and lines of text from photos and scanned images for further processing.

## ✅ Top 5 Use Cases

- Automating image tagging and categorization in a digital asset library by detecting objects and scenes to make media easier to search and organize.
- Implementing face-based user verification or check-in workflows, where uploaded photos are compared against a stored face collection for a controlled application use case.
- Screening user-generated photos and videos for potentially inappropriate or restricted content before publishing them on a website or mobile app.
- Extracting text from images of signs, forms, or product labels to support search, compliance checks, or downstream data processing workflows.
- Analyzing surveillance or operational camera feeds for specific objects or activities and then triggering alerts or workflows using other AWS services.

## 🏗 Architecture Placement

Amazon Rekognition typically sits behind application or backend logic as an API that analyzes images and videos stored in services such as Amazon S3 or streamed from Amazon Kinesis Video Streams. Client applications or backend services send media references or media data to Rekognition and receive structured analysis results, such as detected labels or face attributes. Those results are then stored in databases, search indexes, or used directly in real-time decisions or user experiences. Rekognition operates as a regional managed service that integrates with other AWS services through SDKs, APIs, and event-driven architectures.

## 🌍 5 Real-World Examples

- A retail company stores product photos in Amazon S3 and uses Amazon Rekognition to automatically tag each image with detected objects so staff and customers can search the catalog more easily.
- A transportation provider uses Amazon Rekognition to monitor camera feeds for specific vehicle types in restricted areas and then triggers alerts through other AWS services when they are detected.
- A media-sharing platform analyzes uploaded photos with Amazon Rekognition content moderation to help identify potentially inappropriate material before it becomes visible to other users.
- A financial services organization uses Amazon Rekognition text detection on scanned document images to extract key information and pass it into downstream verification workflows.
- An education provider uses Amazon Rekognition to categorize large collections of lecture screenshots and whiteboard images by topic, making them easier for students to find in a learning portal.

## 🎓 AWS Exam Clues

- The scenario mentions needing automatic analysis of images or videos for objects, faces, text, or content moderation without building custom machine learning models.
- There is a requirement to detect or compare human faces in images for identification-like workflows within an application, subject to appropriate permissions and governance.
- A question describes moderating or filtering user-uploaded photos or videos for potentially inappropriate content before showing them publicly.
- The requirement is to extract text directly from images, such as signs or documents, and use that text in an application or indexing pipeline, not full document layout understanding.
- The scenario focuses on computer vision and visual media analysis, which distinguishes Amazon Rekognition from text-focused services or general-purpose model services like Amazon Comprehend.

## 📝 Quick Revision

> Amazon Rekognition is a managed computer vision service for analyzing images and videos using pretrained AWS machine learning models. Use it when you need object, face, text, or content moderation analysis without building your own ML pipeline. Access is controlled with IAM, and costs are typically driven by the number and type of images or video segments analyzed.

## 🏷 Keywords

`computer vision` • `image analysis` • `video analysis` • `label detection` • `face detection` • `face comparison` • `face search` • `content moderation` • `text in image` • `Kinesis Video Streams` • `pretrained ML model` • `user-generated content`
