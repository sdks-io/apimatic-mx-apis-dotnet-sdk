# Microdeposits

Microdeposits is an additional verification method that allows you to verify account details and navigate the process of using microdeposits and the automated clearing house (ACH) system.

Make two, small ACH deposits into a consumer's account using the provided account and routing number. You can then require that the end user confirm the exact amount of each deposit to verify that they own the account and meet NACHA’s account verification.

For more info, including process flows, setting block lists, and more, see [Microdeposits](docs.mx.com/products/connectivity/microdeposits).

```csharp
MicrodepositsApi microdepositsApi = client.MicrodepositsApi;
```

## Class Name

`MicrodepositsApi`

## Methods

* [List User Microdeposits](../../doc/controllers/microdeposits.md#list-user-microdeposits)
* [Create Microdeposit](../../doc/controllers/microdeposits.md#create-microdeposit)
* [Delete Microdeposit](../../doc/controllers/microdeposits.md#delete-microdeposit)
* [Read User Microdeposit](../../doc/controllers/microdeposits.md#read-user-microdeposit)
* [Verify Microdeposit](../../doc/controllers/microdeposits.md#verify-microdeposit)
* [List User Verifications](../../doc/controllers/microdeposits.md#list-user-verifications)


# List User Microdeposits

Use this endpoint to read the attributes of a specific microdeposit according to its unique GUID.

```csharp
ListUserMicrodepositsAsync(
    string acceptVersion,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MicrodepositsResponseBody](../../doc/models/microdeposits-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<MicrodepositsResponseBody> result = await microdepositsApi.ListUserMicrodepositsAsync(
        acceptVersion,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Create Microdeposit

Use this endpoint to create or pre-initiate a microdeposit. The response will include the new microdeposit record with a status of `INITIATED` or `PREINITIATED` respectively.

To pre-initiate a microdeposit, you only need to set `email` (string), `first_name` (string), and `last_name` (string) in the request body.

Pre-initiating a microdeposit allows you to pass the end user's first name, last name, and email if this data has already been collected. If the end user selects an institution which requires the microdeposit flow, the pre-initiated `micro_deposit` will be used and the Connect Widget step that normally requests this info from the end user will be skipped. However, if the end user selects an institution which supports IAV, the pre-initiated `micro_deposit` will be deleted and IAV will be used instead. When requesting a Connect Widget URL after pre-initiating, make sure to set the `current_microdeposit_guid` to the resulting microdeposit's `guid` and set `data_request.products` to include `account_verification`. If you use this enhanced flow, a `micro_deposit` should be pre-initiated for all connect sessions in verification mode. After pre-initiating a microdeposit, pass the GUID to the config as `current_microdeposit_guid` and set `data_request.products` to include `account_verification` when requesting a Connect URL.  Pre-initiating a microdeposit is optional. If you choose to implement this flow, it should be used for all Connect Widget sessions in verification mode.

```csharp
CreateMicrodepositAsync(
    string acceptVersion,
    string userGuid,
    Models.MicrodepositRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`MicrodepositRequestBody`](../../doc/models/microdeposit-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MicrodepositResponseBody](../../doc/models/microdeposit-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
MicrodepositRequestBody body = new MicrodepositRequestBody
{
};

try
{
    ApiResponse<MicrodepositResponseBody> result = await microdepositsApi.CreateMicrodepositAsync(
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


# Delete Microdeposit

Use this endpoint to delete the specified microdeposit.

```csharp
DeleteMicrodepositAsync(
    string acceptVersion,
    string microDepositGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `microDepositGuid` | `string` | Template, Required | The unique identifier for the microdeposit. Defined by MX. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string microDepositGuid = "MIC-09ba578e-8448-4f7f-89e1-b62ff2517edb";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    await microdepositsApi.DeleteMicrodepositAsync(
        acceptVersion,
        microDepositGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read User Microdeposit

Use this endpoint to read the attributes of a specific microdeposit according to its  unique GUID. <br></br> Webhooks for microdeposit status changes are triggered when a  status changes. The actual status of the microdeposit guid updates every minute. You may  force a status update by calling the read microdeposit endpoint.

```csharp
ReadUserMicrodepositAsync(
    string acceptVersion,
    string microDepositGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `microDepositGuid` | `string` | Template, Required | The unique identifier for the microdeposit. Defined by MX. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MicrodepositResponseBody](../../doc/models/microdeposit-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string microDepositGuid = "MIC-09ba578e-8448-4f7f-89e1-b62ff2517edb";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<MicrodepositResponseBody> result = await microdepositsApi.ReadUserMicrodepositAsync(
        acceptVersion,
        microDepositGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Verify Microdeposit

Use this endpoint to verify the amounts deposited into the account during a microdeposit verification. The verification has not successfully completed until the `status` is `VERIFIED`. Poll the `/users/{user_guid}/micro_deposits/{micro_deposit_guid}` (read microdeposit) endpoint until you see this status or an error state.

```csharp
VerifyMicrodepositAsync(
    string acceptVersion,
    string microDepositGuid,
    Models.MicrodepositVerifyRequestBody body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `microDepositGuid` | `string` | Template, Required | The unique identifier for the microdeposit. Defined by MX. |
| `body` | [`MicrodepositVerifyRequestBody`](../../doc/models/microdeposit-verify-request-body.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MicrodepositResponseBody](../../doc/models/microdeposit-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string microDepositGuid = "MIC-09ba578e-8448-4f7f-89e1-b62ff2517edb";
try
{
    ApiResponse<MicrodepositResponseBody> result = await microdepositsApi.VerifyMicrodepositAsync(
        acceptVersion,
        microDepositGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List User Verifications

This endpoint returns a list of the account verifications associated with the user, as well as the status of those verifications.

```csharp
ListUserVerificationsAsync(
    string acceptVersion,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MicrodepositResponseBody](../../doc/models/microdeposit-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<MicrodepositResponseBody> result = await microdepositsApi.ListUserVerificationsAsync(
        acceptVersion,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

