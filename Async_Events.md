# Async Events

## GameCenter_PresentView_DidFinish

|Key|Datatype|Description|
|---|---|---|

## GameCenter_Authenticate

|Key|Datatype|Description|
|---|---|---|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

## GameCenter_Leaderboard_Load

|Key|Datatype|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Leaderboard_Load"|
|leaderboard_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the leaderboard|
|id|double||
|time_scope|[GameCenter_Leaderboard_TimeScope](Constants#gamecenter_leaderboard_timescope)||
|range_start|double||
|range_end|double||
|player_scope|[GameCenter_Leaderboard_PlayerScope](Constants#gamecenter_leaderboard_playerscope)||
|leaderboard_title|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|leaderboard_group|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|leaderboard_type|[GameCenter_Leaderboard_Type](Constants.md#gamecenter_leaderboard_type)||
|leaderboard_start_date|double||
|leaderboard_next_start_date|double||
|leaderboard_duration|double||
|success|double|the **error_\*** are only present if **success** is `false` (async response will not have any other members in that case)|
|error_code|double||
|error_message|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|total_players_count|double||
|local_context|double||
|local_date|double||
|local_rank|double||
|local_score|double||
|local_formatted_score|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_info|string||
|entries|double|for the following **X** will take values from **0** to **entries-1**|
|entry_context_X|double||
|entry_date_X|double||
|entry_rank_X|double||
|entry_score_X|double||
|entry_formatted_score_X|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|entry_info_X|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

## GameCenter_Achievements_Report

|Key|Datatype|Description|
|---|---|---|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|achievement_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique name of the achievement.|

## GameCenter_Achievements_ResetAll

|Key|Datatype|Description|
|---|---|---|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

## GameCenter_Achievements_Load

|Key|Datatype|Description|
|---|---|---|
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
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|name|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the unique identifier of the save game slot.|
|slot|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|**JSON formatted** string following the [SlotJSON](JSON_Structs.md#slotjson) structure.|

## GameCenter_SavedGames_Delete

|Key|Datatype|Description|
|---|---|---|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

## GameCenter_SavedGames_GetData

|Key|Datatype|Description|
|---|---|---|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|data|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The data stored inside the save slot.|

## GameCenter_SavedGames_ResolveConflict

|Key|Datatype|Description|
|---|---|---|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|conflict_ind|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique identification index of the resolved conflict.|

