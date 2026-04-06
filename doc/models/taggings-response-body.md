
# Taggings Response Body

*This model accepts additional fields of type object.*

## Structure

`TaggingsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Taggings` | [`List<TaggingResponse>`](../../doc/models/tagging-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "taggings": [
    {
      "guid": "guid8",
      "member_is_managed_by_user": false,
      "tag_guid": "tag_guid8",
      "transaction_guid": "transaction_guid0",
      "user_guid": "user_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid8",
      "member_is_managed_by_user": false,
      "tag_guid": "tag_guid8",
      "transaction_guid": "transaction_guid0",
      "user_guid": "user_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid8",
      "member_is_managed_by_user": false,
      "tag_guid": "tag_guid8",
      "transaction_guid": "transaction_guid0",
      "user_guid": "user_guid6",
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

