Event triggered when a mod changes.

| Name | Type | Description |
| ---- | ---- | ----------- |
| Id        | `int32` | Event's unique identifier |
| ModId     | `int32` | Parrent Mod's unique identifier |
| UserId    | `int32` | Unique id of the user who performed the action. |
| UserId    | `int32` | User's unique identifier |
| EventType | `int32` | [[Event type]] value |
| DateAdded | `int32` | Unix timestamp of when the event occurred |

[[https://github.com/modio/UE4Plugin/blob/master/img/docs/Structs/ModioModEvent.png]]

See also: [API](https://docs.mod.io/#event-object), [SDK](https://github.com/modio/SDK/wiki/ModioModEvent)