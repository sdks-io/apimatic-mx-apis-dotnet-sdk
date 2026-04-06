# Transactionrules

```csharp
TransactionrulesApi transactionrulesApi = client.TransactionrulesApi;
```

## Class Name

`TransactionrulesApi`

## Methods

* [List Transaction Rules](../../doc/controllers/transactionrules.md#list-transaction-rules)
* [Create Transaction Rule](../../doc/controllers/transactionrules.md#create-transaction-rule)
* [Read Transaction Rule](../../doc/controllers/transactionrules.md#read-transaction-rule)
* [Update Transaction Rule](../../doc/controllers/transactionrules.md#update-transaction-rule)


# List Transaction Rules

Use this endpoint to read the attributes of all existing transaction rules belonging to the user.

```csharp
ListTransactionRulesAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionRulesResponseBody](../../doc/models/transaction-rules-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<TransactionRulesResponseBody> result = await transactionRulesApi.ListTransactionRulesAsync(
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


# Create Transaction Rule

Use this endpoint to create a new transaction rule. The newly-created `transaction_rule` object will be returned if successful.

For more information about transaction rules, see the [Transaction Rules Guide](/products/experience/pfm/integration-guides/personalization/transaction-rules).

```csharp
CreateTransactionRuleAsync(
    string acceptVersion,
    string userGuid,
    Models.TransactionRuleCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TransactionRuleCreateRequestBody`](../../doc/models/transaction-rule-create-request-body.md) | Body, Required | TransactionRule object to be created with optional parameters (description) and required parameters (category_guid and match_description) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionRuleResponseBody](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TransactionRuleCreateRequestBody body = new TransactionRuleCreateRequestBody
{
};

try
{
    ApiResponse<TransactionRuleResponseBody> result = await transactionRulesApi.CreateTransactionRuleAsync(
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


# Read Transaction Rule

Use this endpoint to read the attributes of an existing transaction rule based on the rule’s unique GUID.

```csharp
ReadTransactionRuleAsync(
    string acceptVersion,
    string transactionRuleGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `transactionRuleGuid` | `string` | Template, Required | The unique id for a `transaction_rule`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionRuleResponseBody](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string transactionRuleGuid = "TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<TransactionRuleResponseBody> result = await transactionRulesApi.ReadTransactionRuleAsync(
        acceptVersion,
        transactionRuleGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Transaction Rule

Use this endpoint to update the attributes of a specific transaction rule based on its unique GUID. The API will respond with the updated transaction_rule object. Any attributes not provided will be left unchanged.

For more information about transaction rules, see the [Transaction Rules Guide](/products/experience/pfm/integration-guides/personalization/transaction-rules).

```csharp
UpdateTransactionRuleAsync(
    string acceptVersion,
    string transactionRuleGuid,
    string userGuid,
    Models.TransactionRuleUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `transactionRuleGuid` | `string` | Template, Required | The unique id for a `transaction_rule`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TransactionRuleUpdateRequestBody`](../../doc/models/transaction-rule-update-request-body.md) | Body, Required | TransactionRule object to be updated |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionRuleResponseBody](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string transactionRuleGuid = "TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TransactionRuleUpdateRequestBody body = new TransactionRuleUpdateRequestBody
{
};

try
{
    ApiResponse<TransactionRuleResponseBody> result = await transactionRulesApi.UpdateTransactionRuleAsync(
        acceptVersion,
        transactionRuleGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

