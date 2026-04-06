
# Tagging Update Request Body

*This model accepts additional fields of type object.*

## Structure

`TaggingUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tagging` | [`TaggingUpdateRequest`](../../doc/models/tagging-update-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tagging": {
    "tag_guid": "tag_guid0",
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

