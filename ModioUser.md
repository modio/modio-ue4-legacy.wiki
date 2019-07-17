mod.io user.

| Name | Type | Description |
| ---- | ---- | ----------- |
| Id         | `int32` | Unique user identifier |
| DateOnline | `int32` | Last online date time |
| Username   | `FString` | Non-unique username of the user |
| NameId     | `FString` | Unique nameid of user which forms end of their profile URL |
| Timezone   | `FString` | The Timezone of the user, shown in {Country}/{City} format |
| Language   | `FString` | The users language preference, limited to two characters |
| ProfileUrl | `FString` | URL to the user's mod.io profile page |
| Avatar     | `FModioAvatar` | [[ModioAvatar]] object |

[[https://github.com/modio/UE4Plugin/blob/master/img/docs/Structs/ModioModTag.png]]

See also: [API](https://docs.mod.io/#user-object), [SDK](https://github.com/modio/SDK/wiki/ModioUser)