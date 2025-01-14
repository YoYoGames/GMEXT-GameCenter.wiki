<a id="top"></a>

# **PresentView**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GameCenter_PresentView_Default](presentview#gamecenter_presentview_default)
* [GameCenter_PresentView_Achievements](presentview#gamecenter_presentview_achievements)
* [GameCenter_PresentView_Achievement](presentview#gamecenter_presentview_achievement)
* [GameCenter_PresentView_Leaderboards](presentview#gamecenter_presentview_leaderboards)
* [GameCenter_PresentView_Leaderboard](presentview#gamecenter_presentview_leaderboard)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_PresentView_Default

This function displays the general Apple GameCenter overlay screen with information on achievements and leaderboards. This overlay will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_PresentView_Default()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GameCenter_PresentView_DidFinish"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

<br>

**Example:**

```gml
GameCenter_PresentView_Default();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_PresentView_Achievements

This function displays the Apple GameCenter achievement overlay screen with all your achievement information. This overlay will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_PresentView_Achievements()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GameCenter_PresentView_DidFinish"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

<br>

**Example:**

```gml
GameCenter_PresentView_Achievements();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_PresentView_Achievement

This function displays the Apple GameCenter achievement overlay screen with the information of the specified achievement. This overlay will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_PresentView_Achievement(achievement_id)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique achievement identification string.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_PresentView_DidFinish"|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

<br>

**Example:**

```gml
GameCenter_PresentView_Achievement(achievement_id);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_PresentView_Leaderboards

This function displays the Apple GameCenter achievement overlay screen with all your leaderboards information. This overlay will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_PresentView_Leaderboards()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_PresentView_DidFinish"|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

<br>

**Example:**

```gml
GameCenter_PresentView_Leaderboards();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_PresentView_Leaderboard

This function displays the Apple GameCenter leaderboard overlay screen with the information of a specific leaderboard. This overlay will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when closed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_PresentView_Leaderboard(id, timescope, playerscope)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique leaderboard identification string.|
|timescope|[GameCenter_Leaderboard_TimeScope](leaderboard#gamecenter_leaderboard_timescope)|The time scope to be displayed.|
|playerscope|[GameCenter_Leaderboard_PlayerScope](leaderboard#gamecenter_leaderboard_playerscope)|The player scope to be displayed.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_PresentView_DidFinish"|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

<br>

**Example:**

```gml
GameCenter_PresentView_Leaderboard("YYLeaderboard1", GameCenter_Leaderboard_TimeScope_AllTime, GameCenter_Leaderboard_PlayerScope_Global);
```

<br>

<br>