# Insights

Use these endpoints to build customizable user experiences in UIs powered by our Financial Insights data.

With Financial Insights, your users will receive personalized insights based on their transaction history.

Want to learn more about the product? See [Financial Insights](docs.mx.com/products/experience/insights).

Looking for a guide to use these endpoints? See [Build Your Own Insights UI](docs.mx.com/products/experience/insights/integration-guides/insights-api-guide).

```csharp
InsightsApi insightsApi = client.InsightsApi;
```

## Class Name

`InsightsApi`

## Methods

* [List Insights by Account](../../doc/controllers/insights.md#list-insights-by-account)
* [List Insights User](../../doc/controllers/insights.md#list-insights-user)
* [List Categories Insight](../../doc/controllers/insights.md#list-categories-insight)
* [List Accounts Insight](../../doc/controllers/insights.md#list-accounts-insight)
* [List Merchants Insight](../../doc/controllers/insights.md#list-merchants-insight)
* [List Scheduled Payments Insight](../../doc/controllers/insights.md#list-scheduled-payments-insight)
* [List Transactions Insight](../../doc/controllers/insights.md#list-transactions-insight)
* [Read Insight User](../../doc/controllers/insights.md#read-insight-user)
* [Update Insight](../../doc/controllers/insights.md#update-insight)
* [List Insights by Transaction](../../doc/controllers/insights.md#list-insights-by-transaction)


# List Insights by Account

Use this endpoint to list all insights associated with an account GUID.

```csharp
ListInsightsByAccountAsync(
    string acceptVersion,
    string accountGuid,
    string userGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InsightsResponseBody](../../doc/models/insights-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<InsightsResponseBody> result = await insightsApi.ListInsightsByAccountAsync(
        acceptVersion,
        accountGuid,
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


# List Insights User

Use this endpoint to list all the insights associated with the user.

```csharp
ListInsightsUserAsync(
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
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InsightsResponseBody](../../doc/models/insights-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<InsightsResponseBody> result = await insightsApi.ListInsightsUserAsync(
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


# List Categories Insight

Use this endpoint to list all the categories associated with the insight.

```csharp
ListCategoriesInsightAsync(
    string acceptVersion,
    string userGuid,
    string insightGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CategoriesResponseBody](../../doc/models/categories-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string insightGuid = "BET-1234-abcd";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<CategoriesResponseBody> result = await insightsApi.ListCategoriesInsightAsync(
        acceptVersion,
        userGuid,
        insightGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Accounts Insight

Use this endpoint to list all the accounts associated with the insight.

```csharp
ListAccountsInsightAsync(
    string acceptVersion,
    string userGuid,
    string insightGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountsResponseBody](../../doc/models/accounts-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string insightGuid = "BET-1234-abcd";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<AccountsResponseBody> result = await insightsApi.ListAccountsInsightAsync(
        acceptVersion,
        userGuid,
        insightGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Merchants Insight

Use this endpoint to list all the merchants associated with the insight.

```csharp
ListMerchantsInsightAsync(
    string acceptVersion,
    string userGuid,
    string insightGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MerchantsResponseBody](../../doc/models/merchants-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string insightGuid = "BET-1234-abcd";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<MerchantsResponseBody> result = await insightsApi.ListMerchantsInsightAsync(
        acceptVersion,
        userGuid,
        insightGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Scheduled Payments Insight

Use this endpoint to list all the scheduled payments associated with the insight.

```csharp
ListScheduledPaymentsInsightAsync(
    string acceptVersion,
    string userGuid,
    string insightGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ScheduledPaymentsResponseBody](../../doc/models/scheduled-payments-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string insightGuid = "BET-1234-abcd";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<ScheduledPaymentsResponseBody> result = await insightsApi.ListScheduledPaymentsInsightAsync(
        acceptVersion,
        userGuid,
        insightGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Transactions Insight

Use this endpoint to list all the transactions associated with the insight.

```csharp
ListTransactionsInsightAsync(
    string acceptVersion,
    string userGuid,
    string insightGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionsResponseBody](../../doc/models/transactions-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string insightGuid = "BET-1234-abcd";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<TransactionsResponseBody> result = await insightsApi.ListTransactionsInsightAsync(
        acceptVersion,
        userGuid,
        insightGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Insight User

Use this endpoint to read the attributes of an insight according to its unique GUID.

```csharp
ReadInsightUserAsync(
    string acceptVersion,
    string userGuid,
    string insightGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InsightResponseBody](../../doc/models/insight-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string insightGuid = "BET-1234-abcd";
try
{
    ApiResponse<InsightResponseBody> result = await insightsApi.ReadInsightUserAsync(
        acceptVersion,
        userGuid,
        insightGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Insight

Use this endpoint to update the attributes of an insight according to its unique GUID.

```csharp
UpdateInsightAsync(
    string acceptVersion,
    string userGuid,
    string insightGuid,
    Models.InsightUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `body` | [`InsightUpdateRequestBody`](../../doc/models/insight-update-request-body.md) | Body, Required | The insight to be updated (None of these parameters are required, but the user object cannot be empty.) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InsightResponse](../../doc/models/insight-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string insightGuid = "BET-1234-abcd";
InsightUpdateRequestBody body = new InsightUpdateRequestBody
{
};

try
{
    ApiResponse<InsightResponse> result = await insightsApi.UpdateInsightAsync(
        acceptVersion,
        userGuid,
        insightGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Insights by Transaction

Use this endpoint to list all insights associated with a transaction GUID.

```csharp
ListInsightsByTransactionAsync(
    string acceptVersion,
    string transactionGuid,
    string userGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InsightsResponseBody](../../doc/models/insights-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<InsightsResponseBody> result = await insightsApi.ListInsightsByTransactionAsync(
        acceptVersion,
        transactionGuid,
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

