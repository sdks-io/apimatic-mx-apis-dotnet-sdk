
# Tag Update Request Body

*This model accepts additional fields of type object.*

## Structure

`TagUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tag` | [`TagUpdateRequest`](../../doc/models/tag-update-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tag": {
    "name": "name6",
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

