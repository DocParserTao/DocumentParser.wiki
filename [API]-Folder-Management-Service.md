# Introduction

## CreateFolder
``POST /data/v1/CreateFolder``

#### Request parameters

* `params/tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user processing the document. **Mandatory**
* `foldername` - Name of the folder. **Mandatory**
* `parentfolder` - parent folder's URL. **Mandatory**
* `ACL` - A default ACL would be applied when a folder is created. A custom ACL can be given as an input. **Optional**

#### Response parameters
* `folderid` - Folder ID. **Mandatory**
* `folderurl` - URL of the folder. **Mandatory**
* `folderpath` - UNC path of the folder. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

## DeleteFolder

## ViewFolders

## SetFolderAccess

## UploadDocuments

## DeleteDocuments

## ViewDocuments

## SearchDocuments