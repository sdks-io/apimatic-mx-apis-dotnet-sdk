
# Split Transactions Response Body

*This model accepts additional fields of type object.*

## Structure

`SplitTransactionsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transactions` | [`List<TransactionResponse>`](../../doc/models/transaction-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transactions": [
    {
      "account_guid": "account_guid4",
      "account_id": "account_id0",
      "amount": 157.0,
      "category": "category6",
      "category_guid": "category_guid8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid4",
      "account_id": "account_id0",
      "amount": 157.0,
      "category": "category6",
      "category_guid": "category_guid8",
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

