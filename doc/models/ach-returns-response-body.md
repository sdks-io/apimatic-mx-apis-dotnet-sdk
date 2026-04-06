
# Ach Returns Response Body

*This model accepts additional fields of type object.*

## Structure

`AchReturnsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AchReturns` | [`List<AchResponse>`](../../doc/models/ach-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "ach_returns": [
    {
      "account_guid": "account_guid4",
      "account_number_last_four": "account_number_last_four2",
      "account_type": "LINE_OF_CREDIT",
      "ach_initiated_at": "ach_initiated_at2",
      "client_guid": "client_guid0",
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

