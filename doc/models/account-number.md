
# Account Number

*This model accepts additional fields of type object.*

## Structure

`AccountNumber`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuid` | `string` | Optional | The unique identifier for an account. Defined by MX. |
| `MemberGuid` | `string` | Optional | The unique identifier for the member. Defined by MX. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `AccountNumber` | `long?` | Optional | The banking account number associated with a particular account. |
| `Guid` | `string` | Optional | The unique identifier for the account number. Defined by MX. |
| `InstitutionNumber` | `object` | Optional | The three-digit number identifying a Canadian banking institution. |
| `LoanGuarantor` | `object` | Optional | The guarantor of the student loan. |
| `LoanReferenceNumber` | `object` | Optional | The reference number for the student loan. |
| `PassedValidation` | `object` | Optional | Indicates whether the account number has passed validation. |
| `RoutingNumber` | `int?` | Optional | The routing number for the `account`. |
| `SequenceNumber` | `object` | Optional | The sequence number for the account. |
| `TransitNumber` | `object` | Optional | The five-digit number identifying the branch of a Canadian financial institution. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "account_number": 6366816006,
  "guid": "ACN-68c0b681-78c2-4731-9b41-d6e8ae2846cf",
  "passed_validation": true,
  "routing_number": 242564563,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

