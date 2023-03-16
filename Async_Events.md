# Async Events

This page lists the different async event "types" that are returned by the extension, and the possible keys that will be present in the [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) ds_map.

## GameCenter_PresentView_DidFinish

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_PresentView_DidFinish"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

## GameCenter_Authenticate

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Authenticate"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

## GameCenter_Leaderboard_Load

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Leaderboard_Load"|
|leaderboard_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the leaderboard|
|id|double||
|time_scope|[GameCenter_Leaderboard_TimeScope](Constants#gamecenter_leaderboard_timescope)|The time scope that was loaded.|
|range_start|double|The range start of ranks to use for getting the scores (1-100).|
|range_end|double|The range end of ranks to use for getting the scores (1-100).|
|player_scope|[GameCenter_Leaderboard_PlayerScope](Constants#gamecenter_leaderboard_playerscope)|The player scope that was loaded.|
|leaderboard_title|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The title of the leaderboard.|
|leaderboard_group|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|leaderboard_type|[GameCenter_Leaderboard_Type](Constants.md#gamecenter_leaderboard_type)|The type of leaderboard.|
|leaderboard_start_date|double|The start date of the leaderboard.|
|leaderboard_next_start_date|double|The next start date of the leaderboard.|
|leaderboard_duration|double|The duration of the leaderboard.|
|success|double|the **error_\*** are only present if **success** is `false` (async response will not have any other members in that case)|
|error_code|double|The error code returned, in case of an error.|
|error_message|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message, in case of an error.|
|total_players_count|double|The total number of players in the leaderboard.|
|local_context|double||
|local_date|double||
|local_rank|double||
|local_score|double||
|local_formatted_score|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_info|string||
|entries|double|for the following **X** will take values from **0** to **entries-1**|
|entry_context_X|double||
|entry_date_X|double|The date of the X'th entry.|
|entry_rank_X|double|The rank of the X'th entry.|
|entry_score_X|double|The score for the X'th entry.|
|entry_formatted_score_X|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|entry_info_X|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

## GameCenter_Leaderboard_Submit

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Leaderboard_Submit"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

## GameCenter_Achievement_Report

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Achievement_Report"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|achievement_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique name of the achievement.|

## GameCenter_Achievement_ResetAll

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Achievement_ResetAll"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

## GameCenter_Achievement_Load

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Achievement_Load"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|data|Array.[AchievementJSON](JSON_Structs#achievementjson)|A **JSON formatted string** containing an array of [AchievementJSON](JSON_Structs#achievementjson) information (can be parsed into a struct using [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm))|

## GameCenter_SavedGames_Fetch

|Key|Datatype|Description|
|---|---|---|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|slots|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|**JSON formatted** string with an **array** of [SlotJSON](JSON_Structs#slotjson)|

## GameCenter_SavedGames_Save

|Key|Type|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_Save"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|name|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the unique identifier of the save game slot.|
|slot|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|**JSON formatted** string following the [SlotJSON](JSON_Structs.md#slotjson) structure.|

## GameCenter_SavedGames_Delete

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_Delete"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

## GameCenter_SavedGames_GetData

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_GetData"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|data|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The data stored inside the save slot.|

## GameCenter_SavedGames_ResolveConflict

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_SavedGames_ResolveConflict"|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|conflict_ind|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique identification index of the resolved conflict.|
