# Amazon Elastic Transcoder

`A regional, AWS-managed file-based media transcoding service that converts media files stored in Amazon S3 into formats required by playback devices and streaming workflows. It operates by running jobs submitted to pipelines where jobs reference input and output S3 buckets, presets, and notifications. It typically sits between S3 (ingest) and downstream delivery or processing systems in a media-processing architecture.`

## 🗂 Resource Category

Storage • Application Integration

## 🧠 Exam Memory Hook

> **Think: "File uploads to S3 + simple managed presets and pipelines for file-based transcoding = Amazon Elastic Transcoder"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the underlying service platform, compute, storage, networking used by the Elastic Transcoder service, and the service control plane. AWS secures and patches the physical infrastructure and the managed runtime that runs the Elastic Transcoder service. AWS is responsible for availability of the managed platform according to the service model and for operational management of the service endpoints.

**Customer responsibilities:** The customer configures pipelines, jobs, input and output S3 buckets, IAM roles and policies, presets, and notification targets; the customer secures access to S3 objects and IAM credentials, monitors job status and CloudWatch metrics, and handles content lifecycle and encryption keys. The customer is responsible for job content correctness, media asset management, and any post-processing or distribution configuration outside the service.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and the managed service runtime that implements Elastic Transcoder. The customer patches and maintains any client-side software, application servers, libraries, packaged dependencies, and code that submit jobs or consume outputs. If the customer uses EC2 instances, containers, or other compute to orchestrate or post-process, those guest OS and runtime patching responsibilities remain with the customer.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Client or application"]
    S3IN["Amazon S3 (input media)"]
    ET["Amazon Elastic Transcoder"]
    S3OUT["Amazon S3 (output assets)"]
    SNS["Amazon Simple Notification Service"]
    LAMB["AWS Lambda (post-process)"]
    U --> S3IN
    S3IN --> ET
    ET --> S3OUT
    ET --> SNS
    SNS --> LAMB
```

## 💡 Top 5 Features

- Managed pipelines that queue and execute transcoding jobs referencing input and output S3 buckets.
- Support for system presets and custom presets to define output codecs, containers, and encoding settings.
- Job notifications that publish job state changes to Amazon Simple Notification Service for downstream automation.
- Automatic generation of thumbnails and image sprites as part of transcoding jobs.
- Integration with Amazon S3 for input and output asset storage and with IAM for access control.

## ✅ Top 5 Use Cases

- On-upload file-based transcoding where uploaded media in S3 is converted to web and mobile delivery formats automatically.
- Creating thumbnails and preview images for video libraries as part of a content ingestion pipeline.
- Preparing file assets for adaptive-bitrate streaming by producing HLS (and other common) renditions stored in S3.
- Batch or scheduled transcoding of large archives stored in S3 to normalize formats for long-term delivery or processing.
- Triggering automated post-processing workflows by publishing job notifications to SNS and invoking Lambda functions.

## 🏗 Architecture Placement

Amazon Elastic Transcoder is a regional, file-based media transcoding service that normally receives references to media objects in Amazon S3 and writes transcoded outputs back to S3. Applications or upload clients place media into input buckets and submit jobs to Elastic Transcoder pipelines; the service then notifies downstream systems (for example via SNS) and stores results in output buckets for distribution or further processing. It is not a live streaming encoder; it is used for on-demand, file-based workflows.

## 🎯 Commonly Used With

```
- Amazon S3
- AWS Identity and Access Management
- Amazon CloudWatch
- Amazon Simple Notification Service
- AWS Lambda
```

## 🌍 5 Real-World Examples

- A media company uploads raw footage to an S3 ingest bucket and uses Elastic Transcoder pipelines to produce MP4 and HLS renditions stored in S3 for web and mobile playback.
- An online education platform generates thumbnail images and web-optimized MP4 videos from instructor uploads to S3 to display in course listings.
- A news organisation automates transcoding of uploaded camera clips to standardized delivery formats and sends notifications to downstream editorial systems for review.
- A retailer converts supplier product videos into web-optimized formats and thumbnails stored in S3 for e-commerce catalog pages.
- A government archive batch-transcodes legacy video files stored in S3 into standardized formats for long-term digital preservation and web access.

## 🎓 AWS Exam Clues

- Used when you need a simple, managed file-based transcoding pipeline that reads from and writes to Amazon S3.
- Jobs require IAM roles that grant Elastic Transcoder access to input and output S3 buckets and notification targets.
- Elastic Transcoder publishes job status to SNS so you can automate post-processing with Lambda or other consumers.
- For advanced broadcast or feature-rich file workflows, consider AWS Elemental MediaConvert as a complementary option.
- Elastic Transcoder operates regionally and uses pipelines and presets to control job queuing and output settings.

## 📝 Quick Revision

> Amazon Elastic Transcoder is a managed, file-based transcoding service that converts media in S3 using pipelines and presets, then stores outputs in S3 and notifies via SNS. Use it for simple on-demand or batch file transcoding; production considerations include IAM access to S3, monitoring job metrics in CloudWatch, and choosing presets or custom settings that match delivery requirements.

## 🏷 Keywords

`presets` • `pipelines` • `jobs` • `input bucket` • `output bucket` • `thumbnails` • `HLS` • `MP4` • `job notifications` • `IAM role` • `adaptive bitrate` • `Amazon S3`
