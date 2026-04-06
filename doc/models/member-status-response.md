
# Member Status Response

*This model accepts additional fields of type object.*

## Structure

`MemberStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AggregatedAt` | `string` | Optional | The date and time the most recent aggregation-type job was started, given in ISO 8601 format with a time component.<br><br>A job will automatically be started when a member is created or its credentials are updated, unless the `skip_aggregation` parameter is used.<br><br>Jobs can also be started via manual aggregations, background aggregations, API endpoints, or when opening an MX widget.<br><br>A job can be a normal aggregation, or a premium job such as identification, verification, fetching statements, or fetching an extended transaction history.<br><br>If a member is deleted and then re-created with the `skip_aggregation` parameter set to `true` or if it is re-created within the throttle window (typically three hours), the previous value will be returned. |
| `Challenges` | [`List<ChallengeResponse>`](../../doc/models/challenge-response.md) | Optional | - |
| `ConnectionStatus` | [`ConnectionStatus?`](../../doc/models/connection-status.md) | Optional | The status of a user's connection to an institution. See [Member Connection Status](/api-reference/platform-api/reference/members#member-connection-statuses). |
| `Guid` | `string` | Optional | The unique identifier for the member. Defined by MX. |
| `HasProcessedAccountNumbers` | `bool?` | Optional | Indicates whether the member has processed account numbers. |
| `HasProcessedAccounts` | `bool?` | Optional | Indicates whether the member has processed accounts. |
| `HasProcessedTransactions` | `bool?` | Optional | Indicates whether the member has processed transactions. |
| `IsAuthenticated` | `bool?` | Optional | - |
| `IsBeingAggregated` | `bool?` | Optional | - |
| `SuccessfullyAggregatedAt` | `string` | Optional | The date and time when the member was last successfully aggregated, represented in ISO 8601 format with a timestamp. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "aggregated_at": "10/13/2016 18:07:57",
  "connection_status": "CONNECTED",
  "guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "has_processed_account_numbers": true,
  "has_processed_accounts": true,
  "has_processed_transactions": false,
  "is_authenticated": false,
  "is_being_aggregated": false,
  "successfully_aggregated_at": "10/13/2016 17:57:38",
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
    },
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
    },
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

