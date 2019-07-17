The FModioResponse class contains the response code, errors and cursor data form mod.io. This object is returned on every callback that interacts with mod.io and you can use it to check if your request was successful and to browse objects properly using the cursor filters.

[[https://github.com/modio/UE4Plugin/blob/master/img/docs/Structs/ModioResponse.png|alt=ModioResponse]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| Code         | `int32` | Http code returned by mod.io. |
| ResultCount  | `int32` | Number of results returned in the current request. |
| ResultLimit  | `int32` | Maximum number of results returned. Defaults to 100 unless overridden by _limit. |
| ResultOffset | `int32` | Number of results skipped over. Defaults to 1 unless overridden by _offset. |
| ResultTotal  | `int32` | Total number of results found. |
| ResultCached | `bool` | Returns whether the result was retrieved from local cache or directly from the mod.io API. |
| Error        | `FModioError` | [[ModioError]] object containing the errors description in case  |

See also: [API Errors](https://docs.mod.io/#errors), [API Response Codes](https://docs.mod.io/#response-codes), [Response formats](https://docs.mod.io/#response-formats), [API cursors and objects](https://docs.mod.io/#pagination), [SDK](https://github.com/modio/SDK/wiki/ModioResponse)