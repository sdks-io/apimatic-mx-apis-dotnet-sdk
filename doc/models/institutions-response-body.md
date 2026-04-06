
# Institutions Response Body

*This model accepts additional fields of type object.*

## Structure

`InstitutionsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Institutions` | [`List<InstitutionResponse>`](../../doc/models/institution-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "institutions": [
    {
      "code": "code0",
      "created_at": "created_at0",
      "forgot_password_url": "forgot_password_url2",
      "forgot_username_url": "forgot_username_url8",
      "guid": "guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "code": "code0",
      "created_at": "created_at0",
      "forgot_password_url": "forgot_password_url2",
      "forgot_username_url": "forgot_username_url8",
      "guid": "guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "code": "code0",
      "created_at": "created_at0",
      "forgot_password_url": "forgot_password_url2",
      "forgot_username_url": "forgot_username_url8",
      "guid": "guid6",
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

