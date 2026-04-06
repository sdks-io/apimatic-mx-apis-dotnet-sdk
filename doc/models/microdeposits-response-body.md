
# Microdeposits Response Body

*This model accepts additional fields of type object.*

## Structure

`MicrodepositsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MicroDeposits` | [`List<MicrodepositResponse>`](../../doc/models/microdeposit-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "micro_deposits": [
    {
      "error_message": "error_message0",
      "guid": "guid2",
      "institution_code": "institution_code2",
      "institution_name": "institution_name4",
      "status": "status0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "error_message": "error_message0",
      "guid": "guid2",
      "institution_code": "institution_code2",
      "institution_name": "institution_name4",
      "status": "status0",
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

