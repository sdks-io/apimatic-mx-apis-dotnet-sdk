
# Category Update Request

*This model accepts additional fields of type object.*

## Structure

`CategoryUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | `string` | Optional | Additional information you can store on the `category`. |
| `Name` | `string` | Optional | The name of the category. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": "some metadata",
  "name": "Web shopping",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

