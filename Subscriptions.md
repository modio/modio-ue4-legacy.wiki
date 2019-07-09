## SubscribeToMod

Subscribe the authenticated user to a corresponding mod. This will automatically download the mod locally.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/subscribe_to_mod.png]]

### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ModId    | `int32` | Mod's unique identifier. |
| Delegate | `FModioModDelegate` | [[ModioModDelegate]] containing the [[ModioMod]] the user just subscribed. This is called when the process finished. |

### C++ example

```c++
Modio->SubscribeToMod(mod_id, FModioModDelegate::CreateUObject(ModioManager, &UModioManager::OnSubscribeToMod));

// ...

void UMyModioManager::OnSubscribeToMod(FModioResponse Response, FModioMod Mod)
{
  // Response.code should be 200 if you subscribed to the mod successfully
}
```

See also: [API endpoint](https://docs.mod.io/#subscribe-to-mod), [SDK function](https://github.com/modio/SDK/wiki/Subscriptions#subscribetomod)

## UnsubscribeFromMod

Unsubscribe the authenticated user from the corresponding mod. This will automatically uninstall the mod locally.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/unsubscribe_from_mod.png]]

### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ModId    | `int32` | Mod's unique identifier. |
| Delegate | `FModioGenericDelegate` | [[ModioGenericDelegate]] called when the process finished. |

### C++ example

```c++
Modio->UnsubscribeFromMod(mod_id, FModioGenericDelegate::CreateUObject(ModioManager, &UModioManager::OnUnsubscribeFromMod));

// ...

void UMyModioManager::OnUnsubscribeFromMod(FModioResponse Response)
{
  // Response.code should be 200 if you unsubscribed from the mod successfully
}
```

See also: [API endpoint](https://docs.mod.io/#unsubscribe-from-mod), [SDK function](https://github.com/modio/SDK/wiki/Subscriptions#unsubscribefrommod)