FModioError is part of the [[ModioResponse]] UStruct returned on every callback that interacts with mod.io. It contains all the information provided by mod.io in case your requests wasn't successful.

[[https://github.com/modio/UE4Plugin/blob/master/img/docs/Structs/ModioError.png|alt=ModioError]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| Code    | `int32` | Http response code returned by mod.io. |
| Message | `FString` | General error message |
| Error   | `TArray<FString>` | Error details |

See also: [API](https://docs.mod.io/#errors), [SDK](https://github.com/modio/SDK/wiki/ModioError)