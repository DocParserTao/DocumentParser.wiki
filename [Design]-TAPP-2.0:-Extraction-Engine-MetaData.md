Extraction Engine MetaData/Document MetaData mainly consists of three kinds of attributes:
1. Generic Attributes: General document/batch related attributes
2. Feature Attributes: Attributes which can be used to extract features for the ML engine
3. Derived Attributes: Attributes derived from ML engine output

MetaData at different levels is maintained for each document. As of now, it is assumed that documents can be uploaded in various formats and batches. Each upload is considered as a batch. A typical batch upload can consist of a set of files (zipped files, individual PDF, individual JPEGS etc. clubbed together) uploaded simultaneously. 

The different levels for MeatData are as follows:
1. Global
2. Batch
3. File
4. Invoice
5. Page
6. Region
7. Entity
8. Token

## Global Level:

* timeStamp 
* userId
* userStatus: Uploaded / Processing / Complete / Partial Complete
* internalStatus: Status for internal tracking.

## Batch Level:

A sample batch upload can be of following structure:
> 123.zip: 5 PDFs, 4 JPEGS <br>
> 234.zip: 2 PDFs, 6 JPEGs <br>
> XYZ.PDF <br>
> 1234.JPEG <br>
> 112.TIFF <br>

This batch has a total of 5 files, out of them two are zipped ones and 3 are individual files.
* totalCount: Number of Files in the batch (5)
* totalBatchSize: 17MB
* batchContent : Composite Data Structure {Extn, Count, Size}
<br>{zip: (2, 12MB); PDF: (1, 2MB); JPEG: (1, 0.7 MB); TIFF: (1, 2.3MB)}

**At this moment, files are extracted from the zipped folders.**
* totalFileCount : 20
* batchFileContent: Composite Data Structure {Extn, Count, Size}
<br>{PDF: (8, 12MB); JPEG: (11, 3.7 MB); TIFF: (1, 2.3MB)}
* countNotSupportedFiles: 1 (if we don’t support TIFF)

## File Level:

* fileName: Original Name of the file 
* fileType: (JPEG) 
* isImage: YES/NO
* fileSize: (0.7 MB)
* fullPath: (./1234.JPEG)
* batchId
* UID: System generated UniqueID for file
* fileURI
* pngFileLink: Link to the created PNG file for display
* jpegFileLink: Links to the created JPEG files for processing (individual JPEGS will be generated for different pages in the PDF)
<br>[XYZ_1.JPEG,  XYZ_2.JPEG, XYZ_3.JPEG]
* tiffFileLink: Link to the created TIFF file
* status: Not Supported, Pre Processing, Processed
* rejectionReason
* error: If not processed, error encountered
* createdAt: Extract Original TimeStamp from file
* lastModified: Extract Original TimeStamp from file
* checksum
* numberOfPages
#### Derived from Model/OCR Engine:
* numberOfInvoices
* invoiceIDs: Composite Data Structure e.g. {Invoice_1: Vendor_Name}

## Invoice Level:

A single file can have multiple invoices as well. This MetaData is going to store the invoice level attribute.
* invoiceID: 
* fileID: Associated file ID
* pageIDs: Can have multiple pages (list of pageIDs)
* confidenceScores: Composite Data Structure e.g. {entity: score; entity: score}
* vendorName:
* invoiceDate:
* totalAmount:
* processedDate:
* status:
* error: For internal tracking

## Page Level:

At this point, we have converted the file into different formats and pre-processing has begun. For a multipage PDF, multiple JPEGs will be generated. PNG and TIFF will be generated after doing the pre-processing. As of now, pre-processing configurations will be static. The idea is to store all the pre-processing configurations. In the later versions, we can go for dynamic pre-processing as well.

* pageId: Unique ID of converted JPEG
* pageSize
* fileId
* batchId
* originalWidth
* originalHeight
* leftMargin: Border Attributes (Percentage or Absolute)
* rightMargin: Border Attributes (Percentage or Absolute)
* topMargin: Border Attributes (Percentage or Absolute)
* bottomMargin: Border Attributes (Percentage or Absolute)
* correctedWidth
* correctedHeight
* isSkwed: YES/NO
* angleOfRotation:
* isGreyScale: YES/NO
* blurrCoefficient: 
* brightnessCoefficient:
* contrastCoefficient:
* horizontalDPI:
* verticalDPI:
* pixelWidth:
* pixelHeight:
* numberOfRegions:
* processedPagePath: Path of the saved processed page

#### Derived from Model/OCR Engine:

* entityPresent: YES/NO
* entityIDs: Entity IDs in the region
* identifiedEntities: List of entities identified in the Region. For example, in a single region, there can be multiple entities like InvoiceNumber, DateOfIssue
* entitySpecificAttributes: For example, Number of line items, Total Amount etc. This can be derived from identifiedEntities.
  * totalGrossAmount:
  * totalNetAmount:
  * totalTaxAmount:
  * numberLineItems:
  * quantityLineItems:

## Region Level:

The region level attributes are extracted after pre-processing/OCR/Modeling. There can be multiple regions in a page. Regions are divided into 5 categories based on it's content. These categories are based on the entities that are present in the region. The tentative list of regions are as follows:

**InvoiceRegion**: PO Number, Invoice Number, Invoice Date

**VendorRegion**: Vendor/Entity Name, Vendor/Entity Address, Vendor/Entity PAN/GSTIN, Currency

**AmountRegion**: Currency,Total Amount

**AddressRegion**: Vendor/Entity Address, Mail To Address/Bill To Address, Ship To Address

**LineItemRegion**: Item Number, Item Description, Item Quantity, Taxes(CGST,IGST,SGST), Unit Price, Value Of Service, Taxable Value, Freight, Discount

* regionId: list of IDs identifying the region type (There can be multiple region type associated with a particular region)
* pageId: 

### Region as an Image:
* leftMargin: Border Attributes (Percentage or Absolute)
* rightMargin: Border Attributes (Percentage or Absolute)
* topMargin: Border Attributes (Percentage or Absolute)
* bottomMargin: Border Attributes (Percentage or Absolute)
* height:
* width:
* shape: 
* aspectRatio: OpenCV
* area: OpenCV
* perimeter: OpenCV
* compactness: OpenCV (Measures how text is distributed in the region)
* solidity: OpenCV
* eccentricity: OpenCV
* strokeWidth: OpenCV
* occupyRate: OpenCV
* orientationOfContent:

### Region as Text:
* countOfTokens:
* countOfLines:
* regionType: (Text / Image)
* regionFont
* containsImage: YES/NO

### Region (Statistical Measure):
These metadata stores the historical region metadata values
* meanLeftMargin: Border Attributes (Percentage or Absolute)
* meanRightMargin: Border Attributes (Percentage or Absolute)
* meanTopMargin: Border Attributes (Percentage or Absolute)
* meanBottomMargin: Border Attributes (Percentage or Absolute)
* meanHeight:
* meanWidth:
* meanArea: OpenCV
* meanPerimeter: OpenCV
* meanOccupyRate: OpenCV
* meanCountOfTokens:
* meanCountOfLines:
* varLeftMargin: Border Attributes (Percentage or Absolute)
* varRightMargin: Border Attributes (Percentage or Absolute)
* varTopMargin: Border Attributes (Percentage or Absolute)
* varBottomMargin: Border Attributes (Percentage or Absolute)
* varHeight:
* varWidth:
* varArea: OpenCV
* varPerimeter: OpenCV
* varOccupyRate: OpenCV
* varCountOfTokens:
* varCountOfLines:
* meanEntityScore: Mean of model confidence score and OCR accuracy for entities
* varEntityScore: Variance of model confidence score and OCR accuracy for entities

#### Derived from Model/OCR Engine:

* entityPresent: YES/NO
* entityIDs: Entity IDs in the region
* identifiedEntities: List of entities with their **confidence score and average OCR accuracy** in the Region. For example, in a single region, there can be multiple entities like InvoiceNumber, DateOfIssue

## Entity Level:

Entity is a collection of token. These are predefined labels that TAPP is going to identify. It can consist of a single of multiple token. For example, in the box shown below, the entire region is an entity.

#### Derived from Model/OCR Engine:

* leftMargin: Border Attributes (Percentage or Absolute)
* rightMargin: Border Attributes (Percentage or Absolute)
* topMargin: Border Attributes (Percentage or Absolute)
* bottomMargin: Border Attributes (Percentage or Absolute)
* tokenIds: Token IDs in the entity; List of token IDs in the correct sequence
* entityPredictedLabel: e.g. NetAmount, InvoiceNumber, Address, UNKNOWN
* entityDataType:
* entityValue: e.g. 1200.00, ABN-12345
* modelConfidenceScore: Populated by model outcome on token labels
* needAnonymization: YES/NO 
* ocrConfidenceScore: Average OCR score of all the tokens in the entity
* hasSuspeciousCharacter: YES/NO. Derived from suspeciousCharacters. For the above case it will be YES
* countSuspeciousCharacters: Derived from tokens suspicious character sequence 
* predictedLabelSequence: Top 5 predicted labels with their confidence score. For example, in the case of 1200.00, the top 5 predicted labels can be: {“NetAmount”: 0.65; “GrossAmount”: 0.21; “InvoiceNumber”: 0.09; “UNKNOWN”: 0.05}
* manuallyReviewed: YES/NO (Populated from TAPP)
* valueCorrected: YES/NO (Populated from TAPP)
* correctedValue: New corrected value (Populated from TAPP)
* labelCorrected: YES/NO (Populated from TAPP)
* correctedLabel: New corrected label (Populated from TAPP)
* correctedTokenIDs: After the correction by end-user

## Token Level:
Every region can have different tokens inside them. Token means a unique word/number provided by the OCR. For example, for the following text extract, the outer bounding box is the region and inside one is the token. Token level attributes specify the attributes related to token. This doesn’t need to be stored in the database or maybe will be stored temporarily. As of now, token level attributes are going to be used for modeling.

* tokenId: Unique ID
* regionId: 

#### positionalAttributes (Tentative):
* leftMargin: Border Attributes (Percentage or Absolute)
* rightMargin: Border Attributes (Percentage or Absolute)
* topMargin: Border Attributes (Percentage or Absolute)
* bottomMargin: Border Attributes (Percentage or Absolute)
* inPageOffset:

#### contextualAttributes (Tentative):
* datatType
* partOfSpeech: Unique ID
* wordShape: For example, 123.34 has a word-shape of XXX.XX
* isEnglish: YES/NO

#### neighnorhoodAttributes (This can be derived while modelling as well):
* countOfNeighbours: count of Neighboring tokens and their type with other features

#### Derived from OCR Engine:
* tokenValue: e.g. 1200.00, ABN-12345
* needAnonymization: YES/NO 
* ocrConfidenceScore: Populated by OCR engine on token values
* suspeciousCharacters: Populated by OCR engine. For example, for a token with value 12345 if the confidence score of 5 is pretty low, the suspeciousCharacters will be 00001
* hasSuspeciousCharacter: YES/NO. Derived from suspeciousCharacters. For the above case it will be YES


