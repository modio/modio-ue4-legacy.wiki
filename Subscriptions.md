## SubscribeToMod

Subscribe the authenticated user to a corresponding mod. This will automatically download the mod locally.

### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ModId    | `int32` | Mod's unique identifier. |
| Delegate | `FModioModDelegate` | [[ModioModDelegate]] containing the [[ModioMod]] the user just subscribed. This is called when the process finished |

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/subscribe_to_mod.png|alt=get_all_mods]]

See also: [API endpoint](https://docs.mod.io/#subscribe-to-mod), [SDK function](https://github.com/modio/SDK/wiki/Subscriptions#subscribetomod)

## SubscribeToMod

Unsubscribe the authenticated user from the corresponding mod. This will automatically uninstall the mod locally.

### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ModId    | `int32` | Mod's unique identifier. |
| Delegate | `FModioGenericDelegate` | [[ModioGenericDelegate]] called when the process finished. |

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/unsubscribe_from_mod.png|alt=get_all_mods]]

See also: [API endpoint](https://docs.mod.io/#unsubscribe-from-mod), [SDK function](https://github.com/modio/SDK/wiki/Subscriptions#unsubscribefrommod)