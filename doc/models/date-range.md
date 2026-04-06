
# Date Range

Only use this option if the `widget_type` is set to `spending_widget`. When used with the Legacy Spending widget, used to filter by date range. Set the `date_range` using `start_date` (string) and `end_date` (string).

*This model accepts additional fields of type object.*

## Structure

`DateRange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StartDate` | `string` | Optional | The start date of the range in `YYYY-MM-DD` format. |
| `EndDate` | `string` | Optional | The end date of the range in `YYYY-MM-DD` format. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "start_date": "2023-01-01",
  "end_date": "2023-12-31",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

