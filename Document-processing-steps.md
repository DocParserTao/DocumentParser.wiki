The steps below are only the steps after a document is uploaded from a client to the host (server). It does not contain the steps for sending the documents from client to the host
1. Upload documents, zip or a folder to a landing folder
2. File/Folder processing
3. Gather metadata of the file/folder
4. Document - Image conversion - Required or not?
5. Image/Document cleansing
6. Image/Document classification
7. Information extraction (ABBYY)
8. Post extraction

# Upload Documents to a landing folder
1. A dedicated landing folder per user will be created in the server
2. All documents uploaded to the server will be landed to this folder
3. The folder will have read/write permissions to the service account accessed by code
4. Other normal users of this server may have read access

# File/Folder processing
1. Identify whether the uploaded object is a folder or a file
2. If it's folder, each sub-folders and files will be iterated. Each file in the folder will go for further processing
3. If file extension of a file is not .pdf, .doc, .docx, .tiff, .jpg, .bmp, the file will be sent to a folder where processing will not proceed and an error message will be sent to the platform to prompt to the user
4. If a file does not have a file extension, those files also will not be processed further
5. If a file is document, the file will be copied to a different folder to be converted to a .tiff image
6. If a file is an image, following data will be collected:
*     a. size of the file
*     b. Image file extension
*     c. Quality of the image in terms of DPI
*     d. # of pages
*     e. Image width in terms of pixels both on Width and Height
7. 
