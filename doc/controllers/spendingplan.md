# Spendingplan

```csharp
SpendingplanApi spendingplanApi = client.SpendingplanApi;
```

## Class Name

`SpendingplanApi`

## Methods

* [Create Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#create-spending-plan-iteration-item)
* [List Spending Plan Iteration Items](../../doc/controllers/spendingplan.md#list-spending-plan-iteration-items)
* [Create Spending Plan](../../doc/controllers/spendingplan.md#create-spending-plan)
* [List Spending Plans](../../doc/controllers/spendingplan.md#list-spending-plans)
* [Delete Spending Plan Account](../../doc/controllers/spendingplan.md#delete-spending-plan-account)
* [Read Spending Plan Account](../../doc/controllers/spendingplan.md#read-spending-plan-account)
* [Delete Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#delete-spending-plan-iteration-item)
* [Read Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#read-spending-plan-iteration-item)
* [Update Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#update-spending-plan-iteration-item)
* [Delete Spending Plan](../../doc/controllers/spendingplan.md#delete-spending-plan)
* [Read Spending Plan User](../../doc/controllers/spendingplan.md#read-spending-plan-user)
* [List Spending Plan Accounts](../../doc/controllers/spendingplan.md#list-spending-plan-accounts)
* [List Spending Plan Iterations](../../doc/controllers/spendingplan.md#list-spending-plan-iterations)
* [Read Current Spending Plan Iteration](../../doc/controllers/spendingplan.md#read-current-spending-plan-iteration)
* [Read Spending Plan Iteration](../../doc/controllers/spendingplan.md#read-spending-plan-iteration)


# Create Spending Plan Iteration Item

This endpoint creates a new `spending_plan_iteration_item`.

```csharp
CreateSpendingPlanIterationItemAsync(
    string acceptVersion,
    string spendingPlanGuid,
    string userGuid,
    Models.SpendingPlanIterationItemCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`SpendingPlanIterationItemCreateRequestBody`](../../doc/models/spending-plan-iteration-item-create-request-body.md) | Body, Required | Iteration item to be created with required parameter (planned_amount) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanIterationItemResponse](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
SpendingPlanIterationItemCreateRequestBody body = new SpendingPlanIterationItemCreateRequestBody
{
    PlannedAmount = 61.11,
    CategoryGuid = "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
    ItemType = 1,
    ScheduledPaymentGuid = "SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b",
    TopLevelCategoryGuid = "CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8",
};

try
{
    ApiResponse<SpendingPlanIterationItemResponse> result = await spendingPlanApi.CreateSpendingPlanIterationItemAsync(
        acceptVersion,
        spendingPlanGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Spending Plan Iteration Items

Use this endpoint to list all the spending plan `iteration_items` associated with the `iteration`.

```csharp
ListSpendingPlanIterationItemsAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanIterationItemsResponseBody](../../doc/models/spending-plan-iteration-items-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<SpendingPlanIterationItemsResponseBody> result = await spendingPlanApi.ListSpendingPlanIterationItemsAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Create Spending Plan

This endpoint creates a new `spending_plan` for the user.

```csharp
CreateSpendingPlanAsync(
    string acceptVersion,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanResponse](../../doc/models/spending-plan-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<SpendingPlanResponse> result = await spendingPlanApi.CreateSpendingPlanAsync(
        acceptVersion,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Spending Plans

Use this endpoint to list all the spending plans associated with the user.

```csharp
ListSpendingPlansAsync(
    string acceptVersion,
    string userGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlansResponseBody](../../doc/models/spending-plans-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<SpendingPlansResponseBody> result = await spendingPlanApi.ListSpendingPlansAsync(
        acceptVersion,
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


# Delete Spending Plan Account

Use this endpoint to delete a `spending_plan_account`.

```csharp
DeleteSpendingPlanAccountAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    string spendingPlanAccountGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `spendingPlanAccountGuid` | `string` | Template, Required | The unique ID for the specified account. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
string spendingPlanAccountGuid = "ACT-e9f80fee-84da-7s7r-9a5e-0346g4279b4c";
try
{
    await spendingPlanApi.DeleteSpendingPlanAccountAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        spendingPlanAccountGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Spending Plan Account

Use this endpoint to read the attributes of a specific spending plan account according to its unique GUID.

```csharp
ReadSpendingPlanAccountAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    string spendingPlanAccountGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `spendingPlanAccountGuid` | `string` | Template, Required | The unique ID for the specified account. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanAccountResponse](../../doc/models/spending-plan-account-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
string spendingPlanAccountGuid = "ACT-e9f80fee-84da-7s7r-9a5e-0346g4279b4c";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<SpendingPlanAccountResponse> result = await spendingPlanApi.ReadSpendingPlanAccountAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        spendingPlanAccountGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Spending Plan Iteration Item

Use this endpoint to delete a spending plan `iteration_item`.

```csharp
DeleteSpendingPlanIterationItemAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    string iterationItemGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `string` | Template, Required | The unique ID for the `iteration_item`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
string iterationItemGuid = "SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3";
try
{
    await spendingPlanApi.DeleteSpendingPlanIterationItemAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        iterationItemGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Spending Plan Iteration Item

Use this endpoint to read the attributes of a specific spending plan `iteration_item` according to its unique GUID.

```csharp
ReadSpendingPlanIterationItemAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    string iterationItemGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `string` | Template, Required | The unique ID for the `iteration_item`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanIterationItemResponse](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
string iterationItemGuid = "SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<SpendingPlanIterationItemResponse> result = await spendingPlanApi.ReadSpendingPlanIterationItemAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        iterationItemGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Spending Plan Iteration Item

Use this endpoint to update an existing `spending_plan_iteration_item`.

```csharp
UpdateSpendingPlanIterationItemAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    string iterationItemGuid,
    Models.SpendingPlanIterationItemCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `string` | Template, Required | The unique ID for the `iteration_item`. |
| `body` | [`SpendingPlanIterationItemCreateRequestBody`](../../doc/models/spending-plan-iteration-item-create-request-body.md) | Body, Required | Iteration item to be updated with required parameter (planned_amount) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanIterationItemResponse](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
string iterationItemGuid = "SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3";
SpendingPlanIterationItemCreateRequestBody body = new SpendingPlanIterationItemCreateRequestBody
{
    PlannedAmount = 61.11,
    CategoryGuid = "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
    ItemType = 1,
    ScheduledPaymentGuid = "SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b",
    TopLevelCategoryGuid = "CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8",
};

try
{
    ApiResponse<SpendingPlanIterationItemResponse> result = await spendingPlanApi.UpdateSpendingPlanIterationItemAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        iterationItemGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Spending Plan

Use this endpoint to delete a user's `spending_plan`.

```csharp
DeleteSpendingPlanAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
try
{
    await spendingPlanApi.DeleteSpendingPlanAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Spending Plan User

Use this endpoint to read the attributes of a specific spending plan according to its unique GUID.

```csharp
ReadSpendingPlanUserAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanResponse](../../doc/models/spending-plan-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<SpendingPlanResponse> result = await spendingPlanApi.ReadSpendingPlanUserAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Spending Plan Accounts

Use this endpoint to list all the spending plan accounts associated with the spending plan.

```csharp
ListSpendingPlanAccountsAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanAccountsResponse](../../doc/models/spending-plan-accounts-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<SpendingPlanAccountsResponse> result = await spendingPlanApi.ListSpendingPlanAccountsAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Spending Plan Iterations

Use this endpoint to list all the spending plan `iterations` associated with the `spending_plan`.

```csharp
ListSpendingPlanIterationsAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanIterationsResponse](../../doc/models/spending-plan-iterations-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<SpendingPlanIterationsResponse> result = await spendingPlanApi.ListSpendingPlanIterationsAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Current Spending Plan Iteration

Use this endpoint to read the attributes of the current spending plan `iteration`.

```csharp
ReadCurrentSpendingPlanIterationAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanIterationResponse](../../doc/models/spending-plan-iteration-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<SpendingPlanIterationResponse> result = await spendingPlanApi.ReadCurrentSpendingPlanIterationAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Spending Plan Iteration

Use this endpoint to read the attributes of a specific spending plan `iteration` according to its `iteration_number`.

```csharp
ReadSpendingPlanIterationAsync(
    string acceptVersion,
    string userGuid,
    string spendingPlanGuid,
    int iterationNumber,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationNumber` | `int` | Template, Required | The current iteration number for the spending plan `iteration`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SpendingPlanIterationResponse](../../doc/models/spending-plan-iteration-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
int iterationNumber = 1;
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<SpendingPlanIterationResponse> result = await spendingPlanApi.ReadSpendingPlanIterationAsync(
        acceptVersion,
        userGuid,
        spendingPlanGuid,
        iterationNumber,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

