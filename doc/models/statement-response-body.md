
# Statement Response Body

*This model accepts additional fields of type object.*

## Structure

`StatementResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Statement` | [`StatementResponse`](../../doc/models/statement-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "statement": {
    "account_guid": "account_guid6",
    "content_hash": "content_hash2",
    "created_at": "created_at8",
    "guid": "guid4",
    "member_guid": "member_guid4",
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

