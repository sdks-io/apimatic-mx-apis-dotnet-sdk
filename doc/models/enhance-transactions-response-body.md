
# Enhance Transactions Response Body

*This model accepts additional fields of type object.*

## Structure

`EnhanceTransactionsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transactions` | [`List<EnhanceTransactionResponse>`](../../doc/models/enhance-transaction-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transactions": [
    {
      "amount": 157.0,
      "categorized_by": 248,
      "category": "category6",
      "category_guid": "category_guid8",
      "described_by": 168,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "amount": 157.0,
      "categorized_by": 248,
      "category": "category6",
      "category_guid": "category_guid8",
      "described_by": 168,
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

