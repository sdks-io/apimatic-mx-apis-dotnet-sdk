
# Budget Create Request Body

*This model accepts additional fields of type object.*

## Structure

`BudgetCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Budget` | [`BudgetCreateRequest`](../../doc/models/budget-create-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "budget": {
    "category_guid": "category_guid6",
    "parent_guid": "parent_guid8",
    "amount": 48,
    "metadata": "metadata6",
    "skip_webhook": false,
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

