# Monthlycashflowprofile

```csharp
MonthlycashflowprofileApi monthlycashflowprofileApi = client.MonthlycashflowprofileApi;
```

## Class Name

`MonthlycashflowprofileApi`

## Methods

* [Read Monthly Cash Flow Profile](../../doc/controllers/monthlycashflowprofile.md#read-monthly-cash-flow-profile)
* [Update Monthly Cash Flow Profile](../../doc/controllers/monthlycashflowprofile.md#update-monthly-cash-flow-profile)


# Read Monthly Cash Flow Profile

Read monthly cash flow profile.

```csharp
ReadMonthlyCashFlowProfileAsync(
    string userIdentifier,
    string acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MonthlyCashFlowResponseBody](../../doc/models/monthly-cash-flow-response-body.md).

## Example Usage

```csharp
string userIdentifier = "user_identifier6";
string acceptVersion = "v20250224";
try
{
    ApiResponse<MonthlyCashFlowResponseBody> result = await monthlyCashFlowProfileApi.ReadMonthlyCashFlowProfileAsync(
        userIdentifier,
        acceptVersion
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Monthly Cash Flow Profile

Use this endpoint to update the attributes of a `monthly_cash_flow_profile`.

```csharp
UpdateMonthlyCashFlowProfileAsync(
    string userIdentifier,
    string acceptVersion,
    Models.MonthlyCashFlowProfileRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`MonthlyCashFlowProfileRequestBody`](../../doc/models/monthly-cash-flow-profile-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MonthlyCashFlowResponseBody](../../doc/models/monthly-cash-flow-response-body.md).

## Example Usage

```csharp
string userIdentifier = "user_identifier6";
string acceptVersion = "v20250224";
MonthlyCashFlowProfileRequestBody body = new MonthlyCashFlowProfileRequestBody
{
};

try
{
    ApiResponse<MonthlyCashFlowResponseBody> result = await monthlyCashFlowProfileApi.UpdateMonthlyCashFlowProfileAsync(
        userIdentifier,
        acceptVersion,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

