
# Goals Response

*This model accepts additional fields of type object.*

## Structure

`GoalsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuid` | `string` | Optional | The unique identifier for an account. Defined by MX. |
| `Amount` | `double?` | Optional | The amount of the `goal`. |
| `CurrentAmount` | `double?` | Optional | The current amount of the `goal`. |
| `Guid` | `string` | Optional | The unique identifier for the goal. Defined by MX. |
| `GoalTypeName` | [`GoalTypeName?`](../../doc/models/goal-type-name.md) | Optional | The type of goal. Can be `SAVE_AMOUNT` or `PAYOFF`. |
| `MetaTypeName` | `string` | Optional | The category of the goal. |
| `Name` | `string` | Optional | The name of the goal. |
| `CompletedAt` | `string` | Optional | Date and time the `goal` was completed, represented in ISO 8601 format with a timestamp. |
| `HasBeenSpent` | `bool?` | Optional | Determines if the goal has been spent. |
| `IsComplete` | `bool?` | Optional | Determines if the goal is complete. |
| `Metadata` | `string` | Optional | Additional information you stored about the `goal`. |
| `Position` | `int?` | Optional | The priority of the goal in relation to multiple goals. |
| `ProjectedToCompleteAt` | `string` | Optional | The date on which the project was completed. |
| `TargetedToCompleteAt` | `string` | Optional | Date and time the goal is to complete, represented in ISO 8601 format with timestamp. Intended for users to set their own goal completion dates. |
| `TrackTypeName` | [`TrackTypeName?`](../../doc/models/track-type-name.md) | Optional | The track of the `goal`. |
| `UserGuid` | `string` | Optional | The unique identifier for the the user. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "amount": 4500.0,
  "current_amount": 1500.0,
  "guid": "GOL-524ca5db-a2d5-44f3-b048-16de16059024",
  "goal_type_name": "SAVE_AMOUNT",
  "meta_type_name": "VACATION",
  "name": "Save for Europe",
  "completed_at": "08/15/2025 10:30:00",
  "has_been_spent": false,
  "is_complete": false,
  "metadata": "Additional information",
  "position": 3,
  "projected_to_complete_at": "06/14/2022 16:03:53",
  "targeted_to_complete_at": "2026-12-08 00:00:00.000000",
  "track_type_name": "SAVINGS_TRACK",
  "user_guid": "USR-11141024-90b3-1bce-cac9-c06ced52ab4c",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

