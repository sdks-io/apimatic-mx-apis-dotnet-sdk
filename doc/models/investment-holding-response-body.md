
# Investment Holding Response Body

*This model accepts additional fields of type object.*

## Structure

`InvestmentHoldingResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InvestmentHolding` | [`InvestmentHoldingResponse`](../../doc/models/investment-holding-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "investment_holding": {
    "account_guid": "account_guid0",
    "cost_basis": 79.68,
    "coupon_yield": "coupon_yield0",
    "currency_code": "currency_code0",
    "current_price": 35.3,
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

