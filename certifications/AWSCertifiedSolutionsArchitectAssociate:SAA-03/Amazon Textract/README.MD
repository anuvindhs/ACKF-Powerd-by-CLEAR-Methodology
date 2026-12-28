# Amazon Textract

`Amazon Textract is a managed machine learning service that extracts text, handwriting, tables, and form data from scanned documents and images. It uses pretrained models so you do not need to build or train your own OCR or document-understanding models. It typically sits in a data-processing pipeline where documents are ingested, analyzed, and then stored or processed by downstream systems.`

## 🗂 Resource Category

Artificial Intelligence and Machine Learning • Analytics

## 🧠 Exam Memory Hook

> **Think: "OCR plus structured form and table extraction from documents = Amazon Textract"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the physical infrastructure, network, storage, and the managed Amazon Textract service platform, including the underlying machine learning models and runtimes. AWS manages service availability, capacity of the Textract control and data plane, and provides APIs, SDKs, and console integration. AWS is responsible for encrypting data at rest when AWS-managed keys are used and for enforcing the service's internal access controls.

**Customer responsibilities:** The customer decides which documents to send, how they are transmitted, and how extracted data is stored, protected, and processed downstream. The customer configures permissions with AWS Identity and Access Management, chooses encryption keys when applicable, and implements input validation, logging, redaction, and data retention policies. The customer monitors usage, errors, and costs using services such as Amazon CloudWatch and AWS CloudTrail, and integrates Textract outputs into their applications and workflows.

**Patching responsibilities:** AWS patches the Textract service infrastructure, operating environments, and machine learning model hosting platforms; customers do not patch any Textract-managed servers or runtimes. The concept of a guest operating system managed by the customer does not apply to Textract because it is a fully managed API service. Customers are responsible for patching any custom applications, SDKs, libraries, or processing pipelines that call Textract or store and transform its output data.

## 🎯 Commonly Used With

- Amazon S3
- AWS Lambda
- Amazon SQS
- Amazon Comprehend
- Amazon API Gateway

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or application"]
    UP["Document upload (web app or batch process)"]
    S3["Amazon S3 (raw documents)"]
    EV["Amazon S3 event"]
    L["AWS Lambda (invoke Textract)"]
    T["Amazon Textract"]
    Q["Amazon SQS or Amazon EventBridge (processing queue/event)"]
    P["Processing Lambda or container"]
    DB["Amazon DynamoDB or Amazon RDS (extracted data store)"]
    AN["Analytics or search (e.g., Amazon OpenSearch Service)"]

    U --> UP
    UP --> S3
    S3 --> EV
    EV --> L
    L --> T
    T --> L
    L --> Q
    Q --> P
    P --> DB
    DB --> AN
```

## 💡 Top 5 Features

- Pretrained OCR capability that extracts printed and handwritten text from images and PDFs without requiring customers to build or train their own models.
- Form extraction that identifies key-value pairs, such as labels and corresponding values on structured documents, enabling structured storage instead of raw text blobs.
- Table extraction that captures rows, columns, and cell relationships so tabular data from statements or reports can be processed programmatically.
- Expense and identity document analysis APIs that recognize specific fields on documents like invoices, receipts, and IDs, reducing custom parsing logic for common business documents.
- Asynchronous and synchronous API modes so workloads can choose low-latency inline extraction for small documents or background processing for larger or batched files.

## ✅ Top 5 Use Cases

- Automating data entry from scanned application forms to a database when the constraint is to reduce manual keying and improve processing speed.
- Processing invoices and receipts to extract vendor, amount, and line-item data for an accounts payable workflow when documents arrive in many formats.
- Ingesting bank or telecom statements and extracting tables for reconciliation or reporting when accuracy and structured table capture are required.
- Digitizing healthcare referral letters or consent forms and extracting key fields to feed downstream clinical or administrative systems while reducing manual transcription.
- Building searchable archives of contracts or legal documents by extracting text and key clauses, then indexing the results in a search or analytics service.

## 🏗 Architecture Placement

Amazon Textract typically sits in a data-ingestion or document-processing layer, receiving documents from storage services such as Amazon S3 or from applications through APIs. It is a regional service invoked by applications, serverless functions, or batch jobs that send images or PDFs and receive extracted text and structure. The output is usually stored in databases, search indexes, or data lakes and then consumed by line-of-business applications, reporting systems, or downstream analytics. Failure boundaries to consider include dependency on S3 or other storage, network connectivity to the Textract endpoint, and downstream data store availability.

## 🌍 5 Real-World Examples

- A retail finance team processes supplier invoices by storing them in Amazon S3, using Amazon Textract to extract invoice fields, and feeding the results into an accounts payable system.
- A healthcare provider digitizes handwritten patient intake forms using Amazon Textract and stores structured fields in an electronic records system to reduce manual data entry.
- An insurance company processes claims documents and supporting evidence with Amazon Textract, allowing claims adjusters to search key information instead of reading entire documents.
- A logistics company scans delivery notes and bills of lading into Amazon S3 and uses Amazon Textract tables to extract shipment details for tracking and compliance reporting.
- A government agency archives historical paper records and uses Amazon Textract to turn them into machine-readable text, enabling search and analytics across decades of documents.

## 🎓 AWS Exam Clues

- Requirement to automatically extract key-value pairs and tables from PDFs or scanned images without training custom models strongly points to Amazon Textract over generic OCR tools.
- Scenarios describing invoice, receipt, or identity document parsing using a managed AWS service usually indicate the specialized Amazon Textract APIs.
- A pipeline where documents land in Amazon S3, trigger AWS Lambda, and then produce structured JSON with form fields or tables is commonly associated with Amazon Textract.
- If the question focuses on understanding the content and sentiment of text after it has already been extracted, that typically indicates Amazon Comprehend, not Amazon Textract.
- When the requirement is to avoid building and training computer-vision or OCR models while still extracting structured data from documents, Amazon Textract is a suitable choice.

## 📝 Quick Revision

> Amazon Textract is a managed machine learning service that extracts text, forms, tables, and certain document-specific fields from images and PDFs. Use it when you need structured data from documents without building OCR or document-understanding models yourself, often as part of an S3- and Lambda-based processing pipeline. Design considerations include asynchronous versus synchronous APIs, data protection for sensitive documents, and downstream storage and error-handling for extraction failures.

## 🏷 Keywords

`OCR` • `document text detection` • `form extraction` • `key-value pairs` • `table extraction` • `handwriting recognition` • `expense analysis` • `identity document analysis` • `synchronous API` • `asynchronous API` • `S3 document pipeline` • `extracted JSON`
