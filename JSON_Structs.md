# JSON Structs

## PlayerJSON

|Key|Datatype|Description|
|---|---|---|
|alias|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string the player chooses to identify themself to other players.|
|displayName|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string to display for the player.|
|playerID|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique identifier for a player of the game.|

## AchievementJSON

|Key|Datatype|Description|
|---|---|---|
|identifier|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string that identifies the current achievement.|
|percentComplete|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The complete percentage of the achievement.|
|isComplete|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the achievement was completed.|
|showsCompletionBanner|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the achievement shows a completion banner.|
|player|[`PlayerJSON`](#playerjson)|A struct containing info on a player|.
|lastReportedDate|[`Date`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Maths_And_Numbers/Date_And_Time/Date_And_Time.htm)|A GameMaker compliant date from when the last report occurred.|

## SlotJSON

|Key|Datatype|Description|
|---|---|---|
|playerID|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique identifier for a player of the game.|
|deviceName|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the device that the player used to save the game.|
|modificationDate|[`Date`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Maths_And_Numbers/Date_And_Time/Date_And_Time.htm)|The date when you saved the game data or modified it.|
|name|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the saved game.|