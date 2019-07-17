Modfile queued to be uploaded to mod.io.

| Name | Type | Description |
| ---- | ---- | ----------- |
| State           | `int32` | See [[Mod States]] constants. |
| ModId           | `int32` | Unique mod identifier. |
| CurrentProgress | `int32` | Number of bytes downloaded. |
| TotalSize       | `int32` | Total number of bytes. |
| Path            | `FString` | Mod's local path. |

[[https://github.com/modio/UE4Plugin/blob/master/img/docs/Structs/ModioQueuedModfileUpload.png]]

See also: [SDK](https://github.com/modio/SDK/wiki/ModioQueuedModfileUpload)