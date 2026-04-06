
# Statement Response

*This model accepts additional fields of type object.*

## Structure

`StatementResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuid` | `string` | Optional | The unique identifier for an account. Defined by MX. |
| `ContentHash` | `string` | Optional | An SHA-256 hash value of the statement's byte payload. |
| `CreatedAt` | `string` | Optional | The date and time the statement was created, represented in ISO 8601 format with a timestamp. |
| `Guid` | `string` | Optional | The unique identifier for the `statement`. Defined by MX. |
| `MemberGuid` | `string` | Optional | The unique identifier for the member. Defined by MX. |
| `UpdatedAt` | `string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `Uri` | `string` | Optional | A URI for accessing the byte payload of the `statement`. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "content_hash": "ca53785b812d00ef821c3d94bfd6e5bbc0020504410589b7ea8552169f021981",
  "created_at": "02/13/2025 18:08:00",
  "guid": "STA-737a344b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "updated_at": "02/13/2025 18:09:00",
  "uri": "uri/to/statement",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

