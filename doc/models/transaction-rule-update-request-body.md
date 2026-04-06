
# Transaction Rule Update Request Body

*This model accepts additional fields of type object.*

## Structure

`TransactionRuleUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionRule` | [`TransactionRuleUpdateRequest`](../../doc/models/transaction-rule-update-request.md) | Optional | - |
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

