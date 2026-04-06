
# Account Create Request Body

*This model accepts additional fields of type object.*

## Structure

`AccountCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`AccountCreateRequest`](../../doc/models/account-create-request.md) | Optional | - |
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
    "balance": 51.24,
    "name": "name0",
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

