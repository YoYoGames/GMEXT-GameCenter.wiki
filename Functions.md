<a id="top"></a>

# Functions

This page lists all the functions in the GameCenter extension.

The functions are grouped under the following *modules*: 

* [PresentView](#presentview-functions)
  * [`GameCenter_PresentView_Default`](#gamecenter_presentview_default)
  * [`GameCenter_PresentView_Achievements`](#gamecenter_presentview_achievements)
  * [`GameCenter_PresentView_Achievement`](#gamecenter_presentview_achievement)
  * [`GameCenter_PresentView_Leaderboards`](#gamecenter_presentview_leaderboards)
  * [`GameCenter_PresentView_Leaderboard`](#gamecenter_presentview_leaderboard)
* [LocalPlayer](#localplayer-functions)
  * [`GameCenter_LocalPlayer_Authenticate`](#gamecenter_localplayer_authenticate)
  * [`GameCenter_LocalPlayer_IsAuthenticated`](#gamecenter_localplayer_isauthenticated)
  * [`GameCenter_LocalPlayer_IsUnderage`](#gamecenter_localplayer_isunderage)
  * [`GameCenter_LocalPlayer_GetInfo`](#gamecenter_localplayer_getinfo)
  * [`GameCenter_LocalPlayer_IsMultiplayerGamingRestricted`](#gamecenter_localplayer_ismultiplayergamingrestricted)
  * [`GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted`](#gamecenter_localplayer_ispersonalizedcommunicationrestricted)
* [SavedGames](#savedgames-functions)
  * [`GameCenter_SavedGames_Fetch`](#gamecenter_savedgames_fetch)
  * [`GameCenter_SavedGames_Save`](#gamecenter_savedgames_save)
  * [`GameCenter_SavedGames_Delete`](#gamecenter_savedgames_delete)
  * [`GameCenter_SavedGames_GetData`](#gamecenter_savedgames_getdata)
  * [`GameCenter_SavedGames_ResolveConflict`](#gamecenter_savedgames_resolveconflict)
* [Leaderboard](#leaderboard-functions)
  * [`GameCenter_Leaderboard_Submit`](#gamecenter_leaderboard_submit)
  * [`GameCenter_Leaderboard_LoadGlobal`](#gamecenter_leaderboard_loadglobal)
  * [`GameCenter_Leaderboard_LoadFriendsOnly`](#gamecenter_leaderboard_loadfriendsonly)
* [Achievement](#achievement-functions)
  * [`GameCenter_Achievement_Report`](#gamecenter_achievement_report)
  * [`GameCenter_Achievement_ResetAll`](#gamecenter_achievement_resetall)
  * [`GameCenter_Achievement_Load`](#gamecenter_achievement_load)
* [MacOS](#macos-functions)
  * [`GameCenter_MacOS_SetWindowHandle`](#gamecenter_macos_setwindowhandle)
* [AccessPoint](#accesspoint-functions)
  * [GameCenter_AccessPoint_GetActive](#gamecenter_accesspoint_getactive)
  * [GameCenter_AccessPoint_SetLocation](#gamecenter_accesspoint_setlocation)
  * [GameCenter_AccessPoint_GetLocation](#gamecenter_accesspoint_getlocation)
  * [GameCenter_AccessPoint_IsPresentingGameCenter](#gamecenter_accesspoint_ispresentinggamecenter)
  * [GameCenter_AccessPoint_IsVisible](#gamecenter_accesspoint_isvisible)
  * [GameCenter_AccessPoint_SetShowHighlights](#gamecenter_accesspoint_setshowhighlights)
  * [GameCenter_AccessPoint_GetShowHighlights](#gamecenter_accesspoint_getshowhighlights)
  * [GameCenter_AccessPoint_GetCoordinate](#gamecenter_accesspoint_getcoordinate)
  * [GameCenter_AccessPoint_PresentWithState](#gamecenter_accesspoint_presentwithstate)
  * [GameCenter_AccessPoint_Present](#gamecenter_accesspoint_present)

<br />
<br />

---

# PresentView

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Default

This function displays the general Apple GameCenter overlay screen with information on achievements and leaderboards. This overlay will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

### Syntax

```gml
GameCenter_PresentView_Default()
```

### Returns

> N/A

### Triggers:

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_PresentView_DidFinish`](Async_Event_Types#gamecenter_presentview_didfinish)

### Example

```gml
GameCenter_PresentView_Default();
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Achievements

This function displays the Apple GameCenter achievement overlay screen with all your achievement information. This overlay will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

### Syntax

```gml
GameCenter_PresentView_Achievements();
```

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_PresentView_DidFinish`](Async_Event_Types#gamecenter_presentview_didfinish)

### Example

```gml
GameCenter_PresentView_Achievements();
```

### Replaces

```gml
achievement_show_achievements()
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Achievement

This function displays the Apple GameCenter achievement overlay screen with the information of the specified achievement. This overlay will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

### Syntax

```gml
GameCenter_PresentView_Achievement(achievement_id)
```

|Argument|Type|Description|
|---|---|---|
|achievement_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique achievement identification string.|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_PresentView_DidFinish`](Async_Event_Types#gamecenter_presentview_didfinish)

### Example

```gml
GameCenter_PresentView_Achievement(achievement_id);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Leaderboards

This function displays the Apple GameCenter achievement overlay screen with all your leaderboards information. This overlay will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

### Syntax

```gml
GameCenter_PresentView_Leaderboards()
```

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_PresentView_DidFinish`](Async_Event_Types#gamecenter_presentview_didfinish)

### Example

```gml
GameCenter_PresentView_Leaderboards();
```

### Replaces

```gml
achievement_show_leaderboards()
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Leaderboard

This function displays the Apple GameCenter leaderboard overlay screen with the information of a specific leaderboard. This overlay will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

### Syntax

```gml
GameCenter_PresentView_Leaderboard(id, timescope, playerscope)
```

|Argument|Type|Description|
|---|---|---|
|id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique leaderboard identification string.|
|timescope|[GameCenter_Leaderboard_TimeScope](Constants#gamecenter_leaderboard_timescope)|The time scope to be displayed.|
|playerscope|[GameCenter_Leaderboard_PlayerScope](Constants#gamecenter_leaderboard_playerscope)|The player scope to be displayed.|

### Returns

> N/A

### Example

```gml
GameCenter_PresentView_Leaderboard("YYLeaderboard1", GameCenter_Leaderboard_TimeScope_AllTime, GameCenter_Leaderboard_PlayerScope_Global);
```

<br />
<br />

---
# LocalPlayer


<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_Authenticate

This function requests the API for user authentication with GameCenter credentials. When using the Apple GameCenter extension you need to call this function before using any other functions. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback upon completion.

### Syntax

```gml
GameCenter_LocalPlayer_Authenticate()
```

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_Authenticate`](Async_Event_Types#gamecenter_authenticate)

### Example

```gml
GameCenter_LocalPlayer_Authenticate();
```

### Replaces

```gml
achievement_login()
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsAuthenticated

This function checks if the currently logged in user is authenticated or not.

### Syntax

```gml
GameCenter_LocalPlayer_IsAuthenticated()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Whether or not authentication succeeded.

### Example

```gml
var _auth = GameCenter_LocalPlayer_IsAuthenticated();
```

### Replaces

```gml
achievement_login_status()
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsUnderage

This function checks if the currently logged in user is underage or not.

### Syntax

```gml
GameCenter_LocalPlayer_IsUnderage()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Whether or not the current player is underaged.

### Example

```gml
var _underage = GameCenter_LocalPlayer_IsUnderage();
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_GetInfo

This function queries the Apple GameCenter server for information on the current player. The function will return a JSON formatted string that can be parsed into a struct using [`json_parse`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).

### Syntax

```gml
GameCenter_LocalPlayer_GetInfo()
```

### Returns

> [PlayerJSON](JSON_Structs#playerjson) A **JSON formatted string** containing player information.

### Example

```gml
var _json = GameCenter_LocalPlayer_GetInfo();
var _player_info = json_parse(_json);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsMultiplayerGamingRestricted

This function returns whether multiplayer gaming is restricted or not.

### Syntax

```gml
GameCenter_LocalPlayer_IsMultiplayerGamingRestricted()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Whether multiplayer gaming is restricted or not.

### Example

```gml
var _multiplayer_restricted = GameCenter_LocalPlayer_IsMultiplayerGamingRestricted();
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted

A Boolean value that indicates whether the player can use personalized communication on the device.

See: [`personalizedCommunicationRestricted`](https://developer.apple.com/documentation/gamekit/gklocalplayer/3547278-personalizedcommunicationrestric)

### Syntax

```gml
GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Whether personalized communication is restricted or not.

### Example

```gml
GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted();
```

<br />
<br />

---
# SavedGames


<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Fetch

This function requests the Apple GameCenter API to fetch all the existing saved slots. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Syntax

```gml
GameCenter_SavedGames_Fetch();
```

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_SavedGames_Fetch`](Async_Event_Types#gamecenter_savedgames_fetch)

### Example

```gml
GameCenter_SavedGames_Fetch();
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Save

This function requests the Apple GameCenter API to save a data string to a save slot. If the slot doesn't exist it gets created (if it exists data is overwritten). The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Syntax

```gml
GameCenter_SavedGames_Save(name, data)
```

|Argument|Type|Description|
|---|---|---|
|name|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the save game slot.|
|data|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The data string to be saved. Note that you can save complex data by using structs/arrays/maps/lists and converting them to strings.|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_SavedGames_Save`](Async_Event_Types#GameCenter_SavedGames_Save)

### Example

```gml
GameCenter_SavedGames_Save(name, data);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Delete

This function requests the Apple GameCenter API to delete an existing save slot with the given name. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Syntax

```gml
GameCenter_SavedGames_Delete(name)
```

|Argument|Type|Description|
|---|---|---|
|name|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the save game slot.|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_SavedGames_Delete`](Async_Event_Types#gamecenter_savedgames_delete)

### Example

```gml
GameCenter_SavedGames_Delete(name);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_GetData

This function requests the Apple GameCenter API to get the data string saved inside a given save slot. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Syntax

```gml
GameCenter_SavedGames_GetData(name)
```

|Argument|Type|Description|
|---|---|---|
|name|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the save game slot.|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_SavedGames_GetData`](Async_Event_Types#gamecenter_savedgames_getdata)

### Example

```gml
GameCenter_SavedGames_GetData(name);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_ResolveConflict

This function requests the Apple GameCenter API to perform a conflict resolution given a conflict id. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Syntax

```gml
GameCenter_SavedGames_ResolveConflict(conflict_id, data)
```

|Argument|Type|Description|
|---|---|---|
|conflict_id|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique identifier of the conflict.|
|data|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string containing the data you want to save (note that you can use a JSON formatted string to store data)|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_SavedGames_ResolveConflict`](Async_Event_Types#gamecenter_savedgames_resolveconflict)

### Example

```gml
GameCenter_SavedGames_ResolveConflict(conflict_id, data);
```

<br />
<br />

---
# Leaderboard


<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_Submit

This function requests the Apple GameCenter API to submit a score to a given leaderboard. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Syntax

```gml
GameCenter_Leaderboard_Submit(id, score, context)
```

|Argument|Type|Description|
|---|---|---|
|id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the leaderboard.|
|score|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The value to be submitted to the leaderboard (remember that only the highest score value is displayed in the leaderboard).|
|context|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|**OPTIONAL** This parameter corresponds to the [`context`](https://developer.apple.com/documentation/gamekit/gkscore/1399250-context?language=objc) parameter.|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_Leaderboard_Submit`](Async_Event_Types#gamecenter_leaderboard_submit)

### Example

```gml
var _score = irandom(999);
GameCenter_Leaderboard_Submit("YYLeaderboard2", _score);
```

### Replaces

```gml
achievement_post_score()
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_LoadGlobal

This function loads the leaderboard's global data for the specified leaderboard IDs that Game Center uses.

### Syntax

```gml
GameCenter_Leaderboard_LoadGlobal(leaderboardID, timeScope, rangeStart, rangeEnd)
```

|Argument|Type|Description|
|---|---|---|
|leaderboardID|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the leaderboard to load.|
|timeScope|[`GameCenter_Leaderboard_TimeScope`](Constants#gamecenter_leaderboard_timescope)|The time scope to load (today, week or all time).|
|rangeStart|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies the range of ranks to use for getting the scores. The minimum rank is 1 and the maximum rank is 100.|
|rangeEnd|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies the range of ranks to use for getting the scores. The minimum rank is 1 and the maximum rank is 100.|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_Leaderboard_Load`](Async_Event_Types#gamecenter_leaderboard_load)

### Example

```gml
GameCenter_Leaderboard_LoadGlobal("YYLeaderboard2", GameCenter_Leaderboard_TimeScope_AllTime, 1, 5);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_LoadFriendsOnly

This function loads the Friends data for the specified leaderboard IDs that Game Center uses.

### Syntax

```gml
GameCenter_Leaderboard_LoadFriendsOnly(leaderboardID, timeScope, rangeStart, rangeEnd)
```

|Argument|Type|Description|
|---|---|---|
|leaderboardID|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the leaderboard to load.|
|timeScope|[`GameCenter_Leaderboard_TimeScope`](Constants#gamecenter_leaderboard_timescope)|The time scope to load (today, week or all time).tion|
|rangeStart|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies the range of ranks to use for getting the scores. The minimum rank is 1 and the maximum rank is 100.|
|rangeEnd|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies the range of ranks to use for getting the scores. The minimum rank is 1 and the maximum rank is 100.|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_Leaderboard_Load`](Async_Event_Types#gamecenter_leaderboard_load)

### Example

```gml
GameCenter_Leaderboard_LoadFriendsOnly("YYLeaderboard1", GameCenter_Leaderboard_TimeScope_AllTime, 1, 5);
```

<br />
<br />

---
# Achievement


<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_Report

This function requests the Apple GameCenter API to update the completion percentage of the given achievement. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback upon completion.

### Syntax

```gml
GameCenter_Achievement_Report(identifier, percent, showcompletionbanner)
```

|Argument|Type|Description|
|---|---|---|
|identifier|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier for the achievement.|
|percent|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The new completion percentage.|
|showcompletionbanner|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to show the completion banner.|


### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_Achievement_Report`](Async_Event_Types#gamecenter_achievement_report)

### Example

```gml
GameCenter_Achievement_Report("YYAchievement2", 100, true);
```

### Replaces

```gml
achievement_post()
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_ResetAll

This function resets all previously earned/reported achievements. This function is for debug purposes only and should not be used in production, unless specifically required.

### Syntax

```gml
GameCenter_Achievement_ResetAll()
```

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_Achievement_ResetAll`](Async_Event_Types#gamecenter_achievement_resetall)

### Example

```gml
GameCenter_Achievement_ResetAll();
```

### Replaces

```gml
achievement_reset()
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_Load

This function will load data from all the achievements the player has progressed on.

### Syntax

```gml
GameCenter_Achievement_Load()
```

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`GameCenter_Achievement_Load`](Async_Event_Types#gamecenter_achievement_load)

### Example

```gml
GameCenter_Achievement_Load();
```

<br />
<br />

---
# MacOS


<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_MacOS_SetWindowHandle

This function passes the GameMaker window handle, as returned by [`window_handle`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Cameras_And_Display/The_Game_Window/window_handle.htm), to the extension.

On MacOS we need to pass this to the extension before actually using any functionality, or else the extension won't show any GameCenter pop-ups.

### Syntax

```gml
GameCenter_MacOS_SetWindowHandle(result_of_window_handle)
```

|Argument|Type|Description|
|---|---|---|
|result_of_window_handle|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The result of a call to [`window_handle`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Cameras_And_Display/The_Game_Window/window_handle.htm)|

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) `true` if successful or `false` if the window is undefined or the view controller is undefined

### Example

```gml
var _handle = window_handle();
GameCenter_MacOS_SetWindowHandle(_handle);
```

<br />
<br />

---
# AccessPoint


<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_SetActive

Set a boolean value that determines whether to display the access point.

### Syntax

```gml
GameCenter_AccessPoint_SetActive(isActive)
```

|Argument|Type|Description|
|---|---|---|
|isActive|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the access point should be active.|

### Returns

> N/A

### Example

```gml
GameCenter_AccessPoint_SetActive(true);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_GetActive

Get a boolean value that determines whether to display the access point.

### Syntax

```gml
GameCenter_AccessPoint_GetActive()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Whether the access point is active.

### Example

```gml
var _active = GameCenter_AccessPoint_GetActive();
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_SetLocation

Set the corner of the screen to display the access point.

### Syntax

```gml
GameCenter_AccessPoint_SetLocation(pointlocation)
```

|Argument|Type|Description|
|---|---|---|
|pointlocation|[GameCenter_AccessPoint_Location](Constants#gamecenter_accesspoint_location)|The corner of the screen to display the access point.|

### Returns

> N/A

### Example

```gml
GameCenter_AccessPoint_SetLocation(GameCenter_AccessPoint_Location_BottomLeading);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_GetLocation

Get the corner of the screen to display the access point.

### Syntax

```gml
GameCenter_AccessPoint_GetLocation()
```

### Returns

> [GameCenter_AccessPoint_Location](Constants#gamecenter_accesspoint_location)

### Example

```gml
var _location = GameCenter_AccessPoint_GetLocation();
switch(_location) {
    case GameCenter_AccessPoint_Location_TopLeading:
        break;
    case GameCenter_AccessPoint_Location_TopTrailing:
        break;
    case GameCenter_AccessPoint_Location_BottomLeading:
        break;
    case GameCenter_AccessPoint_Location_BottomTrailing:
        break;
}
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_IsPresentingGameCenter

A boolean value that indicates whether the game is presenting the Game Center dashboard.

### Syntax

```gml
GameCenter_AccessPoint_IsPresentingGameCenter()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

### Example

```gml
var _presenting = GameCenter_AccessPoint_IsPresentingGameCenter();
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_IsVisible

A boolean value that indicates whether the access point is visible.

### Syntax

```gml
GameCenter_AccessPoint_IsVisible()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

### Example

```gml
var _visible = GameCenter_AccessPoint_IsVisible();
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_SetShowHighlights

Set a boolean value that indicates whether to display highlights for achievements and current ranks for leaderboards.

### Syntax

```gml
GameCenter_AccessPoint_SetShowHighlights(show)
```

|Argument|Type|Description|
|---|---|---|
|show|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to display highlights for achievements and current ranks for leaderboards.|

### Returns

> N/A

### Example

```gml
GameCenter_AccessPoint_SetShowHighlights(true);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_GetShowHighlights

Get a boolean value that indicates whether to display highlights for achievements and current ranks for leaderboards.

### Syntax

```gml
GameCenter_AccessPoint_GetShowHighlights()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

### Example

```gml
var _highlights = GameCenter_AccessPoint_GetShowHighlights();
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_GetCoordinate

Get information on the frame of the access point in screen coordinates.

### Syntax

```gml
GameCenter_AccessPoint_GetCoordinate(coordinate)
```

|Argument|Type|Description|
|---|---|---|
|coordinate|[GameCenter_AccessPoint_Coordinate](Constants#gamecenter_accesspoint_coordinate)|The type of coordinate to get.|

### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) The value of the requested coordinate.

### Example

```gml
var _origin = [
    GameCenter_AccessPoint_GetCoordinate(GameCenter_AccessPoint_Coordinate_OriginX),
    GameCenter_AccessPoint_GetCoordinate(GameCenter_AccessPoint_Coordinate_OriginY)
];
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_PresentWithState

This function displays the Game Center dashboard in the specified state.

### Syntax

```gml
GameCenter_AccessPoint_PresentWithState(state)
```

|Argument|Type|Description|
|---|---|---|
|state|[GameCenter_AccessPoint_State](Constants#gamecenter_accesspoint_state)|The state in which to display the dashboard.|

### Returns

> N/A

### Example

```gml
GameCenter_AccessPoint_PresentWithState(GameCenter_AccessPoint_State_Achievements);
```

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_Present

This function displays the Game Center dashboard.

### Syntax

```gml
GameCenter_AccessPoint_Present()
```

### Returns

> N/A

### Example

```gml
GameCenter_AccessPoint_Present();
```

<br />
<br />

---
