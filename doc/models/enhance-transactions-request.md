
# Enhance Transactions Request

*This model accepts additional fields of type object.*

## Structure

`EnhanceTransactionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `double?` | Optional | The monetary amount of the `transaction`. |
| `Description` | `string` | Required | The description of the `transaction` to be enhanced. |
| `ExtendedTransactionType` | `string` | Optional | The transaction type assigned by the partner. |
| `Id` | `string` | Required | The unique partner-defined identifier for the `transaction`. |
| `Memo` | `string` | Optional | This field contains additional descriptive information about the `transaction`. |
| `MerchantCategoryCode` | `int?` | Optional | The ISO 18245 category code for the `transaction`. |
| `Type` | [`Type?`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "description": "ubr* pending.uber.com",
  "extended_transaction_type": "partner_transaction_type",
  "id": "ID-123",
  "memo": "Additional-information*on_transaction",
  "merchant_category_code": 4121,
  "type": "DEBIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

