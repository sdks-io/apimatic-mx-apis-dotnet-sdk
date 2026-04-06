
# Classification

*This model accepts additional fields of type object.*

## Structure

`Classification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ParentClass` | [`ParentClass?`](../../doc/models/parent-class.md) | Optional | - |
| `Guid` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "parent_class": "Deposit",
  "guid": "MNC-3ad50f86-60d0-4545-a1f9-e66c2ac40f69",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

