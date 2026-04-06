
# Payment Account Body

*This model accepts additional fields of type object.*

## Structure

`PaymentAccountBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentAccount` | [`PaymentAccount1`](../../doc/models/payment-account-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payment_account": {
    "account_guid": "account_guid2",
    "member_guid": "member_guid0",
    "user_guid": "user_guid8",
    "account_name": "account_name4",
    "account_number": {
      "key1": "val1",
      "key2": "val2"
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

