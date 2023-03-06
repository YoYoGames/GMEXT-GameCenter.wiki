# PresentView Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Default

Description: This function displays the general Apple GameCenter overlay
screen with information on achievements and leaderboards. This overlay
will trigger an ASYNC SOCIAL EVENT when closed.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_PresentView_DidFinish\"


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_PresentView_Default()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_PresentView_Default()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Achievements

Description: This function displays the Apple GameCenter achievement
overlay screen with all your achievement information. This overlay will
trigger an ASYNC SOCIAL EVENT when closed.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_PresentView_DidFinish\"


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_PresentView_Achievements
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_PresentView_Achievements
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Achievement

Description: This function displays the Apple GameCenter achievement
overlay screen with the information of the specified achievement. This
overlay will trigger an ASYNC SOCIAL EVENT when closed.

Params:

> *{string}* **achievementId**: The unique achievement identification
> string.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_PresentView_DidFinish\"


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_PresentView_Achievement(achievement_id)
```

|Argument|Type|Description|
|---|---|---|
|achievement_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_PresentView_Achievement(achievement_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Leaderboards

Description: This function displays the Apple GameCenter achievement
overlay screen with all your leaderboards information. This overlay will
trigger an ASYNC SOCIAL EVENT when closed.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_PresentView_DidFinish\"

#   {#section-9}


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_PresentView_Leaderboards()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_PresentView_Leaderboards()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_Leaderboard

Description: This function displays the Apple GameCenter leaderboard
overlay screen with the information of a specific leaderboard. This
overlay will trigger an ASYNC SOCIAL EVENT when closed.

Params:

> *{string}* **leaderId**: The unique leaderboard identification string.
>
> *{[[Time Scope]{.underline}](#time-scope)}* **timeScope**: The time
> scope to be displayed.
>
> *{[[Player Scope]{.underline}](#player-scope)}* **playerScope**: The
> player scope to be displayed.

Returns: N/A


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_PresentView_Leaderboard(id,timescope,playerscope)
```

|Argument|Type|Description|
|---|---|---|
|id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|timescope|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|
|playerscope|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_PresentView_Leaderboard(id,timescope,playerscope)
```

### Replaces

```gml
replaces_this_function()
```

---
# LocalPlayer Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_Authenticate

Description: This function requests the API for user authentication with
GameCenter credentials. When using the Apple GameCenter extension you
need to call this function before using any other functions. The
function will not return any value but it will create a request that
will trigger an ASYNC SOCIAL EVENT callback upon completion.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_Authenticate\"
>
> success: {*boolean*} whether or not the task succeeded.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_LocalPlayer_Authenticate()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_LocalPlayer_Authenticate()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsAuthenticated

Description: This function checks if the current logged in user is
authenticated or not.

Returns: {*boolean*} whether or not authentication succeeded.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_LocalPlayer_IsAuthenticated()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_LocalPlayer_IsAuthenticated()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsUnderage

Description: This function checks if the current logged in user is
underage or not.

Returns: {*boolean*} whether or not the current player is underaged.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_LocalPlayer_IsUnderage()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_LocalPlayer_IsUnderage()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_GetInfo

Description: This function queries the Apple GameCenter server for
information on the current player. The function will return a json
formatted string that can be parsed into a struct using **json_parse**.

Returns: {[[PlayerJSON]{.underline}](#playerjson)} A **json formatted
string** containing player information.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_LocalPlayer_GetInfo()
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GameCenter_LocalPlayer_GetInfo()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsMultiplayerGamingRestricted



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_LocalPlayer_IsMultiplayerGamingRestricted()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_LocalPlayer_IsMultiplayerGamingRestricted()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted()
```

### Replaces

```gml
replaces_this_function()
```

---
# SavedGames Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Fetch

Description: This function requests the Apple GameCenter API to fetch
all the existing saved slots. The function will not return any value but
it will create a request that will trigger an ASYNC SOCIAL EVENT
callback when the task is resolved.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_SavedGames_Fetch\"
>
> success: {*boolean*} whether or not the task succeeded.
>
> slots: {string} **json formatted** string with an **array** of
> [[SlotJSON]{.underline}](#slotjson).


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_SavedGames_Fetch()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_SavedGames_Fetch()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Save

Description: This function requests the Apple GameCenter API to save a
data string to a save slot, if the slot doesn't exist it gets created
(if it exists data is overwritten). The function will not return any
value but it will create a request that will trigger an ASYNC SOCIAL
EVENT callback when the task is resolved.

Params:

> *{string}* **slotName**: the unique identifier of the save game slot.
>
> *{string}* **data**: the data string to be saved. Note that you can
> save complex data by using structs/arrays/maps/lists and converting
> them to strings.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_SavedGames_Save\"
>
> success: {*boolean*} whether or not the task succeeded.
>
> name: the unique identifier of the save game slot.
>
> slot: {string} **json formatted** string following the
> [[SlotJSON]{.underline}](#slotjson) structure.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_SavedGames_Save(name,data)
```

|Argument|Type|Description|
|---|---|---|
|name|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|data|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_SavedGames_Save(name,data)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Delete

Description: This function requests the Apple GameCenter API to delete
an existing save slot with the given name. The function will not return
any value but it will create a request that will trigger an ASYNC SOCIAL
EVENT callback when the task is resolved.

Params:

> *{string}* **name**: the unique identifier of the save game slot.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_SavedGames_Delete\"
>
> success: {*boolean*} whether or not the task succeeded.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_SavedGames_Delete(name)
```

|Argument|Type|Description|
|---|---|---|
|name|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_SavedGames_Delete(name)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_GetData

Description: This function requests the Apple GameCenter API to get the
data string saved inside a given save slot. The function will not return
any value but it will create a request that will trigger an ASYNC SOCIAL
EVENT callback when the task is resolved.

Params:

> *{string}* **slotName**: the unique identifier of the save game slot.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_SavedGames_GetData\"
>
> success: {*boolean*} whether or not the task succeeded.

**\<if successful\>**

> data: {*string*} the data stored inside the save slot.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_SavedGames_GetData(name)
```

|Argument|Type|Description|
|---|---|---|
|name|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_SavedGames_GetData(name)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_ResolveConflict

Description: This function requests the Apple GameCenter API to perform
a conflict resolution given a conflict id. The function will not return
any value but it will create a request that will trigger an ASYNC SOCIAL
EVENT callback when the task is resolved.

Params:

> *{real}* **conflictId**: the unique identifier of the conflict.
>
> *{string}* **data**: a string containing the data you want to save
> (note you can use json formatted string to store data).

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_SavedGames_ResolveConflict\"
>
> success: {*boolean*} whether or not the task succeeded.
>
> conflict_ind: {*real*} the unique identification index of the resolved
> conflict.

##  {#section-7}

##   {#section-8}


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_SavedGames_ResolveConflict(conlfict_id,data)
```

|Argument|Type|Description|
|---|---|---|
|conlfict_id|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|
|data|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_SavedGames_ResolveConflict(conlfict_id,data)
```

### Replaces

```gml
replaces_this_function()
```

---
# Leaderboard Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_Submit

Description: This function requests the Apple GameCenter API to submit a
score to a given leaderboard. The function will not return any value but
it will create a request that will trigger an ASYNC SOCIAL EVENT
callback when the task is resolved.

Params:

> *{string}* **leaderId**: the unique identifier of the leaderboard.
>
> *{real}* **score**: the value to be submitted to the leaderboard
> (remember that only the highest score value is displayed in the
> leaderboard).

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_Leaderboard_Submit\"
>
> success: {*boolean*} whether or not the task succeeded.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_Leaderboard_Submit(id,score,context)
```

|Argument|Type|Description|
|---|---|---|
|id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|score|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|
|context|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_Leaderboard_Submit(id,score,context)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_LoadGlobal



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_Leaderboard_LoadGlobal(leaderboardID,timeScope,rangeStart,rangeEnd)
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
GameCenter_Leaderboard_LoadGlobal(leaderboardID,timeScope,rangeStart,rangeEnd)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_LoadFriendsOnly



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_Leaderboard_LoadFriendsOnly(leaderboardID,timeScope,rangeStart,rangeEnd)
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
GameCenter_Leaderboard_LoadFriendsOnly(leaderboardID,timeScope,rangeStart,rangeEnd)
```

### Replaces

```gml
replaces_this_function()
```

---
# Achievement Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_Report

Description: This function requests the Apple GameCenter API to update
the completion percentage of the given achievement. The function will
not return any value but it will create a request that will trigger an
ASYNC SOCIAL EVENT callback upon completion.

Returns: N/A

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_Achievements_Report\"
>
> success: {*boolean*} whether or not the task succeeded.
>
> achievement_id: {*string*} The unique name of the achievement.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_Achievement_Report(identifier,percent,showcompletionbanner)
```

|Argument|Type|Description|
|---|---|---|
|identifier|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
|percent|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|
|showcompletionbanner|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_Achievement_Report(identifier,percent,showcompletionbanner)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_ResetAll

Description: This function resets all previously earned/reported
achievements. This function is for debug purposes only and should not be
used in production, unless specifically required..

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_Achievements_ResetAll\"
>
> success: {*boolean*} whether or not the task succeeded.


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_Achievement_ResetAll()
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GameCenter_Achievement_ResetAll()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_Load

Description: This function will load data from all the achievements the
player has progressed on.

Triggers: ASYNC SOCIAL EVENT

> type: \"GameCenter_Achievements_Load\"
>
> success: {*boolean*} whether or not the task succeeded.
>
> data: {Array.[[AchievementJSON]{.underline}](#achievementjson)} A
> **json formatted string** containing an array of
> [[AchievementJSON]{.underline}](#achievementjson) information (can be
> parsed into a struct using json_parse)

##   {#section-5}


> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_Achievement_Load()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_Achievement_Load()
```

### Replaces

```gml
replaces_this_function()
```

---
# MacOS Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_MacOS_RegisterCallbacks



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_MacOS_RegisterCallbacks(please,do,NOT,call)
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
GameCenter_MacOS_RegisterCallbacks(please,do,NOT,call)
```

### Replaces

```gml
replaces_this_function()
```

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

---
# AccessPoint Functions

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_SetActive



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_SetActive(isActive)
```

|Argument|Type|Description|
|---|---|---|
|isActive|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_SetActive(isActive)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_GetActive



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_GetActive()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_GetActive()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_SetLocation



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_SetLocation(pointlocation)
```

|Argument|Type|Description|
|---|---|---|
|pointlocation|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_SetLocation(pointlocation)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_GetLocation



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_GetLocation()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_GetLocation()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_IsPresentingGameCenter



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_IsPresentingGameCenter()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_IsPresentingGameCenter()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_IsVisible



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_IsVisible()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_IsVisible()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_SetShowHighlights



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_SetShowHighlights(show)
```

|Argument|Type|Description|
|---|---|---|
|show|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_SetShowHighlights(show)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_GetShowHighlights



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_GetShowHighlights()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_GetShowHighlights()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_GetCoordinate



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_GetCoordinate(coordinate)
```

|Argument|Type|Description|
|---|---|---|
|coordinate|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_GetCoordinate(coordinate)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_PresentWithState



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_PresentWithState(state)
```

|Argument|Type|Description|
|---|---|---|
|state|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_PresentWithState(state)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_AccessPoint_Present



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GameCenter_AccessPoint_Present()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GameCenter_AccessPoint_Present()
```

### Replaces

```gml
replaces_this_function()
```

---
