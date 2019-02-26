# Functions

## OnModDownload

This function is called every time a mod finished downloading.

### Output

| Name | Type | Description |
| ---- | ---- | ----------- |
| Response Code | `int32` | Response code from mod.io backend. |
| Mod Id        | `int32` | Id of the mod that was just downloaded. |

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/on_mod_download.png|alt=on_mod_download]]

## OnModUpload

This function is called every time a mod finished uploading.

### Output

| Name | Type | Description |
| ---- | ---- | ----------- |
| Response Code | `int32` | Response code from mod.io backend. |
| Mod Id        | `int32` | Id of the mod that was just downloaded. |

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/on_mod_upload.png|alt=on_mod_upload]]