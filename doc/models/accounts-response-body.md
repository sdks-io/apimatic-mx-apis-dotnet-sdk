
# Accounts Response Body

*This model accepts additional fields of type object.*

## Structure

`AccountsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Accounts` | [`List<AccountResponse>`](../../doc/models/account-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accounts": [
    {
      "account_number": "account_number0",
      "account_ownership": "UNKNOWN",
      "annuity_policy_to_date": "annuity_policy_to_date8",
      "annuity_provider": "annuity_provider0",
      "annuity_term_year": 166,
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

