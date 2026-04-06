
# Category Response Body

*This model accepts additional fields of type object.*

## Structure

`CategoryResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Category` | [`CategoryResponse`](../../doc/models/category-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "category": {
    "created_at": "created_at0",
    "guid": "guid6",
    "is_default": false,
    "is_income": false,
    "metadata": "metadata4",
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

