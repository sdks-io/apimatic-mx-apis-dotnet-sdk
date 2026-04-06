
# Scheduled Payments Response Body

*This model accepts additional fields of type object.*

## Structure

`ScheduledPaymentsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ScheduledPayments` | [`List<ScheduledPaymentResponse>`](../../doc/models/scheduled-payment-response.md) | Optional | - |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "scheduled_payments": [
    {
      "amount": 56.72,
      "created_at": "created_at8",
      "description": "description0",
      "guid": "guid4",
      "is_completed": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "amount": 56.72,
      "created_at": "created_at8",
      "description": "description0",
      "guid": "guid4",
      "is_completed": false,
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

