
# Budget Update Request Body

*This model accepts additional fields of type object.*

## Structure

`BudgetUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Budget` | [`BudgetUpdateRequest`](../../doc/models/budget-update-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "budget": {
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

