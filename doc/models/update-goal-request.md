
# Update Goal Request

*This model accepts additional fields of type object.*

## Structure

`UpdateGoalRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuid` | `string` | Optional | The unique identifier for an account. Defined by MX. |
| `Amount` | `double?` | Optional | The amount of the `goal`. |
| `GoalTypeName` | [`GoalTypeName?`](../../doc/models/goal-type-name.md) | Optional | The type of goal. Can be `SAVE_AMOUNT` or `PAYOFF`. |
| `MetaTypeName` | `string` | Optional | The category of the goal. |
| `Name` | `string` | Optional | The name of the goal. |
| `CompletedAt` | `string` | Optional | Date and time the `goal` was completed, represented in ISO 8601 format with a timestamp. |
| `HasBeenSpent` | `bool?` | Optional | Determines if the goal has been spent. |
| `IsComplete` | `bool?` | Optional | Determines if the goal is complete. |
| `Metadata` | `string` | Optional | Additional information you can store about the `goal`. |
| `Position` | `int?` | Optional | The priority of the `goal` in relation to multiple goals. |
| `TargetedToCompleteAt` | `string` | Optional | Date and time the goal is to complete. Intended for users to set their own goal completion dates. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "amount": 4500.0,
  "goal_type_name": "SAVE_AMOUNT",
  "meta_type_name": "VACATION",
  "name": "Save for Europe",
  "completed_at": "08/15/2025 10:30:00",
  "has_been_spent": false,
  "is_complete": false,
  "metadata": "Additional information",
  "position": 3,
  "targeted_to_complete_at": "2026-12-08 00:00:00.000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

