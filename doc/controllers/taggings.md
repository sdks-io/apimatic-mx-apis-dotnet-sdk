# Taggings

Tags and taggings are two resources in the MX Platform API that, when used together, give end users more control over organizing their transactions.

A tag is a custom label that can be applied to a transaction.

After you create a tag, use it for tagging. This means you should actually apply the tag to a particular transaction.

Together, they're a powerful tool for personalization, customization, and money management.

For a guide on creating a tag and then applying it to a specific transaction with a tagging, see [Custom Tags and Taggings](docs.mx.com/products/experience/pfm/integration-guides/personalization/).

```csharp
TaggingsApi taggingsApi = client.TaggingsApi;
```

## Class Name

`TaggingsApi`

## Methods

* [List Taggings](../../doc/controllers/taggings.md#list-taggings)
* [Create Tagging](../../doc/controllers/taggings.md#create-tagging)
* [Delete Tagging](../../doc/controllers/taggings.md#delete-tagging)
* [Read Tagging](../../doc/controllers/taggings.md#read-tagging)
* [Update Tagging](../../doc/controllers/taggings.md#update-tagging)


# List Taggings

Use this endpoint to retrieve a list of all the taggings associated with a specific user.

```csharp
ListTaggingsAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TaggingsResponseBody](../../doc/models/taggings-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<TaggingsResponseBody> result = await taggingsApi.ListTaggingsAsync(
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


# Create Tagging

Use this endpoint to create a new association between a tag and a particular transaction, according to their unique GUIDs.

```csharp
CreateTaggingAsync(
    string acceptVersion,
    string userGuid,
    Models.TaggingCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TaggingCreateRequestBody`](../../doc/models/tagging-create-request-body.md) | Body, Required | Tagging object to be created with required parameters (tag_guid and transaction_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TaggingResponseBody](../../doc/models/tagging-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TaggingCreateRequestBody body = new TaggingCreateRequestBody
{
};

try
{
    ApiResponse<TaggingResponseBody> result = await taggingsApi.CreateTaggingAsync(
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


# Delete Tagging

Use this endpoint to delete a tagging according to its unique GUID. If successful, the API will respond with an empty body and a status of 204 NO Content.

```csharp
DeleteTaggingAsync(
    string acceptVersion,
    string taggingGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `taggingGuid` | `string` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string taggingGuid = "TGN-007f5486-17e1-45fc-8b87-8f03984430fe";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    await taggingsApi.DeleteTaggingAsync(
        acceptVersion,
        taggingGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Tagging

Use this endpoint to read the attributes of a `tagging` according to its unique GUID.

```csharp
ReadTaggingAsync(
    string acceptVersion,
    string taggingGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `taggingGuid` | `string` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TaggingResponseBody](../../doc/models/tagging-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string taggingGuid = "TGN-007f5486-17e1-45fc-8b87-8f03984430fe";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<TaggingResponseBody> result = await taggingsApi.ReadTaggingAsync(
        acceptVersion,
        taggingGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Tagging

Use this endpoint to update a tagging.

```csharp
UpdateTaggingAsync(
    string acceptVersion,
    string taggingGuid,
    string userGuid,
    Models.TaggingUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `taggingGuid` | `string` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TaggingUpdateRequestBody`](../../doc/models/tagging-update-request-body.md) | Body, Required | Tagging object to be updated with required parameter (tag_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TaggingResponseBody](../../doc/models/tagging-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string taggingGuid = "TGN-007f5486-17e1-45fc-8b87-8f03984430fe";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TaggingUpdateRequestBody body = new TaggingUpdateRequestBody
{
};

try
{
    ApiResponse<TaggingResponseBody> result = await taggingsApi.UpdateTaggingAsync(
        acceptVersion,
        taggingGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

