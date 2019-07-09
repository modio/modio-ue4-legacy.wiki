## SetModDownloadListener

Registers a function to be called every time a mod finished downloading.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/set_mod_download_listener.png]]

### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ModId    | `int32` | Mod's unique identifier. |
| Delegate | `FModioListenerDelegate` | [[FModioListenerDelegate]] containing the Id of the Mod that was just downloaded. This is called when the process finished. |

### C++ example

```c++
Modio->SetModDownloadListener(FModioListenerDelegate::CreateUObject(ModioManager, &UMyModioManager::OnModDownload));

// ...

void UMyModioManager::OnModDownload(int32 ResponseCode, int32 ModId)
{
  // ResponseCode should be 200 when a mod was just downloaded
  Modio->InstallDownloadedMods();
}
```

See also: [SDK function](https://github.com/modio/SDK/wiki/Downloads#setdownloadlistener)

## SetModUploadListener

Registers a function to be called every time a modfile upload finishes.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/set_mod_upload_listener.png]]

### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ModId    | `int32` | Mod's unique identifier. |
| Delegate | `FModioListenerDelegate` | [[FModioListenerDelegate]] containing the Id of the Mod that was just uploaded. This is called when the process finished. |

### C++ example

```c++
Modio->SetModUploadListener(FModioOnModDownloadDelegate::CreateUObject(ModioManager, &UMyModioManager::OnModUpload));

// ...

void UMyModioManager::OnModUpload(int32 ResponseCode, int32 ModId)
{
  // ResponseCode should be 200 when a mod was just uploaded
}
```

See also: [SDK function](https://github.com/modio/SDK/wiki/Uploads#setuploadlistener)