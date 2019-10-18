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

