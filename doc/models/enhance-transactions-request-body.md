
# Enhance Transactions Request Body

*This model accepts additional fields of type object.*

## Structure

`EnhanceTransactionsRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transactions` | [`List<EnhanceTransactionsRequest>`](../../doc/models/enhance-transactions-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transactions": [
    {
      "amount": 157.0,
      "description": "description8",
      "extended_transaction_type": "extended_transaction_type2",
      "id": "id8",
      "memo": "memo2",
      "merchant_category_code": 224,
      "type": "CREDIT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

