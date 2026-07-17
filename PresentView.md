<a id="top"></a>

# **Present View**

This module provides functions to present the native Game Center detail view for a specific achievement or leaderboard, identified by ID. This is an Apple-only extension, supported on **iOS** and **macOS**.

You subscribe to the dismissal callback once with [gamecenter_view_callback_subscribe](presentview#gamecenter_view_callback_subscribe), then call [gamecenter_present_view_achievement](presentview#gamecenter_present_view_achievement) or [gamecenter_present_view_leaderboard](presentview#gamecenter_present_view_leaderboard) to bring up a Game Center detail view for a specific ID.

> [!NOTE]
>
>  The general (non-per-ID) Game Center dashboard/achievements/leaderboards views are presented via [Access Point](accesspoint) instead — see [gamecenter_access_point_present_with_state](accesspoint#gamecenter_access_point_present_with_state).

> [!NOTE]
>
>  These functions require iOS 14 / macOS 11 and rely on a Game Center API Apple deprecated in iOS/macOS 26.0 (`GKGameCenterViewController`) — kept because there is no per-ID replacement on `GKAccessPoint`. On unsupported OS versions the present functions return `false`.

## Functions

The following functions are provided to present Game Center detail views:

* [gamecenter_view_callback_subscribe](presentview#gamecenter_view_callback_subscribe)
* [gamecenter_present_view_achievement](presentview#gamecenter_present_view_achievement)
* [gamecenter_present_view_leaderboard](presentview#gamecenter_present_view_leaderboard)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_view_callback_subscribe

This function registers the callback that is triggered whenever a presented Game Center view is dismissed. The callback is called with no arguments — it is a pure dismissal notification.

You subscribe once (for example at startup) and then call [gamecenter_present_view_achievement](presentview#gamecenter_present_view_achievement) / [gamecenter_present_view_leaderboard](presentview#gamecenter_present_view_leaderboard) to bring up the native Game Center overlay UI for a specific achievement or leaderboard.

> [!NOTE]
>
>  For the general (non-per-ID) Game Center dashboard/achievements/leaderboards views, use [Access Point](accesspoint)'s [gamecenter_access_point_present_with_state](accesspoint#gamecenter_access_point_present_with_state) instead, which takes its own per-call callback and does not use this subscription.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_view_callback_subscribe(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call each time a presented Game Center view is dismissed|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when a presented Game Center view is dismissed. It carries no data, so it is called with no arguments.

<br>

**Example:**

```gml
gamecenter_view_callback_subscribe(function() {
    show_debug_message("Game Center view closed.");
});

gamecenter_present_view_achievement("com.company.game.achievement.first_win");
```
This code subscribes to the Game Center view callback and then presents the detail view for a specific achievement.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_present_view_achievement

This function presents the native Game Center detail view for a single achievement, identified by the given achievement identifier string.

The dismissal is delivered to the callback registered with [gamecenter_view_callback_subscribe](presentview#gamecenter_view_callback_subscribe).

> [!IMPORTANT]
>
>  This function relies on `GKGameCenterViewController`, which Apple deprecated as a whole class in iOS/macOS 26.0. It is kept because `GKAccessPoint` (the non-deprecated replacement used elsewhere in this module) has no equivalent for deep-linking a specific achievement by ID — this is the only way Apple currently documents for that. Revisit if Apple ships a replacement.

<br>

**Syntax:**

> ```gml
> gamecenter_present_view_achievement(achievement_id)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier of the achievement whose detail view should be opened|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Returns `true` if the view was presented, or `false` if it could not be (for example, the OS is too old for the requested view).

<br>

**Example:**

```gml
gamecenter_present_view_achievement("com.company.game.achievement.first_win");
```
This code presents the detail view for the given achievement.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_present_view_leaderboard

This function presents the native Game Center detail view for a single leaderboard, identified by the given leaderboard identifier string, filtered by the given time and player scopes.

The dismissal is delivered to the callback registered with [gamecenter_view_callback_subscribe](presentview#gamecenter_view_callback_subscribe).

> [!IMPORTANT]
>
>  This function relies on `GKGameCenterViewController`, which Apple deprecated as a whole class in iOS/macOS 26.0. It is kept because `GKAccessPoint` (the non-deprecated replacement used elsewhere in this module) has no equivalent for deep-linking a specific leaderboard + time/player scope by ID — this is the only way Apple currently documents for that. Revisit if Apple ships a replacement.

> [!NOTE]
>
>  The [GameCenterLeaderboardTimeScope](leaderboard#gamecenterleaderboardtimescope) and [GameCenterLeaderboardPlayerScope](leaderboard#gamecenterleaderboardplayerscope) enumerations are defined in the Leaderboard module.

<br>

**Syntax:**

> ```gml
> gamecenter_present_view_leaderboard(leaderboard_id, time_scope, player_scope)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier of the leaderboard whose detail view should be opened|
|time_scope|[GameCenterLeaderboardTimeScope](leaderboard#gamecenterleaderboardtimescope)|The time scope to filter the leaderboard by|
|player_scope|[GameCenterLeaderboardPlayerScope](leaderboard#gamecenterleaderboardplayerscope)|The player scope to filter the leaderboard by|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Returns `true` if the view was presented, or `false` if it could not be (for example, the OS is too old for the requested view).

<br>

**Example:**

```gml
gamecenter_present_view_leaderboard("com.company.game.leaderboard.high_scores", GameCenterLeaderboardTimeScope.AllTime, GameCenterLeaderboardPlayerScope.Global);
```
This code presents the detail view for the given leaderboard, showing all-time global scores.

<br>


---
