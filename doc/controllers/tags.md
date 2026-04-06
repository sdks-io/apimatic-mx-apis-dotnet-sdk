# Tags

Tags and taggings are two resources in the MX Platform API that, when used together, give end users more control over organizing their transactions.

A tag is a custom label that can be applied to a transaction.

After you create a tag, use it for tagging. This means you should actually apply the tag to a particular transaction.

Together, they're a powerful tool for personalization, customization, and money management.

For a guide on creating a tag and then applying it to a specific transaction with a tagging, see [Custom Tags and Taggings](docs.mx.com/products/experience/pfm/integration-guides/personalization/).

```csharp
TagsApi tagsApi = client.TagsApi;
```

## Class Name

`TagsApi`

## Methods

* [List Tags](../../doc/controllers/tags.md#list-tags)
* [Create Tag](../../doc/controllers/tags.md#create-tag)
* [Delete Tag](../../doc/controllers/tags.md#delete-tag)
* [Read Tag](../../doc/controllers/tags.md#read-tag)
* [Update Tag](../../doc/controllers/tags.md#update-tag)


# List Tags

Use this endpoint to list all tags associated with the specified `user`. Each user includes the `Business` tag by default.

```csharp
ListTagsAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TagsResponseBody](../../doc/models/tags-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<TagsResponseBody> result = await tagsApi.ListTagsAsync(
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


# Create Tag

Use this endpoint to create a new custom tag.

```csharp
CreateTagAsync(
    string acceptVersion,
    string userGuid,
    Models.TagCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TagCreateRequestBody`](../../doc/models/tag-create-request-body.md) | Body, Required | Tag object to be created with required parameters (tag_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TagResponseBody](../../doc/models/tag-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TagCreateRequestBody body = new TagCreateRequestBody
{
};

try
{
    ApiResponse<TagResponseBody> result = await tagsApi.CreateTagAsync(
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


# Delete Tag

Use this endpoint to permanently delete a specific tag based on its unique GUID. If successful, the API will respond with status of `204 No Content`.

```csharp
DeleteTagAsync(
    string acceptVersion,
    string tagGuid,
    string accept,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `tagGuid` | `string` | Template, Required | The unique id for a `tag`. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string tagGuid = "TAG-aef36e72-6294-4c38-844d-e573e80aed52";
string accept = "application/json";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    await tagsApi.DeleteTagAsync(
        acceptVersion,
        tagGuid,
        accept,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Tag

Use this endpoint to read the attributes of a particular tag according to its unique GUID.

```csharp
ReadTagAsync(
    string acceptVersion,
    string tagGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `tagGuid` | `string` | Template, Required | The unique id for a `tag`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TagResponseBody](../../doc/models/tag-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string tagGuid = "TAG-aef36e72-6294-4c38-844d-e573e80aed52";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<TagResponseBody> result = await tagsApi.ReadTagAsync(
        acceptVersion,
        tagGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Tag

Use this endpoint to update the name of a specific tag according to its unique GUID.

```csharp
UpdateTagAsync(
    string acceptVersion,
    string tagGuid,
    string userGuid,
    Models.TagUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `tagGuid` | `string` | Template, Required | The unique id for a `tag`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TagUpdateRequestBody`](../../doc/models/tag-update-request-body.md) | Body, Required | Tag object to be updated with required parameter (tag_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TagResponseBody](../../doc/models/tag-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string tagGuid = "TAG-aef36e72-6294-4c38-844d-e573e80aed52";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TagUpdateRequestBody body = new TagUpdateRequestBody
{
};

try
{
    ApiResponse<TagResponseBody> result = await tagsApi.UpdateTagAsync(
        acceptVersion,
        tagGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

