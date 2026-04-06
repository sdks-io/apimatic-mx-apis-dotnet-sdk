
# Categories Response Body

*This model accepts additional fields of type object.*

## Structure

`CategoriesResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Categories` | [`List<CategoryResponse>`](../../doc/models/category-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "categories": [
    {
      "created_at": "created_at6",
      "guid": "guid2",
      "is_default": false,
      "is_income": false,
      "metadata": "metadata8",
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

