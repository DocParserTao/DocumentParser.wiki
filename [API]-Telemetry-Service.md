# Introduction
This wiki details the telemetry service API's

## Send Telemetry

API to post/send telemetry to the server.

``POST /data/v1/telemetry``

### Request parameters

* `params/tenant` - Tenant id. **Mandatory**
* `params/msgid` - Filter by tag. **Mandatory**
* `events` - Telemetry events. **Mandatory**

```js
{
    "id": "api.telemetry", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "params": {
        "tenant": "", // id of the tenant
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

**Note:** Even though the API doesn't enforce strict rules on the number of events that can be passed to it, it is recommended that the batch size for the client to be around 20 events.

### Response

Status Code

* 200 : if the request is successful.
* 401 : In case of authentication failure.
* 400 : If the request not following the specified structure.

The response body structure will be : 

```js
{
    "id": "api.telemetry", // unique API ID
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
