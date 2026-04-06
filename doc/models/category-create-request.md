
# Category Create Request

*This model accepts additional fields of type object.*

## Structure

`CategoryCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | `string` | Optional | Additional information you can store on the `category`. |
| `Name` | `string` | Required | The name of the category. |
| `ParentGuid` | `string` | Required | The unique identifier for the parent category. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": "some metadata",
  "name": "Online Shopping",
  "parent_guid": "CAT-aad51b46-d6f7-3da5-fd6e-492328b3023f",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

