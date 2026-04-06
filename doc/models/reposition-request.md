
# Reposition Request

*This model accepts additional fields of type object.*

## Structure

`RepositionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Guid` | `string` | Required | The unique identifier for the goal. Defined by MX. |
| `Position` | `int` | Required | The priority of the goal in relation to multiple goals. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "GOL-97665947-235c-b213-ca25-8cf0174774f5",
  "position": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

