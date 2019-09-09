# Introduction
This wiki details the document extraction service API's

## Add Document

``POST /data/v1/AddDocument``

#### Request parameters

* `params/tenant` - Tenant id. **Mandatory**
* `filestream` - Byte file stream. **Mandatory**
* `filename` - Name of the file getting uploaded. **Mandatory**
* `foldername` - Name of the folder where file is getting uploaded. **Mandatory**
* `userid` - user id of the user processing the document. **Mandatory**
* `params` - Other optional parameters. **Optional**

#### Response parameters
* `documentid` - Document id. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "api.extraction.adddocument", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "filestream": "", // byte stream of the file content
    }
}
```

##### Request data in compressed format
  
API server support receiving compressed data (gzip). To enable this, the client should set **``Content-Encoding``** header as **``gzip``** while sending compressed data. So that the server can identify whether the data in compressed format or not.

##### Response

Status Code

* 200 : if the request is successful.
* 401 : In case of Authentication failure.
* 400 : If the request not following the above structure.

The response body structure will be : 

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "docid": "", // document id of the request
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
}
```

## Search Document

``POST /data/v1/SearchDocument``

#### Request parameters

* `params/tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user searching documents. **Mandatory**
* `DateRange` - Date range. **Mandatory**
* `searchparams` - search parameters like foldername, filename, status, etc.,. **Optional**

#### Response parameters
* `documents` - List of documents with Document id, File Name, Folder Name, Status. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "api.extraction.searchdocument", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "daterange": {"from":"01-09-2019","to":"16-09-2019"}, // Date Range
        "searchparams": {"status":"processed","filename":"abc*","foldername":"xyz*"}, // Parameters to search for a document
    }
}
```

##### Request data in compressed format
  
API server support receiving compressed data (gzip). To enable this, the client should set **``Content-Encoding``** header as **``gzip``** while sending compressed data. So that the server can identify whether the data in compressed format or not.

##### Response

Status Code

* 200 : if the request is successful.
* 401 : In case of Authentication failure.
* 400 : If the request not following the above structure.

The response body structure will be : 

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
    "documents":{
         [
               {"documentid":"100000","filename":"abc_1234.pdf","foldername":"abc/xyz","status":"processed"},
               {"documentid":"100001","filename":"abc_7789.pdf","foldername":"abc/xyz","status":"processed"},
               {"documentid":"100002","filename":"abc_3412.pdf","foldername":"abc/xyz","status":"processed"},
         ]
         }
}
```

## View Document

``POST /data/v1/ViewDocument``

#### Request parameters

* `params/tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user viewing the document. **Mandatory**
* `documentid` - Date range. **Mandatory**

#### Response parameters
* `document` - Documents with Document id, File Name, Folder Name, Status, etc., **Mandatory**
* `filecontent` - Byte Stream using which the actual document can be reproduced as is. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "api.extraction.viewdocument", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "documentid": "100000" // document ID
    }
}
```

##### Request data in compressed format
  
API server support receiving compressed data (gzip). To enable this, the client should set **``Content-Encoding``** header as **``gzip``** while sending compressed data. So that the server can identify whether the data in compressed format or not.

##### Response

Status Code

* 200 : if the request is successful.
* 401 : In case of Authentication failure.
* 400 : If the request not following the above structure.

The response body structure will be : 

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
    "document":{
         {"documentid":"100000","filename":"abc_1234.pdf","foldername":"abc/xyz","status":"processed"}
         {"filecontent":<BYTE STREAM>}
         }
}
```


## Delete Document

``POST /data/v1/DeleteDocument``

#### Request parameters

* `params/tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user deleting the document. **Mandatory**
* `documentid` - Date range. **Mandatory**

#### Response parameters
* `documentid` - Documents with Document id, File Name, Folder Name, Status, etc., **Mandatory**
* `docstatus` - Status of the document after deleted ("DELETED", if successful and "None" if failure) **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "api.extraction.deletedocument", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "documentid": "100000" // Document ID
    }
}
```

##### Request data in compressed format
  
API server support receiving compressed data (gzip). To enable this, the client should set **``Content-Encoding``** header as **``gzip``** while sending compressed data. So that the server can identify whether the data in compressed format or not.

##### Response

Status Code

* 200 : if the request is successful.
* 401 : In case of Authentication failure.
* 400 : If the request not following the above structure.

The response body structure will be : 

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "docstatus": "DELETED", // Document status
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
    "document":{
         {"documentid":"100000","filename":"abc_1234.pdf","foldername":"abc/xyz","status":"processed"}
         {"filecontent":<BYTE STREAM>}
         }
}
```
## GetExtractionResult

``POST /data/v1/GetExtractionResult``

#### Request parameters

* `params/tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user deleting the document. **Mandatory**
* `documentid` - Date range. **Mandatory**

#### Response parameters
* `documentid` - Documents with Document id, File Name, Folder Name, Status, etc., **Mandatory**
* `docstatus` - Status of the document **Mandatory**
* `Result` - A JSON giving named entities and their values **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "api.extraction.getextractionresult", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "documentid": "100000" // Document ID
    }
}
```

##### Request data in compressed format
  
API server support receiving compressed data (gzip). To enable this, the client should set **``Content-Encoding``** header as **``gzip``** while sending compressed data. So that the server can identify whether the data in compressed format or not.

##### Response

Status Code

* 200 : if the request is successful.
* 401 : In case of Authentication failure.
* 400 : If the request not following the above structure.

The response body structure will be : 

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "documentid":"", // ID of the document
        "docstatus": "", // Document status
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
    "result":
         {"Invoice Number":"ABC12345","Vendor Name":"ABC Infotech","Vendor Address":"123, DEF street, 1st cross, XYZ, Bangalore, India, 100001","LineItems":[{"Description":"14 inch TV from LG","Qty":"3","UnitPrice":"14,500","Tax":"2000"}],"Currency":"INR"}
}
```
## UpdateDocumentResult

``POST /data/v1/UpdateDocumentResult``

#### Request parameters

* `params/tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user deleting the document. **Mandatory**
* `documentid` - Date range. **Mandatory**
* `updaterequest` - A JSON giving named entities and their values as corrected by the user **Mandatory**

#### Response parameters
* `documentid` - Documents with Document id, File Name, Folder Name, Status, etc., **Mandatory**
* `docstatus` - Status of the document **Mandatory**
* `result` - A JSON giving named entities and their values as corrected by the user **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "api.extraction.updatedocumentresult", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "documentid": "100000" // Document ID
    }
    "updaterequest":
         {"Invoice Number":"ABC12345","Vendor Name":"ABC Infotech","Vendor Address":"123, DEF street, 1st cross, XYZ, Bangalore, India, 100001","LineItems":[{"Description":"14 inch TV from LG","Qty":"3","UnitPrice":"14,500","Tax":"2000"}],"Currency":"INR"}
}
```

##### Request data in compressed format
  
API server support receiving compressed data (gzip). To enable this, the client should set **``Content-Encoding``** header as **``gzip``** while sending compressed data. So that the server can identify whether the data in compressed format or not.

##### Response

Status Code

* 200 : if the request is successful.
* 401 : In case of Authentication failure.
* 400 : If the request not following the above structure.

The response body structure will be : 

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "documentid":"", // ID of the document
        "docstatus": "", // Document status
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
    "result":
         {"Invoice Number":"ABC12345","Vendor Name":"ABC Infotech","Vendor Address":"123, DEF street, 1st cross, XYZ, Bangalore, India, 100001","LineItems":[{"Description":"14 inch TV from LG","Qty":"3","UnitPrice":"14,500","Tax":"2000"}],"Currency":"INR"}
}
```
