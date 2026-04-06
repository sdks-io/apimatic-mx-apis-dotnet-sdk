
# Account Response Body

*This model accepts additional fields of type object.*

## Structure

`AccountResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`AccountResponse`](../../doc/models/account-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account": {
    "account_number": "account_number0",
    "account_ownership": "UNKNOWN",
    "annuity_policy_to_date": "annuity_policy_to_date8",
    "annuity_provider": "annuity_provider0",
    "annuity_term_year": 94,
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

