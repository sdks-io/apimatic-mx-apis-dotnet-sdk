
# Account Update Request Body

*This model accepts additional fields of type object.*

## Structure

`AccountUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`AccountUpdateRequest`](../../doc/models/account-update-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account": {
    "account_subtype": "account_subtype4",
    "account_type": "LOAN",
    "apr": 141.78,
    "apy": 30.58,
    "available_balance": 218.12,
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

