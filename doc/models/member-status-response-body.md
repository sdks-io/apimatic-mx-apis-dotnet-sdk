
# Member Status Response Body

*This model accepts additional fields of type object.*

## Structure

`MemberStatusResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Member` | [`MemberStatusResponse`](../../doc/models/member-status-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "member": {
    "aggregated_at": "aggregated_at6",
    "challenges": [
      {
        "field_name": "field_name2",
        "guid": "guid2",
        "image_data": "image_data8",
        "image_options": [
          {
            "data_uri": "data_uri0",
            "guid": "guid6",
            "label": "label2",
            "value": "value4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "data_uri": "data_uri0",
            "guid": "guid6",
            "label": "label2",
            "value": "value4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "data_uri": "data_uri0",
            "guid": "guid6",
            "label": "label2",
            "value": "value4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "label": "label8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "connection_status": "CONNECTED",
    "guid": "guid0",
    "has_processed_account_numbers": false,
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

