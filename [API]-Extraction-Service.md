# Introduction
This wiki details the document extraction service API's

## Add Document

``POST /document/v1/add``
This will also trigger the extraction process for the document

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userId` - user id of the user processing the document. **Mandatory**
* `request/url` - Signed URL from container. **Mandatory**
* `request/fileName` - Name of the file getting uploaded. **Mandatory**

#### Response parameters
* `documentId` - Document id. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

```js
{
    "id": "api.extraction.addDocument", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userId": "" // requestor's user id
    }
    "request":
    {
    "url": "", // exact URL of the document given by the container
    "fileName": "" // Name identifier for the file
    }
}
```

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
    "result":{"docId": "ABC1212" // unique document id}
}
```

## Search Document
``POST /document/v1/search``

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userId` - user id of the user searching documents. **Mandatory**
* `request/filter` - Uploaded Date, Updated Date, Vendor ID, status **Optional**
* `request/sortBy` - Uploaded Date OR Last Updated Date OR status **Optional**
* `request/limit` - # of records **Optional**
* `request/offset` - used for pagination **Optional**
* `request/fields` - What metadata to be returned **Optional**

#### Response parameters
* `result/documents` - List of documents with Document id, File Name, Status. **Mandatory**
* `result/count` - # of documents. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

```js
{
    "id": "api.document.search", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "" // requestor's user id
         }
     "request":
     {"filter":{filters},
     "sortBy":...,
     "limit":...,
     ""
     }
}
```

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

## Get Document
``POST /document/v1/get``

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user viewing the document. **Mandatory**
* `request/documentId` - Date range. **Mandatory**
* `request/fields` - What metadata to be returned **Optional**

#### Response parameters
* `result/document` - Documents with requested meta data **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "api.document.get", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userId": "" // requestor's user id
    }
}
```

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

## Discard Document
``POST /document/v1/discard``

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userId` - user id of the user deleting the document. **Mandatory**
* `request/documentId` - Date range. **Mandatory**

#### Response parameters
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

```js
{
    "id": "api.document.discard", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "documentId": "100000" // Document ID
    }
}
```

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
}
```

## UpdateDocumentResult
``POST /document/v1/result/update``

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user deleting the document. **Mandatory**
* `documentid` - Date range. **Mandatory**
* `request/results` - A JSON giving named entities and their values as corrected by the user **Mandatory**

#### Response parameters
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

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

## AcceptDocumentResult
``POST /document/v1/result/accept``

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user deleting the document. **Mandatory**
* `documentid` - Date range. **Mandatory**
* `request/results` - A JSON giving named entities and their values as corrected by the user **Mandatory**

#### Response parameters
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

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

## RejectDocumentResult
``POST /document/v1/result/accept``

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user deleting the document. **Mandatory**
* `documentid` - Date range. **Mandatory**
* `request/results` - A JSON giving named entities and their values as corrected by the user **Mandatory**

#### Response parameters
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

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
