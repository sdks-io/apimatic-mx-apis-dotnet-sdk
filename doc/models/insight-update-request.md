
# Insight Update Request

*This model accepts additional fields of type object.*

## Structure

`InsightUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HasBeenDisplayed` | `bool?` | Optional | Indicates whether the insight has been shown to the end user. |
| `IsDismissed` | `bool?` | Optional | Indicates whether the insight has been dismissed by the user. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "has_been_displayed": false,
  "is_dismissed": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

