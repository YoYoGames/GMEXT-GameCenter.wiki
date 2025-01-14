<a id="top"></a>

# **Achievement**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GameCenter_Achievement_Report](achievement#gamecenter_achievement_report)
* [GameCenter_Achievement_ResetAll](achievement#gamecenter_achievement_resetall)
* [GameCenter_Achievement_Load](achievement#gamecenter_achievement_load)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [PlayerJSON](achievement#playerjson)
* [AchievementJSON](achievement#achievementjson)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_Achievement_Report

This function requests the Apple GameCenter API to update the completion percentage of the given achievement. The function will not return any value but it will create a request that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback upon completion.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_Achievement_Report(identifier, percent, showcompletionbanner)
> ```

|Argument|Type|Description|
|----|----|----|
|identifier|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier for the achievement.|
|percent|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new completion percentage.|
|showcompletionbanner|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to show the completion banner.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Achievement_Report"|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique name of the achievement.|

<br>

**Example:**

```gml
GameCenter_Achievement_Report("YYAchievement2", 100, true);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_Achievement_ResetAll

This function resets all previously earned/reported achievements. This function is for debug purposes only and should not be used in production, unless specifically required.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_Achievement_ResetAll()
> ```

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Achievement_ResetAll"|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

<br>

**Example:**

```gml
GameCenter_Achievement_ResetAll();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_Achievement_Load

This function will load data from all the achievements the player has progressed on.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_Achievement_Load()
> ```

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Achievement_Load"|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|
|A|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|**JSON formatted string** containing an array of [AchievementJSON](achievement#achievementjson) information (can be parsed into a struct using [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm))|

<br>

**Example:**

```gml
GameCenter_Achievement_Load();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayerJSON

This struct is referenced by the following structs:

* [AchievementJSON](achievement#achievementjson)

<br>

|Member|Type|Description|
|----|----|----|
|alias|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string the player chooses to identify themself to other players.|
|displayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string to display for the player.|
|playerID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique identifier for a player of the game.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AchievementJSON

<br>

|Member|Type|Description|
|----|----|----|
|identifier|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string that identifies the current achievement.|
|percentComplete|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The complete percentage of the achievement.|
|isComplete|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the achievement was completed.|
|showsCompletionBanner|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the achievement shows a completion banner.|
|player|[PlayerJSON](achievement#playerjson)|A struct containing info on a player|
|lastReportedDate|[Date](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Maths_And_Numbers/Date_And_Time/date_current_datetime.htm)|A GameMaker compliant date from when the last report occurred.|

<br>