
# Category Update Request Body

*This model accepts additional fields of type object.*

## Structure

`CategoryUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Category` | [`CategoryUpdateRequest`](../../doc/models/category-update-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "category": {
    "metadata": "metadata4",
    "name": "name2",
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

