
# Transaction Create Request Body

*This model accepts additional fields of type object.*

## Structure

`TransactionCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transaction` | [`TransactionCreateRequest`](../../doc/models/transaction-create-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transaction": {
    "amount": 158.5,
    "date": "date6",
    "description": "description8",
    "type": "CREDIT",
    "category_guid": "category_guid8",
    "currency_code": "currency_code4",
    "has_been_viewed": false,
    "is_hidden": false,
    "is_international": false,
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

