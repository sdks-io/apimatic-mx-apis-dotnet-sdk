
# Merchant Response Body

*This model accepts additional fields of type object.*

## Structure

`MerchantResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Merchant` | [`MerchantResponse`](../../doc/models/merchant-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "merchant": {
    "created_at": "created_at2",
    "guid": "guid8",
    "logo_url": "logo_url6",
    "name": "name4",
    "updated_at": "updated_at0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

