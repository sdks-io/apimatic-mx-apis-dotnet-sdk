
# Account Owner Response

*This model accepts additional fields of type object.*

## Structure

`AccountOwnerResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuid` | `string` | Optional | The unique identifier for an account. Defined by MX. |
| `Address` | `string` | Optional | The account owner's street address. |
| `City` | `string` | Optional | The account owner's city. |
| `Country` | `string` | Optional | The account owner's country. |
| `Email` | `string` | Optional | The email address associated with the account. |
| `FirstName` | `string` | Optional | The account owner's first name. This may also include a middle name. This field will be `null` unless name splitting has been enabled. Contact MX to have this feature enabled. |
| `Guid` | `string` | Optional | Unique identifier for the account owner. Defined by MX. |
| `LastName` | `string` | Optional | The last name of the account holder. |
| `MemberGuid` | `string` | Optional | The unique identifier for the member. Defined by MX. |
| `OwnerName` | `string` | Optional | The account owner's name. |
| `Phone` | `string` | Optional | The account owner's phone number. |
| `PostalCode` | `string` | Optional | The account owner's postal code. |
| `State` | `string` | Optional | The account owner's state. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "address": "3541 Adrian Street",
  "city": "Middlesex",
  "country": "US",
  "email": "example@example.com",
  "first_name": "Josh",
  "guid": "ACO-63dc7714-6fc0-4aa2-a069-c06cdccd1af9",
  "last_name": "Smith",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "owner_name": "Josh Smith",
  "phone": "555-555-5555",
  "postal_code": "00000-0000",
  "state": "VA",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

