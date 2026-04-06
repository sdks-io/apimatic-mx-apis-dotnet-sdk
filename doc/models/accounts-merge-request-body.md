
# Accounts Merge Request Body

*This model accepts additional fields of type object.*

## Structure

`AccountsMergeRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`AccountsMergeRequest`](../../doc/models/accounts-merge-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account": {
    "account_guids": [
      "account_guids1",
      "account_guids2"
    ],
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

