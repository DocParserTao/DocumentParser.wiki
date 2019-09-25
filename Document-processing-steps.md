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
7. The image file will be dropped to a folder for image processing steps
8. Update the status as "Image processing stage in progress"

