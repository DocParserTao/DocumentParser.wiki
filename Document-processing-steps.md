The steps below are only the steps after a document is uploaded from a client to the host (server). It does not contain the steps for sending the documents from client to the host
1. Upload documents, zip or a folder to a landing folder
2. File/Folder processing
3. Image/Document cleansing
4. Image/Document classification
5. Information extraction (ABBYY)
6. Post extraction

# Upload Documents to a landing folder
1. A dedicated landing folder per user will be created in the server
2. All documents uploaded to the server will be landed to this folder
3. The folder will have read/write permissions to the service account accessed by code
4. Other normal users of this server may have read access

# File/Folder processing
1. Identify whether the uploaded object is a folder or a file
2. If it's folder, each sub-folders and files will be iterated. Each file in the folder will go for further processing
2a. If file is in compressed format .zip, .tar, .gz, .7z, the compressed file will be extracted to a temp folder within the landing folder and it will be iterated recursively
3. If file extension of a file is not .pdf, .doc, .docx, .tiff, .jpg, .bmp, the file will be sent to a folder where processing will not proceed and an error message will be sent to the platform to prompt to the user
4. If a file does not have a file extension, those files also will not be processed further
5. If a file is a PDF/Word document, the file will be copied to a different folder to be converted to a .tiff image
6. If a file is an image, following data will be collected:
*     a. size of the file
*     b. File extension
*     c. Quality of the image in terms of DPI
*     d. # of pages
*     e. Image width in terms of pixels both on Width and Height
*     f. User who uploaded the document
*     g. Vendor name or any other business data that is available before extraction
*     h. Time when the file was uploaded
*     i. Original file size - This will have values only if original file is a PDF or Word document
*     j. Uploaded object type - Folder, Compressed file (if it is .zip, .gz, etc.,), files
*     k. Uploaded object size - Aggregate file size or folder size or compressed file size
*     l. Uploaded compressed file type - This will have value only for compressed files
7. The image file will be moved (physically removed from source and copied to dest) to a folder where image processing will be done
8. Update the status as "Image processing stage in progress"


# Image cleansing (Optional with ABBYY)
Following are some of the image processing steps that can be applied. Once the image processing is completed, the file will be moved to a different folder for information extraction.

## Image re-scaling -

From ABBYY’s website, the optimal image resolution for their OCR to work best is
described below:
* For regular texts (font size 8-10 points) it is recommended to use 300 dpi
resolution for OCR. The reason is that all ABBYY technologies are tuned for that
resolution.
* If scans have a smaller resolution, for example 200 dpi, then 10 point font will be
too small. To compensate the “missing” pixels, the image will be scaled internally
(up to 400 dpi). Low image quality (i.e. resolution) may lead to not only quality but also
speed degradation as uncertainty in character picture produces more recognition
variants to process.
* For smaller font text sizes (8 points or smaller) we recommend to use A
400-600 dpi resolution. Hence, we should try approaches to rescale the images/PDFs to at least maintain
300-400 DPI.

## Skew Correction - 

Skew Correction means rotation of image such that the texts are horizontally aligned. ABBYY does automatic deskewing for the images. “In order to improve OCR quality, FineReader Engine deskews the image automatically. You may turn off automatic skew correction by setting PrepareImageMode.CorrectSkewMode = 0” This is the sample results after skew correction. The right hand side image is the result after skew correction (source: ABBYY Website).

## Binarization - 

Binarization is the technique to convert colored images to Black & White. Most OCR engines use binarized image for the conversion. ABBYY uses Intelligent Background Filtering and Adaptive Binarization prior to OCR. Intelligent Background
Filtering (IBF) separates text strings from any background noise. Adaptive Binarization uses different thresholds value depending on brightness of the background and the saturation of the black areas. These techniques can improve the recognition accuracy.
There are other thresholding techniques for binarization e.g. AdaptiveGaussian, AdaptiveMean, globalMean, etc., Each technique works well with different images

## Noise Removal, Increase Contrast and Rotation of Image - 

Noise Removal techniques can enhance the recognition accuracy as well. Different noise removal techniques can be explored and implemented. Increasing the contrast can also lead to better recognition accuracy. Rotation of Image is automatically managed by ABBYY but we can add the rotation part as one of the pre-processing step as well. Automatic orientation of image files can be detected in python and can be used to implement the rotation part.

## Additional material

Detailed information on image processing techniques are available here. Additional techniques could be configured and applied to images accordingly
https://towardsdatascience.com/image-pre-processing-c1aec0be3edf
https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_table_of_contents_imgproc/py_table_of_contents_imgproc.html

# Image/Document classification (Optional with ABBYY)

1. Document type (Invoice, PO, Resume, etc.,) classification
2. Complex or Simple - Based on # of pages, # of fields
3. Low or High quality image
4. Extraction feasible or not - Based on template associated OR image similarity (Input document will be compared with already extracted documents based on invoice structure only based on 1st page content.

**Note:** OpenCV provides SSIM algorithm to extract only the boundaries in an image/photo. Using this info, two images can be compared. Only problem with this technique is that the image dimension has to be exactly same for both the images)

# Information extraction (ABBYY)

## ABBYY setup

In ABBYY, an unattended workflow will be set up, which will

a. Get input files from a folder
b. Process extraction
c. Skip Verification and Data verification stages
d. Export files

The above steps will be processed by ABBYY without manual intervention (unattended). A max time limit for processing can be configured in ABBYY for this entire workflow. It also uses "Hot Folder", which is polled at regular intervals (configured) for incoming files

Following setup should be done in ABBYY:

1a. A project should be uploaded to server (ABBYY app server). ** Note: ** This option is available only on Distributed and Distributed SDK versions. This is what will allow ABBYY FlexiCapture API to be used. APIs will still be used to fetch Document metadata from ABBYY
1b. A project need not be uploaded to server also. In this case, APIs cannot be used
2. All templates should be created and kept in the same server. A processing server should be set up on the same server. A processing station should be set up on the same server
3. If a project is not uploaded to server, "Enable Auto Export" option should be selected in project setup
4. "Skip verification and data verification if percentage of characters need verification is equal or less than" should be set to 100% for verification to be skipped. This is also done at Project setup
5. Processing stage should be selected as "Unattended" at Project setup (Workflow)
6. At a document definition level, "Export Settings" has to be set. Export file format should be .XML, .CSV or .XLS. ** Note ** Any other export option (e.g. DB export, Sharepoint) is not preferable. If XML is selected, four checkboxes appear which will allow us to select more information in the XML to be exported. These information are required.
7. The export profile created for this purpose must be marked as "Critical". ** Note ** This option is required because, ABBYY allows more than one export settings. In such case, ABBYY ensure Critical export settings are always processed.
8. Export setting should have a shared (UNC) path, if project is deployed on Server. If project is in Local drive, the path could also be an absolute path.
9. Export condition should be set to "Errors are irrelevant". This will ensure all documents are exported regardless of how many errors are there in the extraction
10. Export file/folder creation has four options. Option that creates folder for each batch should be selected.
11. Exported filename should be same as source filename. This option is also available in the Export setting.
12. At a project level, Import profile has to be set up.
13. Import profile is where the Hot Folder will be set up. Hot folder path (absolute or UNC path) can be given
14. Poll interval will be defined in this setting

Following should be done on the server not in ABBYY

1. Three folders for a. Input ("Hot Folder"), b. Errors and c. Export will be created
2. If project is uploaded to server, then the folders should be a network/shared path
3. Full control permissions on the ABBYY user should be provided on the folders.

The above settings should be done in ABBY and on the server to process the documents automatically

