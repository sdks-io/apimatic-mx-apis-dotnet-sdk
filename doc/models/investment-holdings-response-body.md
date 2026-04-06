
# Investment Holdings Response Body

*This model accepts additional fields of type object.*

## Structure

`InvestmentHoldingsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InvestmentHoldings` | [`List<InvestmentHoldingResponse>`](../../doc/models/investment-holding-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "investment_holdings": [
    {
      "account_guid": "account_guid6",
      "cost_basis": 93.28,
      "coupon_yield": "coupon_yield6",
      "currency_code": "currency_code6",
      "current_price": 208.26,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid6",
      "cost_basis": 93.28,
      "coupon_yield": "coupon_yield6",
      "currency_code": "currency_code6",
      "current_price": 208.26,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid6",
      "cost_basis": 93.28,
      "coupon_yield": "coupon_yield6",
      "currency_code": "currency_code6",
      "current_price": 208.26,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "pagination": {
    "current_page": 76,
    "per_page": 54,
    "total_entries": 184,
    "total_pages": 88,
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

