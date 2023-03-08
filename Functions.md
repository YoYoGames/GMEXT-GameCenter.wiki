# PresentView Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Default

This function displays the general Apple GameCenter overlay screen with information on achievements and leaderboards. This overlay will trigger an ASYNC SOCIAL EVENT when closed.

### Syntax

```gml
GameCenter_PresentView_Default()
```

### Returns

> N/A

### Triggers:

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_PresentView_DidFinish`

### Example

```gml
GameCenter_PresentView_Default()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Achievements

This function displays the Apple GameCenter achievement overlay screen with all your achievement information. This overlay will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

Returns: N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_PresentView_DidFinish`

### Syntax

```gml
GameCenter_PresentView_Achievements();
```

### Returns

> N/A

### Example

```gml
GameCenter_PresentView_Achievements();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Achievement

This function displays the Apple GameCenter achievement overlay screen with the information of the specified achievement. This overlay will trigger an ASYNC SOCIAL EVENT when closed.

Returns: N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_PresentView_DidFinish`

### Syntax

```gml
GameCenter_PresentView_Achievement(achievement_id)
```

|Argument|Type|Description|
|---|---|---|
|achievement_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique achievement identification string.|

### Returns

> N/A

### Example

```gml
GameCenter_PresentView_Achievement(achievement_id);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Leaderboards

This function displays the Apple GameCenter achievement overlay screen with all your leaderboards information. This overlay will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

Returns: N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_PresentView_DidFinish`

### Syntax

```gml
GameCenter_PresentView_Leaderboards()
```

### Returns

> N/A

### Example

```gml
GameCenter_PresentView_Leaderboards();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
|timescope|[GameCenter_Leaderboard_TimeScope](Constants.md#gamecenter_leaderboard_timescope)|The time scope to be displayed.|
|playerscope|[GameCenter_Leaderboard_PlayerScope](Constants.md#gamecenter_leaderboard_playerscope)|The player scope to be displayed.|

### Returns

> N/A

### Example

```gml
GameCenter_PresentView_Leaderboard(id, timescope, playerscope);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
# LocalPlayer Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_Authenticate

This function requests the API for user authentication with GameCenter credentials. When using the Apple GameCenter extension you need to call this function before using any other functions. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback upon completion.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_Authenticate`

success: {*boolean*} whether or not the task succeeded.

### Syntax

```gml
GameCenter_LocalPlayer_Authenticate()
```

### Returns

> N/A

### Example

```gml
GameCenter_LocalPlayer_Authenticate();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsAuthenticated

This function checks if the current logged in user is authenticated or not.

### Syntax

```gml
GameCenter_LocalPlayer_IsAuthenticated()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Whether or not authentication succeeded.

### Example

```gml
GameCenter_LocalPlayer_IsAuthenticated();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsUnderage

This function checks if the current logged in user is underage or not.

### Syntax

```gml
GameCenter_LocalPlayer_IsUnderage()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Whether or not the current player is underaged.

### Example

```gml
GameCenter_LocalPlayer_IsUnderage();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_LocalPlayer_GetInfo();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_LocalPlayer_IsMultiplayerGamingRestricted();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted

This function returns whether personalized communication is restricted or not.

### Syntax

```gml
GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted()
```

### Returns

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Whether personalized communication is restricted or not.

### Example

```gml
GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
# SavedGames Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Fetch

This function requests the Apple GameCenter API to fetch all the existing saved slots. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_SavedGames_Fetch`

|Key|Datatype|Description|
|---|---|---|
|success|boolean|Whether or not the task succeeded.|
|slots|string|**JSON formatted** string with an **array** of [SlotJSON](JSON_Structs#slotjson)|

### Syntax

```gml
GameCenter_SavedGames_Fetch();
```

### Returns

> N/A

### Example

```gml
GameCenter_SavedGames_Fetch();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Save

This function requests the Apple GameCenter API to save a data string to a save slot, if the slot doesn't exist it gets created (if it exists data is overwritten). The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_SavedGames_Save`

|Key|Type|Description|
|---|---|---|
|success|boolean|Whether or not the task succeeded.|
|name|real|the unique identifier of the save game slot.|
|slot|string|**json formatted** string following the [SlotJSON](JSON_Structs.md#slotjson) structure.|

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

### Example

```gml
GameCenter_SavedGames_Save(name, data);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Delete

This function requests the Apple GameCenter API to delete an existing save slot with the given name. The function will not return any value but it will create a request that will trigger an ASYNC SOCIAL EVENT callback when the task is resolved.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_SavedGames_Delete`

|Key|Datatype|Description|
|---|---|---|
|success|boolean|Whether or not the task succeeded.|

### Syntax

```gml
GameCenter_SavedGames_Delete(name)
```

|Argument|Type|Description|
|---|---|---|
|name|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the save game slot.|

### Returns

> N/A

### Example

```gml
GameCenter_SavedGames_Delete(name);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_GetData

This function requests the Apple GameCenter API to get the data string saved inside a given save slot. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_SavedGames_GetData`

|Key|Datatype|Description|
|---|---|---|
|success|boolean|Whether or not the task succeeded.|

**\<if successful\>**

> data: {*string*} the data stored inside the save slot.

### Syntax

```gml
GameCenter_SavedGames_GetData(name)
```

|Argument|Type|Description|
|---|---|---|
|name|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the save game slot.|

### Returns

> N/A

### Example

```gml
GameCenter_SavedGames_GetData(name);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_ResolveConflict

This function requests the Apple GameCenter API to perform a conflict resolution given a conflict id. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_SavedGames_ResolveConflict`

|Key|Datatype|Description|
|---|---|---|
|success|boolean|Whether or not the task succeeded.|
|conflict_ind|real|The unique identification index of the resolved conflict.|

### Syntax

```gml
GameCenter_SavedGames_ResolveConflict(conflict_id, data)
```

|Argument|Type|Description|
|---|---|---|
|conflict_id|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique identifier of the conflict.|
|data|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string containing the data you want to save (note you can use JSON formatted string to store data)|

### Returns

> N/A

### Example

```gml
GameCenter_SavedGames_ResolveConflict(conflict_id, data);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
# Leaderboard Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_Submit

This function requests the Apple GameCenter API to submit a score to a given leaderboard. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_Leaderboard_Submit`

|Key|Datatype|Description|
|---|---|---|
|success|boolean|Whether or not the task succeeded.|

### Syntax

```gml
GameCenter_Leaderboard_Submit(id, score, context)
```

|Argument|Type|Description|
|---|---|---|
|id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the leaderboard.|
|score|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The value to be submitted to the leaderboard (remember that only the highest score value is displayed in the leaderboard).|
|context|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|

### Returns

> N/A

### Example

```gml
GameCenter_Leaderboard_Submit(id, score, context);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_LoadGlobal

This function loads the leaderboard's global data for the specified leaderboard IDs that Game Center uses.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_Leaderboard_Load`

|Key|Datatype|Description|
|---|---|---|
|type|String|"GameCenter_Leaderboard_Load"|
|leaderboard_id|String|ID of the leaderboard|
|id|double||
|time_scope|double||
|range_start|double||
|range_end|double||
|player_scope|double||
|leaderboard_title|String||
|leaderboard_group|String||
|leaderboard_type|[GameCenter_Leaderboard_Type](Constants.md#gamecenter_leaderboard_type)||
|leaderboard_start_date|double||
|leaderboard_next_start_date|double||
|leaderboard_duration|double||
|success|double|the **error_\*** are only present if **success** is `false` (async response will not have any other members in that case)|
|error_code|double||
|error_message|string||
|total_players_count|double||
|local_context|double||
|local_date|double||
|local_rank|double||
|local_score|double||
|local_formatted_score|string||
|local_info|string||
|entries|double|for the following **X** will take values from **0** to **entries-1**|
|entry_context_X|double||
|entry_date_X|double||
|entry_rank_X|double||
|entry_score_X|double||
|entry_formatted_score_X|string||
|entry_info_X|string||

### Syntax

```gml
GameCenter_Leaderboard_LoadGlobal(leaderboardID, timeScope, rangeStart,rangeEnd)
```

|Argument|Type|Description|
|---|---|---|
|leaderboardID|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|timeScope|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|
|rangeStart|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|
|rangeEnd|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|

### Returns

> N/A

### Example

```gml
GameCenter_Leaderboard_LoadGlobal(leaderboardID, timeScope, rangeStart, rangeEnd);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_LoadFriendsOnly

This function loads the Friends data for the specified leaderboard IDs that Game Center uses.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_Leaderboard_Load`

|Key|Datatype|Description|
|---|---|---|
|type|String|"GameCenter_Leaderboard_Load"|
|leaderboard_id|string|ID of the leaderboard|
|id|double||
|time_scope|double||
|range_start|double||
|range_end|double||
|player_scope|double||
|leaderboard_title|String||
|leaderboard_group|String||
|leaderboard_type|[GameCenter_Leaderboard_Type](Constants.md#gamecenter_leaderboard_type)||
|leaderboard_start_date|double||
|leaderboard_next_start_date|double||
|leaderboard_duration|double||
|success|double|the **error_\*** are only present if **success** is `false` (async response will not have any other members in that case)|
|error_code|double||
|error_message|string||
|total_players_count|double||
|local_context|double||
|local_date|double||
|local_rank|double||
|local_score|double||
|local_formatted_score|string||
|local_info|string||
|entries|double|for the following **X** will take values from **0** to **entries-1**|
|entry_context_X|double||
|entry_date_X|double||
|entry_rank_X|double||
|entry_score_X|double||
|entry_formatted_score_X|string||
|entry_info_X|string||

### Syntax

```gml
GameCenter_Leaderboard_LoadFriendsOnly(leaderboardID, timeScope, rangeStart, rangeEnd)
```

|Argument|Type|Description|
|---|---|---|
|leaderboardID|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|timeScope|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|
|rangeStart|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|
|rangeEnd|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|

### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description

### Example

```gml
GameCenter_Leaderboard_LoadFriendsOnly(leaderboardID, timeScope, rangeStart, rangeEnd);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
# Achievement Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_Report

This function requests the Apple GameCenter API to update the completion percentage of the given achievement. The function will not return any value but it will create a request that will trigger an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback upon completion.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_Achievements_Report`

|Key|Datatype|Description|
|---|---|---|
|success|boolean|Whether or not the task succeeded.|
|achievement_id|string|The unique name of the achievement.|

### Syntax

```gml
GameCenter_Achievement_Report(identifier, percent, showcompletionbanner)
```

|Argument|Type|Description|
|---|---|---|
|identifier|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|percent|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|
|showcompletionbanner|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|


### Returns

> N/A

### Example

```gml
GameCenter_Achievement_Report(identifier, percent, showcompletionbanner);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_ResetAll

This function resets all previously earned/reported achievements. This function is for debug purposes only and should not be used in production, unless specifically required..

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_Achievements_ResetAll`

|Key|Datatype|Description|
|---|---|---|
|success|boolean|Whether or not the task succeeded.|

### Syntax

```gml
GameCenter_Achievement_ResetAll()
```

### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GameCenter_Achievement_ResetAll();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_Load

This function will load data from all the achievements the player has progressed on.

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type `GameCenter_Achievements_Load`

|Key|Datatype|Description|
|---|---|---|
|success|boolean|Whether or not the task succeeded.|
|data|Array.[AchievementJSON](JSON_Structs#achievementjson)|A **JSON formatted string** containing an array of [AchievementJSON](JSON_Structs#achievementjson) information (can be parsed into a struct using [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm))|

### Syntax

```gml
GameCenter_Achievement_Load()
```

### Returns

> 

### Example

```gml
GameCenter_Achievement_Load();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
# MacOS Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_MacOS_RegisterCallbacks



### Syntax

```gml
GameCenter_MacOS_RegisterCallbacks(please, do, NOT, call)
```

|Argument|Type|Description|
|---|---|---|
|please|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|do|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|NOT|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|call|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|

### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description

### Example

```gml
GameCenter_MacOS_RegisterCallbacks(please, do, NOT, call);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_MacOS_SetWindowHandle



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_MacOS_SetWindowHandle(result_of_window_handle)
```

|Argument|Type|Description|
|---|---|---|
|result_of_window_handle|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|

### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description

### Example

```gml
GameCenter_MacOS_SetWindowHandle(result_of_window_handle)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
# AccessPoint Functions

<a id="top"></a>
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
|isActive|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the access point should be active.|

### Returns

> N/A

### Example

```gml
GameCenter_AccessPoint_SetActive(isActive);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_AccessPoint_GetActive();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_AccessPoint_SetLocation(pointlocation);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_AccessPoint_GetLocation();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_AccessPoint_IsPresentingGameCenter();
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_AccessPoint_IsVisible()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_SetShowHighlights

Set A boolean value that indicates whether to display highlights for achievements and current ranks for leaderboards.

### Syntax

```gml
GameCenter_AccessPoint_SetShowHighlights(show)
```

|Argument|Type|Description|
|---|---|---|
|show|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to display highlights for achievements and current ranks for leaderboards.|

### Returns

> N/A

### Example

```gml
GameCenter_AccessPoint_SetShowHighlights(show)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_AccessPoint_GetShowHighlights()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_AccessPoint_GetCoordinate(coordinate);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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
GameCenter_AccessPoint_PresentWithState(state);
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<a id="top"></a>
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

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
