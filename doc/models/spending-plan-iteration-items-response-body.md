
# Spending Plan Iteration Items Response Body

*This model accepts additional fields of type object.*

## Structure

`SpendingPlanIterationItemsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IterationItems` | [`List<SpendingPlanIterationItemResponse>`](../../doc/models/spending-plan-iteration-item-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "iteration_items": [
    {
      "actual_amount": 131.5,
      "category_guid": "category_guid8",
      "created_at": "created_at6",
      "guid": "guid2",
      "item_type": 2,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "pagination": {
    "current_page": 76,
    "per_page": 54,
    "total_entries": 184,
    "total_pages": 88,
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

