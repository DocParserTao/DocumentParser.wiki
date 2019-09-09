Document processing is the core of TAPP 2.0 platform and "Document" is the primary entity in all the workflows. The platform needs to capture enough metadata about the "documents" to power its features.

There are many stakeholders for the "document" information:

1. Customers (Owners of the documents): analytics, summaries and insights about documents
2. App users (Users who submit documents for processing): document processing status, e.g.: whether they need to intervene during document processing
3. UI Console (UI console application): ownership, technical and processing information of the document to render  various document stages on the UI
4. ML engine: document information like format, ownership, location, etc to process the document
5. RPA tools: document processing result data to be used for further processing

So, we divide the "document" data across multiple categories, like general, technical, analytics, lifecycle, ownership, etc.

## Data Structure - Document

* General
  * identifier: unique identifier of the document, auto-generated
  * name: name of the document
  * thumbnail: thumbnail image of the document
  * documentType: type of the document. in current version, only "invoice" is supported
  * template: template of the document. e.g.: invoice templates used by ABBYY
  * language: language of the document, only "en" (english) is supported in current version
  * keywords: list of keywords to identify/group documents
* Technical
  * mimetype: mime type of the uploaded document, e.g. application/pdf, image/png, etc
  * size: document file size in bytes
  * checksum: checksum value of the file
  * uploadUrl: URL of the document file in runtime storage
  * resultUrl: URL of the document processing output file
  * deepStorageUrl: URL of the document file in deep storage, if pushed to deep storage
  * processingEngine: Processing engine used to process the document, e.g.: ABBYY
* Lifecycle & Ownership
  * status: processing status of the document - NEW, PROCESSING, REVIEW, READY, FAILED, REJECTED
  * submittedOn
  * submittedBy
  * lastUpdatedOn
  * lastUpdatedBy
  * lastProcessedOn
  * version
  * tenantId
  * allowedForDeepStorage: allow document to be stored in deep storage or not
  * errors: list of errors, if any, during processing
* Analytics
  * pageCount: number of pages in the document
  * fieldCount
  * processedPageCount
  * failedPageCount
  * totalCorrections
  * totalInteractions
  * totalTimeSpent: total time spent in complete workflow of the document
  * totalViews
  * totalProcessingTime: total time in review state
  * totalReviewTime: total time in review state
  * confidenceScore: overall confidence score of the document processing
* ProcessingResult
  * processingTime: date & time when the document processing is complete
  * fieldSets
    * fieldName
    * fieldValue
    * correctedValue
    * correctedOn
    * correctedBy
    * confidence
    * boundingBox
    * pageNumber
    * notes
* Document Data: Details extracted from the document. these fields are relevant for "invoices", supported in the current version. This section of metadata will be made dynamic (using a schema/ORM definition) in later versions to support different document types.
  * issuedOn
  * invoiceNumber
  * purchaseOrderNumber
  * totalAmount
  * currency
  * vendorId: reference to the vendor entity

## Tenant (Customer)
TAPP 2.0 platform is multi-tenant, i.e. more than one customer's documents can be processed in a single installation. E.g.: a tenant could be a client in SAAS type installation or a division/vertical within an organisation in a hosted type installation.

* General
  * identifier
  * name
  * createdOn
  * createdBy
  * runtimeStorageLocation
  * deepStorageLocation
  * encryptionKeys
  * processingEngine
* Subscription
  * throttleResetDuration: number of days after which the throttling data is reset for the tenant
  * maxDocuments: maximum number of documents allowed within the throttleResetDuration
  * totalDocuments: number of documents submitted for processing within the current throttleResetDuration
  * allowDeepStorage: flag to indicate if all documents from this customer are stored in deep storage
* Analytics
  * totalDocumentsSubmitted
  * totalDocumentsProcessed
  * failedDocumentsCount
  * totalPageCount
  * avgPageCount
  * totalPagesProcessed
  * failedPagesCount
  * avgConfidenceScore
  * totalProcessingTime
  * avgProcessingTime
  * totalReviewTime
  * avgReviewTime
  * totalTimeSpent
  * avgTimeSpent

## Vendor
TAPP 2.0 platform captures vendor information from invoices and stores metadata of vendors for each customer. This information is useful for insights & metrics at vendor level, and also can enable smart document processing for a vendor in future (e.g. identify the default currency, address and other details of the vendor).

* General
  * identifier
  * name
  * address
  * currency: preferred currency of the vendor
  * firstInvoiceDate
  * lastInvoiceDate
  * lastInvoiceSubmittedOn
  * lastInvoiceProcessedOn
* Analytics
  * totalInvoicesSubmitted
  * totalInvoicesProcessed
  * failedInvoicesCount
  * totalPageCount
  * avgPageCount
  * totalPagesProcessed
  * failedPagesCount
  * avgConfidenceScore
  * totalProcessingTime
  * avgProcessingTime
  * totalReviewTime
  * avgReviewTime
  * totalTimeSpent
  * avgTimeSpent

