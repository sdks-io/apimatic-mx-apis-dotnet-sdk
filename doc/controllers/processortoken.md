# Processortoken

```csharp
ProcessortokenApi processortokenApi = client.ProcessortokenApi;
```

## Class Name

`ProcessortokenApi`

## Methods

* [Request Authorization Code](../../doc/controllers/processortoken.md#request-authorization-code)
* [List Tokens](../../doc/controllers/processortoken.md#list-tokens)
* [Request Account Number](../../doc/controllers/processortoken.md#request-account-number)
* [Check Real Time Account Balance](../../doc/controllers/processortoken.md#check-real-time-account-balance)
* [Read Account Balance](../../doc/controllers/processortoken.md#read-account-balance)
* [Get Account Owner Info](../../doc/controllers/processortoken.md#get-account-owner-info)


# Request Authorization Code

Clients use this endpoint to request an authorization code according to the parameters specified in the scope. Clients then pass this code to processors. Processor access is scoped only to the GUIDs and features specified in this request. Before requesting an authorization code which includes a member in the scope, clients must have verified that member.

```csharp
RequestAuthorizationCodeAsync(
    string acceptVersion,
    Models.AuthorizationCodeRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`AuthorizationCodeRequestBody`](../../doc/models/authorization-code-request-body.md) | Body, Required | The scope for the authorization code. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AuthorizationCodeResponseBody](../../doc/models/authorization-code-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
AuthorizationCodeRequestBody body = new AuthorizationCodeRequestBody
{
};

try
{
    ApiResponse<AuthorizationCodeResponseBody> result = await processorTokenApi.RequestAuthorizationCodeAsync(
        acceptVersion,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Tokens

View a list of tokens that exist for a user, member, or account.

```csharp
ListTokensAsync(
    string acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TokenResponseBody](../../doc/models/token-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
try
{
    ApiResponse<TokenResponseBody> result = await processorTokenApi.ListTokensAsync(acceptVersion);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Request Account Number

Get account information such as routing number and account number, scoped to your access token.

```csharp
RequestAccountNumberAsync(
    string acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ProcessorAccountNumberBody](../../doc/models/processor-account-number-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
try
{
    ApiResponse<ProcessorAccountNumberBody> result = await processorTokenApi.RequestAccountNumberAsync(acceptVersion);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Check Real Time Account Balance

Check the real-time account balance using your access token.

```csharp
CheckRealTimeAccountBalanceAsync(
    string acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MemberResponseBody](../../doc/models/member-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
try
{
    ApiResponse<MemberResponseBody> result = await processorTokenApi.CheckRealTimeAccountBalanceAsync(acceptVersion);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Account Balance

Read the account balance (Processors Only)

```csharp
ReadAccountBalanceAsync(
    string acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentAccountBody](../../doc/models/payment-account-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
try
{
    ApiResponse<PaymentAccountBody> result = await processorTokenApi.ReadAccountBalanceAsync(acceptVersion);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Account Owner Info

Get account owner information (Processors Only)

```csharp
GetAccountOwnerInfoAsync(
    string acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ProcessorOwnerBody](../../doc/models/processor-owner-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
try
{
    ApiResponse<ProcessorOwnerBody> result = await processorTokenApi.GetAccountOwnerInfoAsync(acceptVersion);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

