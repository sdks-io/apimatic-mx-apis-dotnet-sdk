
# Credential Response

*This model accepts additional fields of type object.*

## Structure

`CredentialResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DisplayOrder` | `int?` | Optional | - |
| `FieldName` | `string` | Optional | - |
| `FieldType` | `string` | Optional | - |
| `Guid` | `string` | Optional | - |
| `Label` | `string` | Optional | - |
| `Type` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "display_order": 1,
  "field_name": "LOGIN",
  "field_type": "TEXT",
  "guid": "CRD-1ec152cd-e628-e81a-e852-d1e7104624da",
  "label": "Username",
  "type": "TEXT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

