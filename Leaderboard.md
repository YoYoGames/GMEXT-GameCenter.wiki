<a id="top"></a>

# **Leaderboard**



## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [gamecenter_leaderboard_submit](leaderboard#gamecenter_leaderboard_submit)
* [gamecenter_leaderboard_load](leaderboard#gamecenter_leaderboard_load)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [GameCenterLeaderboardEntry](leaderboard#gamecenterleaderboardentry)
* [GameCenterLeaderboardSubmitResult](leaderboard#gamecenterleaderboardsubmitresult)
* [GameCenterLeaderboardLoadResult](leaderboard#gamecenterleaderboardloadresult)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [GameCenterLeaderboardTimeScope](leaderboard#gamecenterleaderboardtimescope)
* [GameCenterLeaderboardPlayerScope](leaderboard#gamecenterleaderboardplayerscope)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_leaderboard_submit

This function submits a score to a Game Center leaderboard. This is an Apple-only feature (iOS and macOS).

Both `score` and `context` are integers.

> [!NOTE]
>
>  GameKit leaderboard scores are integer-only; a fractional `score` or `context` is truncated. For decimal scores configure a formatter in App Store Connect and submit a scaled integer (e.g. score*100).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_leaderboard_submit(leaderboard_id, score, context, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The leaderboard's ID as configured in App Store Connect|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score to submit (integer)|
|context|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An integer value of your choice stored alongside the score|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call when the submission completes|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the score submission has completed.

|Key|Type|Description|
|----|----|----|
|result|[GameCenterLeaderboardSubmitResult](leaderboard#gamecenterleaderboardsubmitresult)|The struct containing the result of the submission|

<br>

**Example:**

```gml
gamecenter_leaderboard_submit("my_leaderboard", 1500, 0, function(_result) {
    if (_result.success) {
        show_debug_message($"Submitted {_result.score} to {_result.leaderboard_id}");
    } else {
        show_debug_message($"Submit failed: {_result.error_message}");
    }
});
```
This code submits a score to a leaderboard and outputs the result in a debug message.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_leaderboard_load

This function loads entries from a Game Center leaderboard. This is an Apple-only feature (iOS and macOS).

Ranks are 1-based. `range_start` is the first rank to fetch (`>= 1`) and `range_count` is how many entries to fetch.

> [!NOTE]
>
>  GameKit limits a single load to 100 entries — `range_count` is capped to 1..100.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_leaderboard_load(leaderboard_id, time_scope, range_start, range_count, player_scope, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The leaderboard's ID as configured in App Store Connect|
|time_scope|[GameCenterLeaderboardTimeScope](leaderboard#gamecenterleaderboardtimescope)|The time scope of the scores to fetch|
|range_start|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The first rank to fetch (`>= 1`)|
|range_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries to fetch (1..100)|
|player_scope|[GameCenterLeaderboardPlayerScope](leaderboard#gamecenterleaderboardplayerscope)|Whose scores to fetch|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call when the load completes|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the leaderboard entries have finished loading.

|Key|Type|Description|
|----|----|----|
|result|[GameCenterLeaderboardLoadResult](leaderboard#gamecenterleaderboardloadresult)|The struct containing the loaded leaderboard data|

<br>

**Example:**

```gml
gamecenter_leaderboard_load("my_leaderboard", GameCenterLeaderboardTimeScope.AllTime, 1, 10, GameCenterLeaderboardPlayerScope.Global, function(_result) {
    if (_result.success) {
        show_debug_message($"Total players: {_result.total_players_count}");
        array_foreach(_result.entries, function(_entry) {
            show_debug_message($"#{_entry.rank}: {_entry.formatted_score} ({_entry.player.display_name})");
        });
    } else {
        show_debug_message($"Load failed: {_result.error_message}");
    }
});
```
This code loads the top 10 all-time global entries from a leaderboard and outputs them in debug messages.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterLeaderboardTimeScope

This enumeration contains the time scopes that can be used when loading a leaderboard.

These constants are referenced by the following functions:

* [gamecenter_present_view_leaderboard](presentview#gamecenter_present_view_leaderboard)
* [gamecenter_leaderboard_load](leaderboard#gamecenter_leaderboard_load)

<br>

|Member|Description|
|----|----|
|`Today`|The leaderboard shows today's scores.|
|`Week`|The leaderboard shows this week's scores.|
|`AllTime`|The leaderboard shows all-time scores.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterLeaderboardPlayerScope

This enumeration contains the player scopes that can be used when loading a leaderboard.

These constants are referenced by the following functions:

* [gamecenter_present_view_leaderboard](presentview#gamecenter_present_view_leaderboard)
* [gamecenter_leaderboard_load](leaderboard#gamecenter_leaderboard_load)

<br>

|Member|Description|
|----|----|
|`Global`|The leaderboard shows scores from all players.|
|`FriendsOnly`|The leaderboard shows scores from the local player's friends only.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterLeaderboardSubmitResult

This struct is passed to the callback of [gamecenter_leaderboard_submit](leaderboard#gamecenter_leaderboard_submit) and contains the result of a score submission.

This struct is referenced by the following functions:

* [gamecenter_leaderboard_submit](leaderboard#gamecenter_leaderboard_submit)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the submission succeeded|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code (only meaningful when `success` is `false`)|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable error message (only meaningful when `success` is `false`)|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the leaderboard the score was submitted to|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score that was submitted|
|context|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The context value that was submitted|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterLeaderboardEntry

This struct represents a single entry (a player's score) on a Game Center leaderboard.

This struct is referenced by the following structs:

* [GameCenterLeaderboardLoadResult](leaderboard#gamecenterleaderboardloadresult)

<br>

|Member|Type|Description|
|----|----|----|
|context|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The integer context value that was submitted alongside the score|
|date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The date and time the score was submitted, as a GameMaker datetime (`-1` if not available)|
|rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The 1-based rank of this entry on the leaderboard|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The raw score value|
|formatted_score|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The score formatted according to the leaderboard's formatter in App Store Connect|
|player|[GameCenterPlayer](localplayer#gamecenterplayer)|The player this entry belongs to (see [GameCenterPlayer](localplayer#gamecenterplayer))|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterLeaderboardLoadResult

This struct is passed to the callback of [gamecenter_leaderboard_load](leaderboard#gamecenter_leaderboard_load) and contains the loaded leaderboard data.

This struct is referenced by the following functions:

* [gamecenter_leaderboard_load](leaderboard#gamecenter_leaderboard_load)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the load succeeded|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code (only meaningful when `success` is `false`)|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable error message (only meaningful when `success` is `false`)|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the leaderboard that was loaded|
|time_scope|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time scope that was requested (see [GameCenterLeaderboardTimeScope](leaderboard#gamecenterleaderboardtimescope))|
|range_start|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The first rank that was requested|
|range_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries that was requested|
|player_scope|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The player scope that was requested (see [GameCenterLeaderboardPlayerScope](leaderboard#gamecenterleaderboardplayerscope))|
|leaderboard_title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display title of the leaderboard|
|leaderboard_group|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The group identifier of the leaderboard|
|leaderboard_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of the leaderboard|
|leaderboard_start_date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The leaderboard's start date as a GameMaker datetime (`-1` if not available)|
|leaderboard_next_start_date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The leaderboard's next start date as a GameMaker datetime (`-1` if not available)|
|leaderboard_duration|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The leaderboard's duration|
|total_players_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the whole leaderboard pool matching the scopes (NOT the number of entries returned)|
|local_entry|[GameCenterLeaderboardEntry](leaderboard#gamecenterleaderboardentry)|The local player's own entry (a `rank` of `-1` means the player has no entry in range)|
|entries|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GameCenterLeaderboardEntry](leaderboard#gamecenterleaderboardentry)|The array of fetched leaderboard entries|

<br>


---
