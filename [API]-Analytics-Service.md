# Introduction

This wiki details the API's provided by the analytics service

## Get Metrics

Low level API to fetch metrics.

``POST /data/v1/metrics``

### Request parameters

* `request/tenant` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/date` - Date range to fetch the aggregates. **Mandatory**
* `request/filter` - Filters to be applied before the aggregations. **Optional**
* `request/groupBy` - Group the results on these fields. **Optional**
* `request/aggregations` - Type of aggregations. **Mandatory**

```js
{
    "id": "api.metrics", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "tenant": "", // id of the tenant
        "date": {
            "period": "", // Static period to fetch the data. One of CUMULATIVE/LAST_7_DAYS/LAST_14_DAYS/LAST_DAY/LAST_MONTH
            "range": { // Range to fetch the data. Range cannot be more than 1 month and of future date. Either this or the period should be provided.
                "from": "", // From date
                "to": "" // To date
            }
        },
        "filter": {
            "<key>": "<value>" // Filter the results before aggregation. For ex: "vendorId": "xyz" or "accuracy": ">80" etc
        },
        "groupBy": [""], // groupBy the results for aggregation. For ex: "vendorId" to group the results by vendor
        "aggregations": {
            "type": "", // Type of aggregation - One of COUNT/SUM/AVG/MIN/MAX etc
            "fields": [""] // Optional. Fields of aggregation, For ex: *, processingTime, accuracy etc
        }
    }
}
```

### Response

Status Code

* 200 : if the request is successful.
* 401 : In case of authentication failure.
* 400 : If the request not following the specified structure.

The response body structure will be : 

```js
{
    "id": "api.metrics", // unique API ID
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
        "metrics": {
            "period": "", // Optional. Period of the metrics. Is available for time series analysis
            "<metric>": "" // Metrics
            ...
        }
    }
}
```

## Get Metrics by type

High level API to fetch metrics. The low level API will be slightly complex to use, and once the reporting requirements are specified the high level API can fetch the data from pre-computed metrics. This make it very efficient and performant. All calls to High level API is pre-computed and cached, where as the low level API fires a direct query to the database.

``POST /data/v1/metrics/<type>/``

### Request parameters

* `<type>` - Type of the metric. For ex: "vendor-stats", "document-stats" etc **Mandatory**
* `request/tenant` - Tenant id. This is a hard filter used for data isolation **Mandatory**
* `request/period` - Period to fetch the metrics. **Mandatory**

```js
{
    "id": "api.metrics.bytype", // unique API ID
    "ver": "1.0", // API version
    "ts": 1567842942000, //timestamp in epoch format
    "request": {
        "tenant": "", // id of the tenant
        "period": "" // Static period to fetch the data. One of CUMULATIVE/LAST_7_DAYS/LAST_14_DAYS/LAST_DAY/LAST_MONTH
    }
}
```

### Response

Status Code

* 200 : if the request is successful.
* 401 : In case of authentication failure.
* 400 : If the request not following the specified structure.

The response body structure will be : 

```js
{
    "id": "api.metrics.bytype", // unique API ID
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
        "metrics": {
            "period": "", // Optional. Period of the metrics. Is available for time series analysis
            "<metric>": "" // Metrics
            ...
        }
    }
}
```
