
# Accounts Merge Request

*This model accepts additional fields of type object.*

## Structure

`AccountsMergeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuids` | `List<string>` | Required | A list of account GUIDs to merge. Must include at least two GUIDs belonging to the same user. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_guids": [
    "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
    "ACT-e1b1e9e7-9436-4720-a1b5-f02373433bd4"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

