# Jobs

```csharp
JobsApi jobsApi = client.JobsApi;
```

## Class Name

`JobsApi`


# Read Job

Use this endpoint to read the attributes of a specific job.
:::warning
New implementations shouldn't use this endpoint. It is maintained for compatibility with our Nexus API only.
:::

```csharp
ReadJobAsync(
    string acceptVersion,
    string userIdentifier,
    string jobGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `jobGuid` | `string` | Template, Required | The unique identifier for the job. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.JobResponseBody](../../doc/models/job-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userIdentifier = "user_identifier6";
string jobGuid = "job_guid6";
try
{
    ApiResponse<JobResponseBody> result = await jobsApi.ReadJobAsync(
        acceptVersion,
        userIdentifier,
        jobGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

