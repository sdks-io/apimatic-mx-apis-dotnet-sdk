
# Goal Response

*This model accepts additional fields of type object.*

## Structure

`GoalResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuid` | `string` | Optional | The unique identifier for an account. Defined by MX. |
| `Amount` | `double?` | Optional | The amount of the `goal`. |
| `CompletedAt` | `string` | Optional | Date and time the `goal` was completed, represented in ISO 8601 format with a timestamp. |
| `CurrentAmount` | `double?` | Optional | The current amount of the `goal`. |
| `GoalTypeName` | [`GoalTypeName?`](../../doc/models/goal-type-name.md) | Optional | The type of goal. Can be `SAVE_AMOUNT` or `PAYOFF`. |
| `Guid` | `string` | Optional | Unique identifier for the goal. Defined by MX. |
| `HasBeenSpent` | `bool?` | Optional | Determines if the goal has been spent. |
| `IsComplete` | `bool?` | Optional | Determines if the goal is complete. |
| `Metadata` | `string` | Optional | Additional information you stored about the `goal`. |
| `MetaTypeName` | `string` | Optional | The category of the `goal`. |
| `Name` | `string` | Optional | The name of the `goal`. |
| `Position` | `int?` | Optional | The priority of the `goal` in relation to multiple goals. |
| `ProjectedToCompleteAt` | `string` | Optional | Date and time the `goal` is projected to be completed. |
| `TargetedToCompleteAt` | `string` | Optional | Date and time the `goal` is to complete. Intended for users to set their own goal completion dates. |
| `TrackTypeName` | [`TrackTypeName?`](../../doc/models/track-type-name.md) | Optional | The track of the `goal`. |
| `UserGuid` | `string` | Optional | The unique identifier for the the user. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "amount": 4500.0,
  "completed_at": "08/15/2025 10:30:00",
  "current_amount": 1500.0,
  "goal_type_name": "SAVE_AMOUNT",
  "guid": "GOL-f223463-4355-48d0-rce7-fe2rb345617c",
  "has_been_spent": false,
  "is_complete": false,
  "metadata": "Additional information",
  "meta_type_name": "VACATION",
  "name": "Save for Europe",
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

