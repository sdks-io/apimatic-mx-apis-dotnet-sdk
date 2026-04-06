# Budgets

Use these endpoints to create and manage budgets for your end users.

You can create a budget for a specific category or autogenerate a budget for several categories based on existing transactions.

Each budget has a `category_guid`, relating to one of the [categories](docs.mx.com/api-reference/platform-api/reference/categories#default-categories-and-subcategories).

```csharp
BudgetsApi budgetsApi = client.BudgetsApi;
```

## Class Name

`BudgetsApi`

## Methods

* [Auto Generate Budgets](../../doc/controllers/budgets.md#auto-generate-budgets)
* [Create Budget](../../doc/controllers/budgets.md#create-budget)
* [List All Budgets](../../doc/controllers/budgets.md#list-all-budgets)
* [Read Specific Budget](../../doc/controllers/budgets.md#read-specific-budget)
* [Update Specific Budget](../../doc/controllers/budgets.md#update-specific-budget)
* [Delete Budget](../../doc/controllers/budgets.md#delete-budget)


# Auto Generate Budgets

This endpoint will automatically create budgets for several categories based on existing transactions; these budgets are returned as an array. Specifically, budgets will only be generated if the `user` has at least one `transaction` in a given category during each of the two previous calendar months. For example, if the request is made on March 6, and there is at least one "Bills & Utilities" `transaction` in both January and February, a budget will be generated for "Bills & Utilities." If there are two "Bills & Utilities" transactions in February but none in January, no budget will be generated for that category. If budgets already exist for particular categories, new budgets will be generated and returned based on the available transactions. If one or more budgets remain unchanged, they will nevertheless be returned in the response. If no transaction data for the `user` meet the above criteria, a `422 Unprocessable Entity` error will be returned with status code 4221 along with the message, `There aren't enough transactions to automatically create any budgets`.

```csharp
AutoGenerateBudgetsAsync(
    string acceptVersion,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.BudgetResponseBody](../../doc/models/budget-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<BudgetResponseBody> result = await budgetsApi.AutoGenerateBudgetsAsync(
        acceptVersion,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Create Budget

Create a budget. This endpoint accepts the optional `MX-Skip-Webhook` header and `skip_webhook` parameter. You cannot create a duplicate budget. For example, if you attempt to create a budget for "Gas", but that budget already exist, the request will fail. You can retrieve a list of all existing categories by using the List Categories endpoint.

```csharp
CreateBudgetAsync(
    string acceptVersion,
    string userGuid,
    Models.BudgetCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`BudgetCreateRequestBody`](../../doc/models/budget-create-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.BudgetResponseBody](../../doc/models/budget-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
BudgetCreateRequestBody body = new BudgetCreateRequestBody
{
};

try
{
    ApiResponse<BudgetResponseBody> result = await budgetsApi.CreateBudgetAsync(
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


# List All Budgets

List all budgets

```csharp
ListAllBudgetsAsync(
    string acceptVersion,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.BudgetResponseBody](../../doc/models/budget-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<BudgetResponseBody> result = await budgetsApi.ListAllBudgetsAsync(
        acceptVersion,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Specific Budget

Read a specific budget.

```csharp
ReadSpecificBudgetAsync(
    string acceptVersion,
    string userGuid,
    string budgetGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `budgetGuid` | `string` | Template, Required | The unique identifier for the budget. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.BudgetResponseBody](../../doc/models/budget-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string budgetGuid = "budget_guid6";
try
{
    ApiResponse<BudgetResponseBody> result = await budgetsApi.ReadSpecificBudgetAsync(
        acceptVersion,
        userGuid,
        budgetGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Specific Budget

Update a specific budget.

```csharp
UpdateSpecificBudgetAsync(
    string acceptVersion,
    string userGuid,
    string budgetGuid,
    Models.BudgetUpdateRequestBody body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `budgetGuid` | `string` | Template, Required | The unique identifier for the budget. Defined by MX. |
| `body` | [`BudgetUpdateRequestBody`](../../doc/models/budget-update-request-body.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.BudgetResponseBody](../../doc/models/budget-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string budgetGuid = "budget_guid6";
try
{
    ApiResponse<BudgetResponseBody> result = await budgetsApi.UpdateSpecificBudgetAsync(
        acceptVersion,
        userGuid,
        budgetGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Budget

Delete a budget.

```csharp
DeleteBudgetAsync(
    string acceptVersion,
    string userGuid,
    string budgetGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `budgetGuid` | `string` | Template, Required | The unique identifier for the budget. Defined by MX. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string budgetGuid = "budget_guid6";
try
{
    await budgetsApi.DeleteBudgetAsync(
        acceptVersion,
        userGuid,
        budgetGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

