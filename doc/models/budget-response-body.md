
# Budget Response Body

*This model accepts additional fields of type object.*

## Structure

`BudgetResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Budget` | [`BudgetResponse`](../../doc/models/budget-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "budget": {
    "amount": 113.12,
    "category_guid": "category_guid6",
    "created_at": "created_at8",
    "guid": "guid4",
    "is_exceeded": false,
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

