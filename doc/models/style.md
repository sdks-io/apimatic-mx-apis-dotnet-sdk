
# Style

Contains fields to customize the appearance of a widget.

*This model accepts additional fields of type object.*

## Structure

`Style`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FontName` | `string` | Required | Sets the widget's font. Pass any Google font to change it. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "font_name": "Roboto",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

