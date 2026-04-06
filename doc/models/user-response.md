
# User Response

*This model accepts additional fields of type object.*

## Structure

`UserResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Optional | The email address associated with the account. |
| `Guid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `Id` | `string` | Optional | The unique partner-defined identifier for the user. |
| `IsDisabled` | `bool?` | Optional | Indicates whether the user has been disabled. Defaults to `false`. |
| `Metadata` | `string` | Optional | Additional information you stored about the `user`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "email": "example@example.com",
  "guid": "USR-d74cb14f-fd0a-449f-991b-e0362a63d9c6",
  "id": "My-Unique-ID",
  "is_disabled": false,
  "metadata": "{\\\"first_name\\\": \\\"Steven\\\", \\\"last_name\\\": \\\"Universe\\\"}",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

