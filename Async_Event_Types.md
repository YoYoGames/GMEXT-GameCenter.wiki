# Async Event Types

<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[](#top)</p>

This page lists the different async event "types" that are returned by the extension, and the possible keys that will be present in the [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) ds_map.

In case **success** is `false`, [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) will not contain any other members, but will have two keys related to the error instead: 

|Key|Datatype|Description|
|---|---|---|
|error_code|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code in case anything went wrong.|
|error_message|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message in case anything went wrong.|

<br />

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_PresentView_DidFinish

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_PresentView_DidFinish"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Authenticate

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Authenticate"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_Load

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Leaderboard_Load"|
|leaderboard_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the leaderboard|
|id|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)||
|time_scope|[GameCenter_Leaderboard_TimeScope](Constants#gamecenter_leaderboard_timescope)|The time scope that was loaded.|
|range_start|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The range start of ranks to use for getting the scores (1-100).|
|range_end|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The range end of ranks to use for getting the scores (1-100).|
|player_scope|[GameCenter_Leaderboard_PlayerScope](Constants#gamecenter_leaderboard_playerscope)|The player scope that was loaded.|
|leaderboard_title|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The title of the leaderboard.|
|leaderboard_group|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|leaderboard_type|[GameCenter_Leaderboard_Type](Constants#gamecenter_leaderboard_type)|The type of leaderboard.|
|leaderboard_start_date|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The start date of the leaderboard.|
|leaderboard_next_start_date|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The next start date of the leaderboard.|
|leaderboard_duration|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The duration of the leaderboard.|
|success|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the **error_\*** are only present if **success** is `false` (async response will not have any other members in that case)|
|error_code|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code returned, in case of an error.|
|error_message|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message, in case of an error.|
|total_players_count|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of players in the leaderboard.|
|local_context|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_date|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_rank|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_score|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_formatted_score|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_info|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|entries|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|for the following **X** will take values from **0** to **entries-1**|
|entry_context_X|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The context for the X'th entry.|
|entry_date_X|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The date of the X'th entry.|
|entry_rank_X|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank of the X'th entry.|
|entry_score_X|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The score for the X'th entry.|
|entry_formatted_score_X|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|entry_info_X|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The info for the X'th entry.|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Leaderboard_Submit

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Leaderboard_Submit"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_Report

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Achievement_Report"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|achievement_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique name of the achievement.|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_ResetAll

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Achievement_ResetAll"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_Achievement_Load

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Achievement_Load"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|data|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A **JSON formatted string** containing an array of [AchievementJSON](JSON_Structs#achievementjson) information (can be parsed into a struct using [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm))|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Fetch

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_Fetch"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|slots|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A **JSON formatted string** with an **array** of [SlotJSON](JSON_Structs#slotjson) (can be parsed into a struct using [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm))|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Save

|Key|Type|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_Save"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|name|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the unique identifier of the save game slot.|
|slot|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A **JSON formatted string** following the [SlotJSON](JSON_Structs#slotjson) structure. (can be parsed into a struct using [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm))|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_Delete

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_Delete"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_GetData

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_GetData"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|data|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The data stored inside the save slot.|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_HasConflict

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_HasConflict"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|conflictIndex|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique identification index of the conflict.|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_DidModify

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_DidModify"|
|player|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A **JSON formatted string** following the [PlayerJSON](JSON_Structs#playerjson) structure. (can be parsed into a struct using [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm))|
|slot|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A **JSON formatted string** following the [SlotJSON](JSON_Structs#slotjson) structure. (can be parsed into a struct using [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm))|

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GameCenter_SavedGames_ResolveConflict

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_ResolveConflict"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|conflictIndex|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique identification index of the resolved conflict.|
