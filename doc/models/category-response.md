
# Category Response

*This model accepts additional fields of type object.*

## Structure

`CategoryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreatedAt` | `string` | Optional | The date and time the category was created, represented in ISO 8601 format with a timestamp. |
| `Guid` | `string` | Optional | The unique identifier for the category. Defined by MX. |
| `IsDefault` | `bool?` | Optional | Indicates whether the category is an MX-created default category. This will always be `false` for custom categories. |
| `IsIncome` | `bool?` | Optional | Indicates whether the transaction is income. |
| `Metadata` | `string` | Optional | Additional information you stored on the `category`. |
| `Name` | `string` | Optional | The name of the category. |
| `ParentGuid` | `string` | Optional | The unique identifier for the parent category. Defined by MX. |
| `UpdatedAt` | `string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "guid": "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874",
  "is_default": true,
  "is_income": false,
  "metadata": "some metadata",
  "name": "Auto Insurance",
  "parent_guid": "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874",
  "updated_at": "02/13/2025 18:09:00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

