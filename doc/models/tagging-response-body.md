
# Tagging Response Body

*This model accepts additional fields of type object.*

## Structure

`TaggingResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tagging` | [`TaggingResponse`](../../doc/models/tagging-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tagging": {
    "guid": "guid0",
    "member_is_managed_by_user": false,
    "tag_guid": "tag_guid0",
    "transaction_guid": "transaction_guid2",
    "user_guid": "user_guid8",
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

