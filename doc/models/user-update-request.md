
# User Update Request

*This model accepts additional fields of type object.*

## Structure

`UserUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Optional | The email address associated with the account. |
| `Id` | `string` | Optional | The unique partner-defined identifier for the user. |
| `IsDisabled` | `bool?` | Optional | Indicates whether the user has been disabled. Defaults to `false`. |
| `Metadata` | `string` | Optional | Additional information you can store about the `user`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "email": "example@example.com",
  "id": "My-Unique-ID",
  "is_disabled": false,
  "metadata": "{\\\"first_name\\\": \\\"Steven\\\", \\\"last_name\\\": \\\"Universe\\\"}",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

