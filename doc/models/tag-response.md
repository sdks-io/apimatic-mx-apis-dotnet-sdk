
# Tag Response

*This model accepts additional fields of type object.*

## Structure

`TagResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Guid` | `string` | Optional | The unique identifier for the tag. Defined by MX. |
| `Name` | `string` | Optional | The name of the tag. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "TAG-aef36e72-6294-4c38-844d-e573e80aed52",
  "name": "MY TAG",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

