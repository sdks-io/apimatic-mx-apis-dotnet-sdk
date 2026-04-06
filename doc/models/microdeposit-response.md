
# Microdeposit Response

*This model accepts additional fields of type object.*

## Structure

`MicrodepositResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ErrorMessage` | `string` | Optional | A message describing an error that occurred. |
| `Guid` | `string` | Optional | The unique identifier for the microdeposit. Defined by MX. |
| `InstitutionCode` | `string` | Optional | The code identifying a financial institution. |
| `InstitutionName` | `string` | Optional | An easy-to-read name for an institution. May be `null` for institutions that are not in the MX system. |
| `Status` | `string` | Optional | The name of the current status. See [Microdeposit Statuses](/api-reference/platform-api/reference/microdeposits#microdeposit-statuseses). |
| `UpdatedAt` | `string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `VerifiedAt` | `string` | Optional | The date and time at which the microdeposit status changed from `DEPOSITED` to `VERIFIED`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "MIC-09ba578e-8448-4f7f-89e1-b62ff2517edb",
  "institution_code": "mxbank",
  "institution_name": "MX Bank",
  "status": "INITIATED",
  "updated_at": "02/13/2025 18:09:00",
  "error_message": "error_message4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

