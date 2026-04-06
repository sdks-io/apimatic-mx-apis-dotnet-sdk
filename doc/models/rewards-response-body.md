
# Rewards Response Body

*This model accepts additional fields of type object.*

## Structure

`RewardsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Rewards` | [`List<Reward>`](../../doc/models/reward.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "rewards": [
    {
      "account_guid": "account_guid6",
      "member_guid": "member_guid4",
      "user_guid": "user_guid2",
      "balance_type": "balance_type4",
      "balance": 224.54,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid6",
      "member_guid": "member_guid4",
      "user_guid": "user_guid2",
      "balance_type": "balance_type4",
      "balance": 224.54,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid6",
      "member_guid": "member_guid4",
      "user_guid": "user_guid2",
      "balance_type": "balance_type4",
      "balance": 224.54,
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

