
# Pagination Response

*This model accepts additional fields of type object.*

## Structure

`PaginationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CurrentPage` | `int?` | Optional | The page delivered by the current response. |
| `PerPage` | `int?` | Optional | The number of records delivered with each page. |
| `TotalEntries` | `int?` | Optional | The total number of records available. |
| `TotalPages` | `int?` | Optional | The total number of pages available. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "current_page": 1,
  "per_page": 25,
  "total_entries": 1,
  "total_pages": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

