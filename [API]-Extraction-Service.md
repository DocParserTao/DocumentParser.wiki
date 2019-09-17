Comments -
1. This service only deals with URLs and not with physical file upload/download. Orchestration happens at portal layer.
2. Santosh to add a diagram to represent the rationale.

# Introduction
This wiki details the document extraction service API's

## Add Document

``POST /document/v1/add``
This API will 
1. queue the document for extraction pre-processing
2. extract/create document metadata before pre-processing
3. validations to be done before pre-processing
4. Add an API for delete documents - Physical delete

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userId` - user id of the user processing the document. **Mandatory**
* `request/url` - Signed URL from container. **Mandatory**
* `request/fileName` - Name of the file getting uploaded. **Mandatory**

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

#### Response parameters
* `documentId` - Document id. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure.
* `errMsg` - Description of the error.

##### Response

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // Error code if any
        "errMsg": "" // Error message
    }
    "result":{
    "docId": "ABC1212" // unique document id
    "status": "" // Status returned by document processing}
}
```

## Find Documents
``POST /document/v1/find``
1. This API will be used to find/list documents based on indexed metadata at a file/document level
2. The API will return a list of documents

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userId` - user id of the user searching documents. **Mandatory**
* `request/filters` - Uploaded Date, Updated Date, Vendor ID, status, etc., **Optional**
* `request/sortBy` - Uploaded Date OR Last Updated Date OR status **Optional**
* `request/limit` - # of records **Optional**
* `request/offset` - used for pagination **Optional**
* `request/fields` - What metadata to be returned **Optional**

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

#### Response parameters
* `result/documents` - List of documents with Document id, File Name, Status. **Mandatory**
* `result/count` - # of documents. **Mandatory**

##### Response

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
    "result":{"documents":
         [
               {"documentid":"100000","filename":"abc_1234.pdf","foldername":"abc/xyz","status":"processed"}, // what fields to be returned will be specified in request/fields
               {"documentid":"100001","filename":"abc_7789.pdf","foldername":"abc/xyz","status":"processed"},
               {"documentid":"100002","filename":"abc_3412.pdf","foldername":"abc/xyz","status":"processed"},
         ],
         "count": 3 // Number of documents
         }
}
```

## Get Document
``POST /document/v1/get``
1. API will retrieve document metadata from a single document
2. Response time should be in milliseconds

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userId` - user id of the user viewing the document. **Mandatory**
* `request/documentId` - Date range. **Mandatory**
* `request/fields` - What metadata to be returned **Optional**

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
    "request": { "documentId": "ABD23232", // Unique id of the document
                 "fields": ["fileName","key","status","lastUpdateTime","uploadTime","vendorName"]} // Document meta data to be part of response object
}
```

#### Response parameters
* `result/document` - Documents with requested meta data **Mandatory**

##### Response

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errMsg": "" // default English error message
    }
    "result":{"document":{"filename":"abc_1234.pdf","key":"asdasdsadasd21321adsda321sadsad","status":"processed","lastUpdateTime":"20190905191329.2323232","uploadTime":"20190905191329.2323232","vendorName":"ABC Pvt Ltd"}
         }
}
```

## Discard Documents
``POST /document/v1/discard``
1. Document will be discarded from run-time storage
2. This will allow only soft-delete of documents
3. Create API for document restore
4. Allow multiple documents

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userId` - user id of the user deleting the document. **Mandatory**
* `request/documentId` - Date range. **Mandatory**

```js
{
    "id": "api.document.discard", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "" // requestor's user id
    }
    "request":
    {
    "documentId":"ABDS232323" // Unique ID of the document
    }
}
```

#### Response parameters
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

##### Response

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

## Update extraction Result
``POST /extraction/v1/result/update``
1. API to update extraction results
2. Add API for update document metadata
3. Version each modification
4. 

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userId` - user id of the user deleting the document. **Mandatory**
* `request/documentId` - Date range. **Mandatory**
* `request/results` - A JSON giving named entities and their values as corrected by the user **Mandatory**

```js
{
    "id": "api.document.result.update", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "" // Requestor's user id
    }
    "request":
    {
    "documentId":"ABCDSD2323232", // Unique ID of the document
    "results":
     {"InvoiceNumber":"ABC12345","VendorName":"ABC Infotech","VendorAddress":"123, DEF street, 1st cross, XYZ, Bangalore, India, 100001","LineItems":[{"Description":"14 inch TV from LG","Qty":"3","UnitPrice":"14,500","Tax":"2000"}],"Currency":"INR"}
}
```
#### Response parameters
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

##### Response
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

## AcceptDocumentResult
``POST /document/v1/result/accept``
1. API to accept user correction

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userid` - user id of the user deleting the document. **Mandatory**
* `request/documentId` - Unique ID of the document. **Mandatory**

```js
{
    "id": "api.document.result.accept", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "" // Requestor's user id
    }
    "request":
    {
    "documentId":"ABCDSD2323232" // Unique ID of the document
}
```
#### Response parameters
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

##### Response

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

## RejectDocumentResult
``POST /document/v1/result/reject``

#### Request parameters
* `tenant` - Tenant id. **Mandatory**
* `userId` - Requestor's user id. **Mandatory**
* `request/documentId` - Unique ID of the document. **Mandatory**

```js
{
    "id": "api.document.result.reject", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "" // Requestor's user id
    }
    "request":
    {
    "documentId":"ABCDSD2323232" // Unique ID of the document
    }
}
```
#### Response parameters
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errMsg` - Description of the error. **Optional**

##### Response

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