
# Insight Update Request Body

*This model accepts additional fields of type object.*

## Structure

`InsightUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Insight` | [`InsightUpdateRequest`](../../doc/models/insight-update-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "insight": {
    "has_been_displayed": false,
    "is_dismissed": false,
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

