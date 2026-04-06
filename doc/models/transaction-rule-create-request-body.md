
# Transaction Rule Create Request Body

*This model accepts additional fields of type object.*

## Structure

`TransactionRuleCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionRule` | [`TransactionRuleCreateRequest`](../../doc/models/transaction-rule-create-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transaction_rule": {
    "category_guid": "category_guid4",
    "description": "description2",
    "match_description": "match_description0",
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

