
# Tag Response Body

*This model accepts additional fields of type object.*

## Structure

`TagResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tag` | [`TagResponse`](../../doc/models/tag-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tag": {
    "guid": "guid0",
    "name": "name6",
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

