# Introduction

## CreateFolder
``POST /folder/v1/create``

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

```js
{
    "id": "api.folder.create", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "foldername": "", // name of the folder
        "parentfolder": "", // URL of the parent folder
        "ACL":{[{"userid":"1212","access":"write"},{"userid":"4567","access":"read"}]}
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
        "folderid": "", // document id of the request
        "folderurl": "", // URL where the folder is created
        "folderpath": "", // UNC path of the folder
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
}
```

## DeleteFolder
``POST /folder/v1/delete``

#### Request parameters
* `params/tenant` - Tenant id. **Mandatory**
* `params/userid` - user id of the user processing the document. **Mandatory**
* `folderurl` - URL of the folder. **Mandatory**

```js
{
    "id": "api.folder.delete", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "folderurl": "" // name of the folder
    }
}
```

#### Response parameters
* `deletestatus` - success/failure. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "deletestatus": "", // Status whether delete is successful or failure
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
}
```

## GetFolderURL
``POST /folder/v1/geturl``

#### Request parameters
* `params/tenant` - Tenant id. **Mandatory**
* `params/userid` - user id of the user processing the document. **Mandatory**
* `folderpath` - UNC path of the folder. **Mandatory**

```js
{
    "id": "api.folder.geturl", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "folderpath": "" // path of the folder
    }
}
```

#### Response parameters
* `folderurl` - URL of the folder. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "folderurl": "", // Status whether delete is successful or failure
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
}
```

## GetChildren
``POST /folder/v1/getchildren``

#### Request parameters
* `params/tenant` - Tenant id. **Mandatory**
* `params/userid` - user id of the user processing the document. **Mandatory**
* `folderurl` - URL of the folder. **Mandatory**

```js
{
    "id": "api.folder.getchildren", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "folderurl": "" // URL of the folder
    }
}
```

#### Response parameters
* `folderpathlist` - A list of UNC paths of the input folder's children e.g. if B and C are children of A (A is root), then if A is given as input, o/p will be [A/B, A/C] . **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "folderpathlist": {["path":"A/B","path":"A/C"]}, // Status whether delete is successful or failure
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
}
```

## GetSibling
``POST /folder/v1/getsibling``

#### Request parameters
* `params/tenant` - Tenant id. **Mandatory**
* `params/userid` - user id of the user processing the document. **Mandatory**
* `folderurl` - URL of the folder. **Mandatory**

```js
{
    "id": "api.folder.getsibling", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "folderurl": "" // URL of the folder
    }
}
```

#### Response parameters
* `folderpathlist` - A list of UNC paths of the input folder's siblings e.g. if B,C are children of A (A is root), then if B is given as input, o/p will be [A/C]. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "folderpathlist": {["path":"A/B","path":"A/C"]}, // Status whether delete is successful or failure
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
}
```

## GetParents
``POST /folder/v1/getparents``

#### Request parameters
* `params/tenant` - Tenant id. **Mandatory**
* `params/userid` - user id of the user processing the document. **Mandatory**
* `folderurl` - URL of the folder. **Mandatory**

```js
{
    "id": "api.folder.getparents", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "folderurl": "" // URL of the folder
    }
}
```

#### Response parameters
* `folderpath` - A UNC path of the entire branch consisting of it's parents e.g. if C is child of B is chile of A (A is root), then if C is given as input, o/p will be [A/B/C]. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "folderpath": "A/B/C/D/E", // Path of the branch that gives all parents 
        "status": "", // status of request e.g: successful, failed, etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
}
```

## SetFolderAccess
``POST /folder/v1/setaccess``

#### Request parameters
* `params/tenant` - Tenant id. **Mandatory**
* `params/userid` - user id of the user processing the document. **Mandatory**
* `folderurl` - URL of the folder. **Mandatory**
* `ACL` - A list that contains user ID, read/write access to the user. **Mandatory**

```js
{
    "id": "api.folder.setaccess", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "folderurl": "" // URL of the folder
    }
    {"ACL":[{"userid":"10000","access":"read"},{"userid":"12323","access":"write"}]}
}
```

#### Response parameters
* `accessstatus` - 0 if failure, 1 if success. **Mandatory**
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "accessstatus": "Success" or "Failure", // Status of setting access
        "status": "", // status of request e.g: successful, failed, etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
}
```

## GetFolderAccess
``POST /folder/v1/getaccess``

#### Request parameters
* `params/tenant` - Tenant id. **Mandatory**
* `params/userid` - user id of the user processing the document. **Mandatory**
* `folderurl` - URL of the folder. **Mandatory**

```js
{
    "id": "api.folder.getaccess", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "userid": "", // requestor's user id
        "folderurl": "" // URL of the folder
    }
}
```

#### Response parameters
* `status` - 0 if failure, 1 if success. **Mandatory**
* `err` - error code if failure. **Optional**
* `errmsg` - Description of the error. **Optional**
* `ACL` - A list that contains user ID, read/write access to the user. **Mandatory**

```js
{
    "id": "", // unique API ID
    "ver": "", // API version
    "ts": "", // response timestamp YYYY-MM-DDThh:mm:ss+/-nn:nn
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "status": "", // status of request e.g: successful, failed, etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
    {"ACL":[{"userid":"10000","access":"read"},{"userid":"12323","access":"write"}]}
}
```

---

# Storage Service

## Create container

``POST /storage/v1/container/create``

### Request parameters

* `request/tenant` - Tenant id. This is a hard filter used for data isolation **Mandatory**

```js
{
    "id": "api.storage.container.create", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "tenant": "" // id of the tenant
    }
}
```

### Response

The response body structure will be : 

```js
{
    "id": "api.storage.container.create", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, // response timestamp in epoch format
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "msgid": "", // message id of the request
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default error message
    },
    "responseCode": "OK" // OK for successful response and ERROR for failed response
    "result": {
        "container": "", // The created container
    }
}
```

## Put file

``POST /storage/v1/file/put``

### Request parameters

* `request/container` - Container id. The storage bucket to upload the file to **Mandatory**
* `request/objectKey` - Object Key. The key/path to store the file in the given container **Mandatory**
* `request/data` - Data. Data in Base64 encoded byte stream. Either this or the file location is mandatory  **Optional**
* `request/file` - File. Absolute URL of the file to upload to **Mandatory**

```js
{
    "id": "api.storage.file.put", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": "", // id of the container
        "objectKey": "", // The key to store the file against
        "data": "", // Data in base64 encoded byte stream
        "file": "" // Local/Network file to upload to blob storage
    }
}
```

### Response



## Put Folder

``POST /storage/v1/folder/put``

### Request parameters

* `request/container` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/prefix` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/folder` - Tenant id. This is a hard filter used for data isolation **Mandatory**

```js
{
    "id": "api.storage.folder.put", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": "", // id of the container
        "prefix": "", // Prefix of storage key to upload the folder to
        "folder": "" // Folder to be copied to blob storage
    }
}
```

### Response

## Get file

``POST /storage/v1/get``

### Request parameters

* `request/container` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/objectKey` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/data` - Tenant id. This is a hard filter used for data isolation **Mandatory**

```js
{
    "id": "api.storage.get", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": "", // id of the container
        "objectKey": "", // The key to store the file against
        "data": boolean // Whether the response needs to return data along with metadata
    }
}
```

### Response

## Get signed file

``POST /storage/v1/signedurl``

### Request parameters

* `request/container` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/objectKey` - Tenant id. This is a hard filter used for data isolation **Mandatory**

```js
{
    "id": "api.metrics", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": "", // id of the container
        "objectKey": "", // The key to store the file against
        "data": "", // Data in base64 encoded byte stream
        "file": "" // Local/Network file to upload to blob storage
    }
}
```

### Response

## Delete file/folder

``POST /storage/v1/delete``

```js
{
    "id": "api.metrics", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": "", // id of the container
        "objectKey": "", // The key to store the file against
        "data": "", // Data in base64 encoded byte stream
        "file": "" // Local/Network file to upload to blob storage
    }
}
```

### Request parameters

* `request/container` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/prefix` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/isDirectory` - Tenant id. This is a hard filter used for data isolation **Mandatory**

### Response

## Copy file/folder

``POST /storage/v1/copy``

### Request parameters

* `request/fromContainer` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/fromObjectKey` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/toContainer` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/toObjectKey` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/isDirectory` - Tenant id. This is a hard filter used for data isolation **Mandatory**

```js
{
    "id": "api.metrics", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": "", // id of the container
        "objectKey": "", // The key to store the file against
        "data": "", // Data in base64 encoded byte stream
        "file": "" // Local/Network file to upload to blob storage
    }
}
```

### Response

## Move file/folder

``POST /storage/v1/move``

### Request parameters

* `request/fromContainer` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/fromObjectKey` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/toContainer` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/toObjectKey` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/isDirectory` - Tenant id. This is a hard filter used for data isolation **Mandatory**

```js
{
    "id": "api.metrics", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": "", // id of the container
        "objectKey": "", // The key to store the file against
        "data": "", // Data in base64 encoded byte stream
        "file": "" // Local/Network file to upload to blob storage
    }
}
```

### Response

## List objects

``POST /storage/v1/list``

### Request parameters

* `request/container` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/prefix` - Tenant id. This is a hard filter used for data isolation **Mandatory**

```js
{
    "id": "api.metrics", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": "", // id of the container
        "objectKey": "", // The key to store the file against
        "data": "", // Data in base64 encoded byte stream
        "file": "" // Local/Network file to upload to blob storage
    }
}
```

### Response