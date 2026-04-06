
# Image Option Response

*This model accepts additional fields of type object.*

## Structure

`ImageOptionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DataUri` | `string` | Optional | - |
| `Guid` | `string` | Optional | - |
| `Label` | `string` | Optional | - |
| `MValue` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "data_uri": "data:image/png;base64,iVBORw0KGgoAAAANSUh ... more image data ...",
  "guid": "CRD-ce76d2e3-86bd-ec4a-ec52-eb53b5194bf5",
  "label": "IMAGE_1",
  "value": "image_data",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

