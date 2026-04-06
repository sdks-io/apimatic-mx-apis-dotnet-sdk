
# Account Owners Response Body

*This model accepts additional fields of type object.*

## Structure

`AccountOwnersResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountOwners` | [`List<AccountOwnerResponse>`](../../doc/models/account-owner-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_owners": [
    {
      "account_guid": "account_guid0",
      "address": "address0",
      "city": "city4",
      "country": "country8",
      "email": "email2",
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

