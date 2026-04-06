
# Repeating Transaction

*This model accepts additional fields of type object.*

## Structure

`RepeatingTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RepeatingTransactionType` | [`RepeatingTransactionType?`](../../doc/models/repeating-transaction-type.md) | Optional | The type of repeating transaction. |
| `RecurrenceType` | [`RecurrenceType?`](../../doc/models/recurrence-type.md) | Optional | The recurrence type of the repeating transaction. |
| `Guid` | `string` | Optional | The unique identifier for the repeating transaction. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "RPT-065b8b1d-826a-45ce-8487-60ca1510e72a",
  "repeating_transaction_type": "BILL",
  "recurrence_type": "EVERY_OTHER_WEEK",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

