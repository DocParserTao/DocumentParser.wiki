# Introduction
This wiki details the document extraction service API's

## Add Document

``POST /data/v1/AddDocument``

### Request parameters

* `params/tenant` - Tenant id. **Mandatory**
* `params/filestream` - Byte file stream. **Mandatory**
* `userid` - user id processing the document. **Mandatory**

###Response parameters
* `documentid` - Document id. **Mandatory**
* `result` - 0 if failure, 1 if success. **Mandatory**
* `errorcode` - error code if failure. **Optional**
* `errordescription` - Description of the error. **Optional**

```js
{
    "id": "api.telemetry", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
        "did": "", // device id
        "msgid": "", // unique request message id, UUID, for handling API idempotency
    },
    "events":[
        {
           // any type of event
        },
        {
            // any type of event
        }
    ]
}
```

##### Request data in compressed format
  
API server support receiving compressed data (gzip). To enable this, the client should set **``Content-Encoding``** header as **``gzip``** while sending compressed data. So that the server can identify whether the data in compressed format or not.

### Response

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
        "msgid": "", // message id of the request
        "status": "", // status of request e.g: successful, failed etc
        "err": "", // error code if any
        "errmsg": "" // default English error message
    }
}
```
