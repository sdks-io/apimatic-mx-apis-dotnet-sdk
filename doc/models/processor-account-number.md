
# Processor Account Number

*This model accepts additional fields of type object.*

## Structure

`ProcessorAccountNumber`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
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
  "account_number": 6366816006,
  "guid": "ACN-68c0b681-78c2-4731-9b41-d6e8ae2846cf",
  "passed_validation": true,
  "routing_number": 242564563,
  "institution_number": {
    "key1": "val1",
    "key2": "val2"
  },
  "loan_guarantor": {
    "key1": "val1",
    "key2": "val2"
  },
  "loan_reference_number": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

