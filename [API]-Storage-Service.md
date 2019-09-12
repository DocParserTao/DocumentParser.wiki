# Introduction
This wiki details the storage service API's.

## Create container

``POST /storage/v1/container/create``

### Request parameters

* `request/tenant` - Tenant id **Mandatory**

```js
{
    "id": "api.storage.container.create", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "tenant": String // id of the tenant
    }
}
```

### Response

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
    "responseCode": "OK", // OK for successful response and ERROR for failed response
    "result": {
        "container": String // The created container
    }
}
```

## Put file

``POST /storage/v1/file/put``

### Request parameters

* `request/container` - Container id. The storage bucket to upload the file to **Mandatory**
* `request/objectKey` - Object Key. The key/path to store the file in the given container **Mandatory**
* `request/data` - Data. Data in Base64 encoded byte stream. Either this or the file is mandatory  **Optional**
* `request/file` - File. Absolute URL of the file to upload to **Optional**

```js
{
    "id": "api.storage.file.put", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": String, // id of the container
        "objectKey": String, // The key to store the file against
        "data": String, // Data in base64 encoded byte stream
        "file": String // Local/Network file to upload to blob storage
    }
}
```

### Response

```js
{
    "id": "api.storage.file.put", // unique API ID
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
}
```

## Put Folder

``POST /storage/v1/folder/put``

### Request parameters

* `request/container` - Container id. The storage bucket to upload the folder to **Mandatory**
* `request/prefix` - Prefix path. The folder location in the blob store to upload the folder to **Mandatory**
* `request/folder` - Folder. The local/network folder to upload to blob store **Mandatory**

```js
{
    "id": "api.storage.folder.put", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": String, // id of the container
        "prefix": String, // Prefix of storage key to upload the folder to
        "folder": String // Folder to be copied to blob storage
    }
}
```

### Response

```js
{
    "id": "api.storage.folder.put", // unique API ID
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
}
```

## Get file

``POST /storage/v1/get``

### Request parameters

* `request/container` - Container id. The storage bucket to get the file from **Mandatory**
* `request/objectKey` - File id with path **Mandatory**
* `request/data` - Boolean. Whether to return the data as base64 encoded binary stream **Optional**

```js
{
    "id": "api.storage.get", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": String, // id of the container
        "objectKey": String, // The key to store the file against
        "data": Boolean // Whether the response needs to return data along with metadata
    }
}
```

### Response

```js
{
    "id": "api.storage.get", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, // response timestamp in epoch format
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "msgid": "", // message id of the request
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default error message
    },
    "responseCode": "OK", // OK for successful response and ERROR for failed response
    "result": {
        "object": {
            "key": String, // Object key 
            "contentLength": Long, // Content size 
            "lastModified": Date, // When was the file last modified 
            "metadata": Map[String, AnyRef], // Metadata of the file 
            "payload": String // File data in base64 encoded byte stream
        }
    }
}
```

## Get signed file

``POST /storage/v1/signedurl``

### Request parameters

* `request/container` - Container id. The storage bucket to get the file from **Mandatory**
* `request/objectKey` - File path in the blob store **Mandatory**
* `request/ttl` - Time to live. How long is the url active. Defaults to 30 minutes **Optional**

```js
{
    "id": "api.storage.signedurl", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": String, // id of the container
        "objectKey": String, // The object key to be sign
        "ttl": Int // Time to live in seconds
    }
}
```

### Response

```js
{
    "id": "api.storage.signedurl", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, // response timestamp in epoch format
    "params": {
        "resmsgid": "", // unique response message id (UUID)
        "msgid": "", // message id of the request
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default error message
    },
    "responseCode": "OK", // OK for successful response and ERROR for failed response
    "result": {
        "url": String // The signed url
    }
}
```

## Delete file/folder

``POST /storage/v1/delete``

### Request parameters

* `request/container` - Container id. The storage bucket to delete the object from **Mandatory**
* `request/prefix` - Prefix to delete **Mandatory**
* `request/directory` - Boolean. Whether the prefix is a directory or a key. If it is a directory the folder will be deleted recursively **Mandatory**

```js
{
    "id": "api.storage.delete", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": String, // id of the container
        "prefix": String, // The key to delete
        "directory": Boolean // Is the key/prefix a directory?
    }
}
```

### Response

```js
{
    "id": "api.storage.delete", // unique API ID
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
}
```

## Copy file/folder

``POST /storage/v1/copy``

### Request parameters

* `request/fromContainer` - Container id. The source container **Mandatory**
* `request/fromObjectKey` - Object key. The file/folder to copy from **Mandatory**
* `request/toContainer` - Container id. The destination container **Mandatory**
* `request/toObjectKey` - Object key. The file/folder to copy to **Mandatory**
* `request/directory` - Boolean. Whether the prefix is a directory or a key so that the data is copied recursively **Mandatory**

```js
{
    "id": "api.storage.copy", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "fromContainer": String, // Source container id
        "fromObjectKey": String, // File/folder to copy from
        "toContainer": String, // Destination container id
        "toObjectKey": String, // File/folder to copy to
        "directory": Boolean // Is the source a directory
    }
}
```

### Response

```js
{
    "id": "api.storage.copy", // unique API ID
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
}
```

## Move file/folder

``POST /storage/v1/move``

### Request parameters

* `request/fromContainer` - Container id. The source container **Mandatory**
* `request/fromObjectKey` - Object key. The file/folder to move from **Mandatory**
* `request/toContainer` - Container id. The destination container **Mandatory**
* `request/toObjectKey` - Object key. The file/folder to move to **Mandatory**
* `request/directory` - Boolean. Whether the prefix is a directory or a key so that the data is copied recursively **Mandatory**

```js
{
    "id": "api.storage.move", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "fromContainer": String, // Source container id
        "fromObjectKey": String, // File/folder to move from
        "toContainer": String, // Destination container id
        "toObjectKey": String, // File/folder to move to
        "directory": Boolean // Is the source a directory
    }
}
```

### Response

```js
{
    "id": "api.storage.move", // unique API ID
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
}
```

## List objects

``POST /storage/v1/list``

### Request parameters

* `request/container` - Container id. The blob store container to list the objects **Mandatory**
* `request/prefix` - Prefix. The prefix to search for **Mandatory**
* `request/recursive` - Recursive? To list all object keys by traversing through the folders recursively **Mandatory**

```js
{
    "id": "api.storage.list", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": String, // id of the container
        "prefix": String, // The prefix to search against
        "recursive": Boolean // Recursively fetch all keys
    }
}
```

### Response

```js
{
    "id": "api.storage.list", // unique API ID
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
        "keys": Array[String] // All keys within the prefix
    }
}
```

## Extract archive

``POST /storage/v1/extract``

### Request parameters

* `request/container` - Container id. The blob store container that contains the key **Mandatory**
* `request/objectKey` - Object key to extact. The object should be a valid zip file **Mandatory**
* `request/toKey` - Location to extract the zip file to  **Mandatory**

```js
{
    "id": "api.storage.extract", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "container": String, // id of the container
        "objectKey": String, // Key to extract
        "toKey": String // Location to extract the zip file to
    }
}
```

### Response

```js
{
    "id": "api.storage.extract", // unique API ID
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
}
```