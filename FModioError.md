FModioError is part of the [[FModioResponse]] class returned on every callback that interacts with mod.io. It contains all the information provided by mod.io in case your requests wasn't successful.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/Schemas/ModioError.png|alt=ModioError]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| Code    | `int32` | Http response code returned by mod.io. See [[Response Codes]] |
| Message | `FString` | General error message |
| Error   | `TArray<FString>` | Error details |

See also: [API Errors](https://docs.mod.io/#errors)