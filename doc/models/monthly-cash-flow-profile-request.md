
# Monthly Cash Flow Profile Request

*This model accepts additional fields of type object.*

## Structure

`MonthlyCashFlowProfileRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GoalsContribution` | `double?` | Optional | The monthly dollar amount allocated for goals. |
| `UsesEstimatedGoalsContribution` | `bool?` | Optional | Determines if the user uses estimated goals contribution. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "goals_contribution": 500.0,
  "uses_estimated_goals_contribution": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

