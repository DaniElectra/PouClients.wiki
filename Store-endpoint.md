| This endpoint does not require [authentication](Online-connection-(Authentication)) |
| --- |

## Methods

- [POST store/thumb](#post-storethumb)

## POST store/thumb

This method requests to the server the URL of the Pou merchandising store.

### Parameters

| Field | Notes |
| --- | --- |
| c | [PouHash](Online-connection-(Authentication)#pouhash)(payload) |

### Payload

The payload is a base64-encoded PNG file of the client's Pou. The base64 string is wrapped every 0x4A (74) bytes. This is because no [flags](https://developer.android.com/reference/android/util/Base64#constants_1) are set on the client when encoding the image to base64.

### Response

| Type | Field | Notes |
| --- | --- | --- |
| string | url | URL of the Pou merchandising store. |
| bool | success | If the request has been successful. |