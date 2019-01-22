# Functions

## ModioGetAllMods

API endpoint used: [Get All Mods](https://docs.mod.io/#get-all-mods)

Browse mods on mod.io.

### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter_type | `TEnumAsByte<ModioFilterEnum::Type>` | Filter type. |
| limit       | `int32` | Number of results limit. |
| offset      | `int32` | Number of results skipped. |

[[https://github.com/Turupawn/modioUE4Plugin/blob/master/docs/img/get_all_mods.png|alt=get_all_mods]]

### OnModioEmailRequest callback

Callback triggered once ModioEmailRequest finishes.

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `int32` | mod.io response status. |
| mods          | `TArray<FModioMod>` | Mod object array containing the returned mods. |

[[https://github.com/Turupawn/modioUE4Plugin/blob/master/docs/img/on_get_all_mods.png|alt=on_get_all_mods]]