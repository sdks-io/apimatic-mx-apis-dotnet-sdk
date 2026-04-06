
# Credit Card Product Response

*This model accepts additional fields of type object.*

## Structure

`CreditCardProductResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreditCardProduct` | [`CreditCardProduct`](../../doc/models/credit-card-product.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "credit_card_product": {
    "annual_fee": 110.08,
    "duration_of_introductory_rate_on_balance_transfer": 24,
    "duration_of_introductory_rate_on_purchases": 88,
    "guid": "guid2",
    "has_cashback_rewards": false,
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

