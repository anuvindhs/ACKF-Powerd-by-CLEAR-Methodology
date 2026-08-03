# Amazon Textract

`Amazon Textract is a managed machine learning service that automatically extracts printed text, handwriting, forms, and tables from scanned documents and images. It provides synchronous and asynchronous API operations that return structured JSON representing detected text, key-value pairs, tables, geometry, and confidence scores. Textract typically sits in document ingestion pipelines, receiving documents from storage or applications and supplying structured data to downstream processing or analytics services.`

## 🗂 Resource Category

Artificial Intelligence and Machine Learning • Analytics

## 🧠 Exam Memory Hook

> **Think: "Scanned documents + OCR and form/table extraction + API integration = Amazon Textract"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Textract service platform and the underlying physical infrastructure, including compute, networking, and the managed runtime that executes document analysis. AWS secures and patches the service control plane and the managed service components, provides APIs, and scales managed capacity for Textract operations. AWS is responsible for the availability and security of the service infrastructure but does not operate or access customer document data except as allowed by customer configuration and AWS policies.

**Customer responsibilities:** The customer configures access controls (IAM policies and roles), supplies input documents (commonly via Amazon S3), configures encryption and storage, monitors job results and errors, validates and post-processes extracted data, and implements retention, compliance, and data protection measures for extracted output. Customers are responsible for integrating Textract with other services, handling retries, and implementing business logic, human review, or additional validation for extraction results.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, hypervisor (where applicable), and the managed service runtime and platform that run Textract. Guest operating system patching is not applicable to customers because Textract is a managed API service. Customers are responsible for patching and maintaining their own application code, libraries, packaged dependencies, and any guest operating systems in client compute they operate (for example on EC2 or on-premises).

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Client or application"]
    S3in["Amazon S3 (input documents)"]
    SQS["Amazon SQS (job queue)"]
    Lambda["AWS Lambda (orchestrator)"]
    Textract["Amazon Textract (document analysis)"]
    S3out["Amazon S3 (extracted results)"]
    Comprehend["Amazon Comprehend (NLP)"]
    U --> S3in
    S3in --> SQS
    SQS --> Lambda
    Lambda --> Textract
    Textract --> S3out
    S3out --> Comprehend
```

## 💡 Top 5 Features

- Optical character recognition (OCR) that detects printed text and many handwritten inputs in images and PDFs.
- Native extraction of form data as key-value pairs for common form-based documents.
- Native extraction of tables with structural information (rows, columns, cells) returned in JSON.
- Provides both synchronous and asynchronous API operations to handle small real-time requests and large multi-page documents respectively.
- Returns geometry and confidence metadata for detected text and elements to support downstream validation and layout-aware processing.

## ✅ Top 5 Use Cases

- Automating invoice and receipt processing by extracting line items, totals, and vendor details for accounting workflows.
- Digitizing healthcare intake forms and clinical records to reduce manual data entry and feed electronic health record workflows.
- Extracting fields from loan or mortgage application forms to accelerate underwriting pipelines and reduce manual routing.
- Processing government or legal documents to convert archives of scanned pages into searchable and structured records.
- Feeding extracted document text and structured data into NLP pipelines (for example with Amazon Comprehend) for entity extraction or classification.

## 🏗 Architecture Placement

Amazon Textract is a regional, API-driven document analysis service that typically receives document inputs stored in Amazon S3 or passed directly via API calls. Applications, scanning devices, or serverless orchestrators (for example AWS Lambda) initiate synchronous or asynchronous Textract operations and then store results back into S3, databases, or push them to downstream services such as analytics or NLP. Textract does not replace persistent storage; it is used to extract structured data which is then consumed by other services in the pipeline.

## 🎯 Commonly Used With

```
- Amazon S3
- AWS Lambda
- Amazon API Gateway
- Amazon SQS
- Amazon Comprehend
```

## 🌍 5 Real-World Examples

- A bank ingests scanned mortgage application PDFs into S3, uses Textract to extract borrower fields and tabled financial data, then routes the structured output to underwriting systems to reduce manual entry.
- A healthcare provider converts patient intake forms into structured records using Textract so clinicians and EMR systems receive standardized data for faster processing.
- A retail accounting team automates invoice processing by extracting vendor, date, line items, and totals from scanned invoices and forwarding results to an accounts-payable workflow.
- A logistics operator extracts relevant fields from bills of lading and shipping manifests to populate tracking systems and reduce manual reconciliation.
- A government archive projects digitize legacy documents into searchable, structured data using Textract to enable indexing and programmatic access for researchers.

## 🎓 AWS Exam Clues

- Choose Textract when you need managed OCR plus structured form and table extraction rather than raw text only.
- Prefer asynchronous Textract jobs for large, multi-page documents and synchronous APIs for small real-time extractions.
- Use Textract when you require JSON output with geometry and confidence scores for downstream validation or layout-aware processing.
- Textract outputs often require post-processing and business-rule validation, so include human review or reconciliation for critical data.
- Integrate Textract with S3, Lambda, SQS, and downstream NLP or database services in serverless document processing pipelines.

## 📝 Quick Revision

> Amazon Textract is a managed ML service that extracts text, forms, and tables from scanned documents via synchronous and asynchronous APIs. Use it when you need structured JSON output for downstream processing, and plan for data quality validation, encryption, and integration with storage and orchestration services in production.

## 🏷 Keywords

`OCR` • `forms extraction` • `tables extraction` • `asynchronous API` • `synchronous API` • `confidence scores` • `geometry metadata` • `key-value pairs` • `document analysis` • `Amazon S3 integration` • `AWS Lambda integration` • `NLP pipeline`
