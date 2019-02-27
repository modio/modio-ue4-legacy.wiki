# Listener implementation and setup

## Blueprint setup

Follow this steps to implement the callback listeners on your blueprint interface.

1. Add the mod.io component to an actor by selecting under the `+ Add Component` button.
2. Click the respective `+` button under the `Events` section.
3. The `OnModDownload` or `OnModfileUpload` should now appear on your actor's blueprint.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/component_callbacks.png|alt=component_callbacks]]

## C++ implementation

In order to implement your custom callback listeners, first Inherit from `UActorComponent`, then create your custom callback functions and bind and instance to the respective broadcast listeners. Please refer to the following example:

### Example

```c++
UCLASS()
class UMyModioListenerManager : public UActorComponent
{
  GENERATED_BODY()

public:
  void OnModDownload_Handler(int32 ResponseCode, int32 ModId)
  {
    // Your mod download callback code goes here
  }

  void OnModfileUpload_Handler(int32 ResponseCode, int32 ModId)
  {
    // Your modfile upload callback code goes here
  }
};

[...]

UMyModioListenerManager*  MyModioListenerManager;
MyModioListenerManager= NewObject<UMyModioListenerManager>();
UModioComponent::OnModDownloadDelegate.AddUObject(MyModioListenerManager, &UMyModioListenerManager::OnModDownload_Handler);
UModioComponent::OnModfileUploadDelegate.AddUObject(MyModioListenerManager, &UMyModioListenerManager::OnModfileUpload_Handler);
```

# Callback Functions

## OnModDownload

This function is called every time a mod finished downloading.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/on_mod_download.png|alt=on_mod_download]]

### Output

| Name | Type | Description |
| ---- | ---- | ----------- |
| Response Code | `int32` | Response code from mod.io backend. |
| Mod Id        | `int32` | Id of the mod that was just downloaded. |

## OnModfileUpload

This function is called every time a mod finished uploading.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/on_modfile_upload.png|alt=on_mod_upload]]

### Output

| Name | Type | Description |
| ---- | ---- | ----------- |
| Response Code | `int32` | Response code from mod.io backend. |
| Mod Id        | `int32` | Id of the mod that was just downloaded. |