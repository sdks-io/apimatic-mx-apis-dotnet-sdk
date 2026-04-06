
# Token Response

*This model accepts additional fields of type object.*

## Structure

`TokenResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentProcessorGuid` | `string` | Optional | The unique identifier for the payment processor. Defined by MX. |
| `ExpiresAt` | `string` | Optional | The date and time the access token expires in ISO 8601 format with a timestamp. |
| `AccessToken` | `string` | Optional | The access token you'll use to retrieve data. Every `access_token` expires after 60 days. To get a new token after an old one has expired, you must get a new code from the client. See [How-to Guide for Processors](/products/connectivity/instant-account-verification/processor-token/processor-guide/#1-request-an-access-token). |
| `Active` | `bool?` | Optional | Indicates whether the token is active. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payment_processor_guid": "PPR-084aa709-8218-4b5a-b3ab-70ffc7483daf",
  "expires_at": "2023-04-19T15:38:2800:00",
  "access_token": "eyJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NDk3NjQ4MTMsImV4cCI6MTY0OTc2ODQxMywidXNlcl9ndWlkIjoiVVNSLWZhNzUzN2YzLTQ4YWEtYTY4My1hMDJhLWIxODk0MDQ4MmY1NCIsIm9yaWdfaWF0IjoxNjQ5NzY0ODEzfQ.wnhdUerhFIGgwb9OJaKRfW2uTxJ9z7TJ0l2HLqvAMWs",
  "active": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

