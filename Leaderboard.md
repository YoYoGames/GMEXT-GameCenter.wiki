<a id="top"></a>

# **Leaderboard**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GameCenter_Leaderboard_Submit](leaderboard#gamecenter_leaderboard_submit)
* [GameCenter_Leaderboard_LoadGlobal](leaderboard#gamecenter_leaderboard_loadglobal)
* [GameCenter_Leaderboard_LoadFriendsOnly](leaderboard#gamecenter_leaderboard_loadfriendsonly)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [GameCenter_Leaderboard_PlayerScope](leaderboard#gamecenter_leaderboard_playerscope)
* [GameCenter_Leaderboard_TimeScope](leaderboard#gamecenter_leaderboard_timescope)
* [GameCenter_Leaderboard_Type](leaderboard#gamecenter_leaderboard_type)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_Leaderboard_Submit

This function requests the Apple GameCenter API to submit a score to a given leaderboard. The function will not return any value but it will create a request that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the task is resolved.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_Leaderboard_Submit(id, score, context=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the leaderboard.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value to be submitted to the leaderboard (remember that only the highest score value is displayed in the leaderboard).|
|context|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This is an integer value that your game uses. It corresponds to the [context](https://developer.apple.com/documentation/gamekit/gkscore/1399250-context?language=objc) parameter.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Leaderboard_Submit"|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

<br>

**Example:**

```gml
var _score = irandom(999);
GameCenter_Leaderboard_Submit("YYLeaderboard2", _score);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_Leaderboard_LoadGlobal

This function loads the leaderboard's global data for the specified leaderboard IDs that Game Center uses.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_Leaderboard_LoadGlobal(leaderboardID, timeScope, rangeStart, rangeEnd)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboardID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the leaderboard|
|timeScope|[GameCenter_Leaderboard_TimeScope](leaderboard#gamecenter_leaderboard_timescope)|The time scope to load (today, week or all time).|
|rangeStart|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies the range of ranks to use for getting the scores. The minimum rank is 1 and the maximum rank is 100.|
|rangeEnd|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies the range of ranks to use for getting the scores. The minimum rank is 1 and the maximum rank is 100.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Leaderboard_Load"|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Whether or not the task succeeded.|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|time_scope|[GameCenter_Leaderboard_TimeScope](leaderboard#gamecenter_leaderboard_timescope)|The time scope that was loaded.|
|range_start|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The range start of ranks to use for getting the scores (1-100).|
|range_end|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The range end of ranks to use for getting the scores (1-100).|
|player_scope|[GameCenter_Leaderboard_PlayerScope](leaderboard#gamecenter_leaderboard_playerscope)|The player scope that was loaded.|
|leaderboard_title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The title of the leaderboard.|
|leaderboard_group|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|leaderboard_type|[GameCenter_Leaderboard_Type](leaderboard#gamecenter_leaderboard_type)|The type of leaderboard.|
|leaderboard_start_date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The start date of the leaderboard.|
|leaderboard_next_start_date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The next start date of the leaderboard.|
|leaderboard_duration|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The duration of the leaderboard.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the **error_*** are only present if **success** is `false` (async response will not have any other members in that case)|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code returned, in case of an error.|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message, in case of an error.|
|total_players_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of players in the leaderboard.|
|local_context|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_formatted_score|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_info|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|entries|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|for the following **X** will take values from **0** to **entries-1**|
|entry_context_X|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The context for the X'th entry.|
|entry_date_X|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The date of the X'th entry.|
|entry_rank_X|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank of the X'th entry.|
|entry_score_X|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score for the X'th entry.|
|entry_formatted_score_X|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|entry_info_X|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|entry_info_X|

<br>

**Example:**

```gml
GameCenter_Leaderboard_LoadGlobal("YYLeaderboard2", GameCenter_Leaderboard_TimeScope_AllTime, 1, 5);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_Leaderboard_LoadFriendsOnly

This function loads the Friends data for the specified leaderboard IDs that Game Center uses.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_Leaderboard_LoadFriendsOnly(leaderboardID, timeScope, rangeStart, rangeEnd)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboardID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the leaderboard to load.|
|timeScope|[GameCenter_Leaderboard_TimeScope](leaderboard#gamecenter_leaderboard_timescope)|The time scope to load (today, week or all time).|
|rangeStart|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies the range of ranks to use for getting the scores. The minimum rank is 1 and the maximum rank is 100.|
|rangeEnd|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies the range of ranks to use for getting the scores. The minimum rank is 1 and the maximum rank is 100.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Leaderboard_Load"|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Whether or not the task succeeded.|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|time_scope|[GameCenter_Leaderboard_TimeScope](leaderboard#gamecenter_leaderboard_timescope)|The time scope that was loaded.|
|range_start|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The range start of ranks to use for getting the scores (1-100).|
|range_end|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The range end of ranks to use for getting the scores (1-100).|
|player_scope|[GameCenter_Leaderboard_PlayerScope](leaderboard#gamecenter_leaderboard_playerscope)|The player scope that was loaded.|
|leaderboard_title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The title of the leaderboard.|
|leaderboard_group|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|leaderboard_type|[GameCenter_Leaderboard_Type](leaderboard#gamecenter_leaderboard_type)|The type of leaderboard.|
|leaderboard_start_date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The start date of the leaderboard.|
|leaderboard_next_start_date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The next start date of the leaderboard.|
|leaderboard_duration|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The duration of the leaderboard.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the **error_*** are only present if **success** is `false` (async response will not have any other members in that case)|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code returned, in case of an error.|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message, in case of an error.|
|total_players_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of players in the leaderboard.|
|local_context|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_formatted_score|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_info|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|entries|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|for the following **X** will take values from **0** to **entries-1**|
|entry_context_X|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The context for the X'th entry.|
|entry_date_X|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The date of the X'th entry.|
|entry_rank_X|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank of the X'th entry.|
|entry_score_X|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score for the X'th entry.|
|entry_formatted_score_X|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|entry_info_X|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|entry_info_X|

<br>

**Example:**

```gml
GameCenter_Leaderboard_LoadFriendsOnly("YYLeaderboard1", GameCenter_Leaderboard_TimeScope_AllTime, 1, 5);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_Leaderboard_PlayerScope

A constant that tells whose scores to show

These constants are referenced by the following functions:

* [GameCenter_Leaderboard_LoadGlobal](leaderboard#gamecenter_leaderboard_loadglobal)
* [GameCenter_Leaderboard_LoadFriendsOnly](leaderboard#gamecenter_leaderboard_loadfriendsonly)
* [GameCenter_PresentView_Leaderboard](presentview#gamecenter_presentview_leaderboard)

<br>

|Member|Description|
|----|----|
|`GameCenter_Leaderboard_PlayerScope_Global`|This leaderboard shows all scores|
|`GameCenter_Leaderboard_PlayerScope_FriendsOnly`|This leaderboard shows friends only|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_Leaderboard_TimeScope

A constant that tells the time period to show scores from

These constants are referenced by the following functions:

* [GameCenter_Leaderboard_LoadGlobal](leaderboard#gamecenter_leaderboard_loadglobal)
* [GameCenter_Leaderboard_LoadFriendsOnly](leaderboard#gamecenter_leaderboard_loadfriendsonly)
* [GameCenter_PresentView_Leaderboard](presentview#gamecenter_presentview_leaderboard)

<br>

|Member|Description|
|----|----|
|`GameCenter_Leaderboard_TimeScope_Today`|The leaderboard shows today's scores|
|`GameCenter_Leaderboard_TimeScope_Week`|The leaderboard shows this week's scores|
|`GameCenter_Leaderboard_TimeScope_AllTime`|The leaderboard shows all-time scores|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_Leaderboard_Type

A constant describing the type of leaderboard: classic (all-time) or recurring (interval)

These constants are referenced by the following functions:

* [GameCenter_Leaderboard_LoadGlobal](leaderboard#gamecenter_leaderboard_loadglobal)
* [GameCenter_Leaderboard_LoadFriendsOnly](leaderboard#gamecenter_leaderboard_loadfriendsonly)

<br>

|Member|Description|
|----|----|
|`GameCenter_Leaderboard_Type_Classic`|This type of leaderboard tracks all-time scores|
|`GameCenter_Leaderboard_Type_Recurring`|This type of leaderboard resets based on an interval that you define|

<br>