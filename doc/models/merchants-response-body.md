
# Merchants Response Body

*This model accepts additional fields of type object.*

## Structure

`MerchantsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Merchants` | [`List<MerchantResponse>`](../../doc/models/merchant-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "merchants": [
    {
      "created_at": "created_at4",
      "guid": "guid0",
      "logo_url": "logo_url4",
      "name": "name6",
      "updated_at": "updated_at8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "created_at": "created_at4",
      "guid": "guid0",
      "logo_url": "logo_url4",
      "name": "name6",
      "updated_at": "updated_at8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "created_at": "created_at4",
      "guid": "guid0",
      "logo_url": "logo_url4",
      "name": "name6",
      "updated_at": "updated_at8",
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

