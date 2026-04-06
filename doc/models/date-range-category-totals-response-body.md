
# Date Range Category Totals Response Body

*This model accepts additional fields of type object.*

## Structure

`DateRangeCategoryTotalsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DateRangeCategoryTotals` | [`List<DateRangeCategoryTotalsResponse>`](../../doc/models/date-range-category-totals-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "date_range_category_totals": [
    {
      "category_guid": "category_guid4",
      "end_date": 20,
      "start_date": 96,
      "total": 92.78,
      "user_guid": "user_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "category_guid": "category_guid4",
      "end_date": 20,
      "start_date": 96,
      "total": 92.78,
      "user_guid": "user_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "category_guid": "category_guid4",
      "end_date": 20,
      "start_date": 96,
      "total": 92.78,
      "user_guid": "user_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

