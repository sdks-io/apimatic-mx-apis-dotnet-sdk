
# Reposition Request Body

*This model accepts additional fields of type object.*

## Structure

`RepositionRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Goals` | [`List<RepositionRequest>`](../../doc/models/reposition-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "goals": [
    {
      "guid": "guid4",
      "position": 184,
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

