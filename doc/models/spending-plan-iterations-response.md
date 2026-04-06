
# Spending Plan Iterations Response

*This model accepts additional fields of type object.*

## Structure

`SpendingPlanIterationsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Iterations` | [`List<SpendingPlanIterationResponse>`](../../doc/models/spending-plan-iteration-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "iterations": [
    {
      "created_at": "created_at8",
      "end_on": "end_on4",
      "guid": "guid4",
      "iteration_number": 10,
      "spending_plan_guid": "spending_plan_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "created_at": "created_at8",
      "end_on": "end_on4",
      "guid": "guid4",
      "iteration_number": 10,
      "spending_plan_guid": "spending_plan_guid6",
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

