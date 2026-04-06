
# Challenge Response

*This model accepts additional fields of type object.*

## Structure

`ChallengeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FieldName` | `string` | Optional | - |
| `Guid` | `string` | Optional | - |
| `ImageData` | `string` | Optional | - |
| `ImageOptions` | [`List<ImageOptionResponse>`](../../doc/models/image-option-response.md) | Optional | - |
| `Label` | `string` | Optional | - |
| `Options` | [`List<OptionResponse>`](../../doc/models/option-response.md) | Optional | - |
| `Type` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "Who is this guy?",
  "guid": "CRD-ce76d2e3-86bd-ec4a-ec52-eb53b5194bf5",
  "image_data": "Who is this guy?",
  "label": "Who is this guy?",
  "type": "IMAGE_DATA",
  "image_options": [
    {
      "data_uri": "data_uri0",
      "guid": "guid6",
      "label": "label2",
      "value": "value4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "data_uri": "data_uri0",
      "guid": "guid6",
      "label": "label2",
      "value": "value4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

