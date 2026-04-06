
# Ach Return Response Body

*This model accepts additional fields of type object.*

## Structure

`AchReturnResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AchReturn` | [`AchResponse`](../../doc/models/ach-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "ach_return": {
    "account_guid": "account_guid2",
    "account_number_last_four": "account_number_last_four0",
    "account_type": "CREDIT_CARD",
    "ach_initiated_at": "ach_initiated_at6",
    "client_guid": "client_guid8",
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

