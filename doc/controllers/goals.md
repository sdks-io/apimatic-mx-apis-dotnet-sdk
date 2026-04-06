# Goals

Use these endpoints to create and manage goals for a `user`. You can also reposition goals to adjust their priority levels.

Every goal has a track type and a meta type.

The [track type](docs.mx.com/api-reference/platform-api/reference/goals/#goal-track-type) is the overall classification of the goal (debt, savings, retirement, or emergency fund) while the [meta type](docs.mx.com/api-reference/platform-api/reference/goals/#goal-meta-type) is the specific classification (like college, house, vacation, and so on).

```csharp
GoalsApi goalsApi = client.GoalsApi;
```

## Class Name

`GoalsApi`

## Methods

* [Create Goal](../../doc/controllers/goals.md#create-goal)
* [List Goals](../../doc/controllers/goals.md#list-goals)
* [Delete Goal](../../doc/controllers/goals.md#delete-goal)
* [Read Goal](../../doc/controllers/goals.md#read-goal)
* [Update Goal](../../doc/controllers/goals.md#update-goal)
* [Reposition Goals](../../doc/controllers/goals.md#reposition-goals)


# Create Goal

Create a goal. This endpoint accepts the optional `MX-Skip-Webhook` header and `skip_webhook` parameter.

```csharp
CreateGoalAsync(
    string acceptVersion,
    string userGuid,
    Models.GoalRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`GoalRequestBody`](../../doc/models/goal-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GoalResponseBody](../../doc/models/goal-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
GoalRequestBody body = new GoalRequestBody
{
};

try
{
    ApiResponse<GoalResponseBody> result = await goalsApi.CreateGoalAsync(
        acceptVersion,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Goals

List all goals a user can set.

```csharp
ListGoalsAsync(
    string acceptVersion,
    string accept,
    string userGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GoalsResponseBody](../../doc/models/goals-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accept = "application/json";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<GoalsResponseBody> result = await goalsApi.ListGoalsAsync(
        acceptVersion,
        accept,
        userGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Goal

Delete a goal.

```csharp
DeleteGoalAsync(
    string goalGuid,
    string userGuid,
    string acceptVersion,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `goalGuid` | `string` | Template, Required | The unique identifier for a goal. Defined by MX. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |

## Response Type

`Task`

## Example Usage

```csharp
string goalGuid = "goal_guid8";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string acceptVersion = "v20250224";
string accept = "application/json";
try
{
    await goalsApi.DeleteGoalAsync(
        goalGuid,
        userGuid,
        acceptVersion,
        accept
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Goal

Read a specific goal.

```csharp
ReadGoalAsync(
    string acceptVersion,
    string goalGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `goalGuid` | `string` | Template, Required | The unique identifier for a goal. Defined by MX. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GoalResponseBody](../../doc/models/goal-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string goalGuid = "goal_guid8";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<GoalResponseBody> result = await goalsApi.ReadGoalAsync(
        acceptVersion,
        goalGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Goal

This endpoint updates a specific goal.

```csharp
UpdateGoalAsync(
    string acceptVersion,
    string goalGuid,
    string userGuid,
    Models.UpdateGoalRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `goalGuid` | `string` | Template, Required | The unique identifier for a goal. Defined by MX. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`UpdateGoalRequestBody`](../../doc/models/update-goal-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GoalResponseBody](../../doc/models/goal-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string goalGuid = "goal_guid8";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
UpdateGoalRequestBody body = new UpdateGoalRequestBody
{
};

try
{
    ApiResponse<GoalResponseBody> result = await goalsApi.UpdateGoalAsync(
        acceptVersion,
        goalGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Reposition Goals

This endpoint repositions goal priority levels. If one goal is set to a lower priority, then any other goals need to be adjusted accordingly.

```csharp
RepositionGoalsAsync(
    string acceptVersion,
    string userGuid,
    Models.RepositionRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`RepositionRequestBody`](../../doc/models/reposition-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RepositionResponseBody](../../doc/models/reposition-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
RepositionRequestBody body = new RepositionRequestBody
{
};

try
{
    ApiResponse<RepositionResponseBody> result = await goalsApi.RepositionGoalsAsync(
        acceptVersion,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

