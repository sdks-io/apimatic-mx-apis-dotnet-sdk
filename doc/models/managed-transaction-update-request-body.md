
# Managed Transaction Update Request Body

*This model accepts additional fields of type object.*

## Structure

`ManagedTransactionUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transaction` | [`ManagedTransactionUpdateRequest`](../../doc/models/managed-transaction-update-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transaction": {
    "amount": "amount0",
    "category": "category6",
    "check_number_string": "check_number_string4",
    "currency_code": "currency_code4",
    "description": "description8",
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

