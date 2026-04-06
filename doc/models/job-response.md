
# Job Response

*This model accepts additional fields of type object.*

## Structure

`JobResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreatedAt` | `string` | Optional | The date and time the institution was created, represented in ISO 8601 format with a timestamp. |
| `ErrorMessage` | `string` | Optional | If the job returns an error, this field will contain the message of the error. |
| `ErrorMessageCode` | `string` | Optional | Date and time the job finished, represented in ISO 8601 format with timestamp. |
| `FinishedAt` | `string` | Optional | The date and time the job finished, represented in ISO 8601 format with a timestamp. |
| `InstitutionGuid` | `string` | Optional | Unique identifier for the institution the job is attached to. Defined by MX. |
| `IsAuthenticated` | `bool?` | Optional | If the member's credentials have been authenticated, this field will be true. Otherwise, this field will be false. |
| `MemberGuid` | `string` | Optional | Unique identifier for the member the job is attached to. Defined by MX. |
| `StartedAt` | `string` | Optional | Date and time the job started, represented in ISO 8601 format with timestamp. |
| `Status` | `int?` | Optional | The status of the job. |
| `StatusName` | `object` | Optional | The name of the status. |
| `UpdatedAt` | `string` | Optional | Date and time the job was updated, represented in ISO 8601 format with timestamp. |
| `UserGuid` | `string` | Optional | Unique identifier for the user the job is attached to. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "finished_at": "06/16/2022 18:42:43",
  "institution_guid": "INS-1572a04c-912b-59bf-5841-332c7dfafaef",
  "is_authenticated": true,
  "member_guid": "MBR-84ca0882-ad6c-4f10-817f-c8c0de7424fa",
  "started_at": "06/16/2022 18:42:30",
  "status": 6,
  "status_name": "COMPLETED",
  "updated_at": "06/16/2022 18:42:43",
  "user_guid": "USR-11141024-90b3-1bce-cac9-c06ced52ab4c",
  "error_message": "error_message6",
  "error_message_code": "error_message_code6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

