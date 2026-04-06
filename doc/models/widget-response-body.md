
# Widget Response Body

*This model accepts additional fields of type object.*

## Structure

`WidgetResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WidgetUrl` | [`WidgetResponse`](../../doc/models/widget-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "widget_url": {
    "type": "trends_widget",
    "url": "url6",
    "user_id": "user_id0",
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

