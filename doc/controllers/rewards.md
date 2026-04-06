# Rewards

```csharp
RewardsApi rewardsApi = client.RewardsApi;
```

## Class Name

`RewardsApi`

## Methods

* [Fetch Rewards](../../doc/controllers/rewards.md#fetch-rewards)
* [List Rewards](../../doc/controllers/rewards.md#list-rewards)
* [Read Rewards](../../doc/controllers/rewards.md#read-rewards)
* [Credit Card](../../doc/controllers/rewards.md#credit-card)


# Fetch Rewards

Calling this endpoint initiates an aggregation-type event which will gather the member's rewards information, as well as account and transaction information. Rewards data is also gathered with daily background aggregations. Member and Rewards guids are defined by MX.

```csharp
FetchRewardsAsync(
    string acceptVersion,
    string userIdentifier,
    string memberIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MemberResponseBody](../../doc/models/member-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userIdentifier = "user_identifier6";
string memberIdentifier = "member_identifier8";
try
{
    ApiResponse<MemberResponseBody> result = await rewardsApi.FetchRewardsAsync(
        acceptVersion,
        userIdentifier,
        memberIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Rewards

Use this endpoint to list all the `rewards` associated with a specified `member`. Member guids are defined by MX.

```csharp
ListRewardsAsync(
    string acceptVersion,
    string userGuid,
    string memberGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RewardsResponseBody](../../doc/models/rewards-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
try
{
    ApiResponse<RewardsResponseBody> result = await rewardsApi.ListRewardsAsync(
        acceptVersion,
        userGuid,
        memberGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Rewards

Use this endpoint to read a specific `reward` based on its unique GUID. Member and Rewards guids are defined by MX.

```csharp
ReadRewardsAsync(
    string acceptVersion,
    string userGuid,
    string memberGuid,
    string rewardGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `rewardGuid` | `string` | Template, Required | The unique identifier for the rewards. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RewardResponseBody](../../doc/models/reward-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string rewardGuid = "RWD-fa7537f3-48aa-a683-a02a-b324322f54";
try
{
    ApiResponse<RewardResponseBody> result = await rewardsApi.ReadRewardsAsync(
        acceptVersion,
        userGuid,
        memberGuid,
        rewardGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Credit Card

This endpoint returns the specified `credit_card_product` according to the unique GUID.

```csharp
CreditCardAsync(
    string acceptVersion,
    string creditCardProductGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `creditCardProductGuid` | `string` | Template, Required | The required `credit_card_product_guid` can be found on the `account` object. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreditCardProductResponse](../../doc/models/credit-card-product-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string creditCardProductGuid = "credit_card_product_guid";
try
{
    ApiResponse<CreditCardProductResponse> result = await rewardsApi.CreditCardAsync(
        acceptVersion,
        creditCardProductGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

