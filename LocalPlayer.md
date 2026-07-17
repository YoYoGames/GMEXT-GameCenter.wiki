<a id="top"></a>

# **Local Player**

This module provides functions to authenticate and query the local Game Center player.

> [!NOTE]
>
>  Game Center is an **Apple-only** feature, available on **iOS** and **macOS**. You must authenticate the local player using [gamecenter_local_player_authenticate](localplayer#gamecenter_local_player_authenticate) before using any other Game Center feature.

## Functions

The following functions are provided to work with the local player:

* [gamecenter_local_player_authenticate](localplayer#gamecenter_local_player_authenticate)
* [gamecenter_local_player_is_authenticated](localplayer#gamecenter_local_player_is_authenticated)
* [gamecenter_local_player_is_underage](localplayer#gamecenter_local_player_is_underage)
* [gamecenter_local_player_is_multiplayer_gaming_restricted](localplayer#gamecenter_local_player_is_multiplayer_gaming_restricted)
* [gamecenter_local_player_is_personalized_communication_restricted](localplayer#gamecenter_local_player_is_personalized_communication_restricted)
* [gamecenter_local_player_get_info](localplayer#gamecenter_local_player_get_info)

## Structs

The following structs are used by the local player functions:

* [GameCenterPlayer](localplayer#gamecenterplayer)
* [GameCenterAuthResult](localplayer#gamecenterauthresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_local_player_authenticate

This function authenticates the local player with Game Center. You must authenticate the local player before using any other Game Center feature.

The result of the authentication is delivered to the given `callback`, which receives a single [GameCenterAuthResult](localplayer#gamecenterauthresult) struct argument.

> [!NOTE]
>
>  GameKit re-invokes the authentication handler whenever the authentication state changes (for example when the app returns to the foreground, or the player signs out and back in). This means the `callback` is **recurring**: it can fire multiple times across the lifetime of the app, not just once. Do not free any state the callback depends on after its first invocation.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_local_player_authenticate(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call with the authentication result|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered whenever the local player's authentication state changes.

|Key|Type|Description|
|----|----|----|
|result|[GameCenterAuthResult](localplayer#gamecenterauthresult)|A [GameCenterAuthResult](localplayer#gamecenterauthresult) struct describing the result of the authentication|

<br>

**Example:**

```gml
gamecenter_local_player_authenticate(function(_result) {
    if (_result.success) {
        show_debug_message($"Authenticated as {_result.player.display_name}");
    } else {
        show_debug_message($"Authentication failed ({_result.error_code}): {_result.error_message}");
    }
});
```
This code authenticates the local player and outputs a debug message with the result.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_local_player_is_authenticated

This function returns whether the local player is currently authenticated with Game Center.

<br>

**Syntax:**

> ```gml
> gamecenter_local_player_is_authenticated()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (gamecenter_local_player_is_authenticated()) {
    show_debug_message("Player is authenticated.");
}
```
This code checks whether the local player is authenticated.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_local_player_is_underage

This function returns whether the local player is underage.

<br>

**Syntax:**

> ```gml
> gamecenter_local_player_is_underage()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _underage = gamecenter_local_player_is_underage();
```
This code gets whether the local player is underage.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_local_player_is_multiplayer_gaming_restricted

This function returns whether multiplayer gaming is restricted for the local player.

<br>

**Syntax:**

> ```gml
> gamecenter_local_player_is_multiplayer_gaming_restricted()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _restricted = gamecenter_local_player_is_multiplayer_gaming_restricted();
```
This code gets whether multiplayer gaming is restricted for the local player.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_local_player_is_personalized_communication_restricted

This function returns whether personalized communication is restricted for the local player, i.e. whether the player can use personalized communication on the device.

<br>

**Syntax:**

> ```gml
> gamecenter_local_player_is_personalized_communication_restricted()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _restricted = gamecenter_local_player_is_personalized_communication_restricted();
```
This code gets whether personalized communication is restricted for the local player.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_local_player_get_info

This function synchronously returns the local player's information as a [GameCenterPlayer](localplayer#gamecenterplayer) struct.

> [!NOTE]
>
>  The local player must be authenticated (see [gamecenter_local_player_authenticate](localplayer#gamecenter_local_player_authenticate)) before the returned information is valid.

<br>

**Syntax:**

> ```gml
> gamecenter_local_player_get_info()
> ```

<br>

**Returns:**

> [GameCenterPlayer](localplayer#gamecenterplayer)

<br>

**Example:**

```gml
var _player = gamecenter_local_player_get_info();
show_debug_message(_player.display_name);
```
This code gets the local player's information and outputs the display name in a debug message.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterPlayer

This struct contains the information of a Game Center player.

This struct is referenced by the following functions:

* [gamecenter_local_player_get_info](localplayer#gamecenter_local_player_get_info)

This struct is referenced by the following structs:

* [GameCenterAchievement](achievement#gamecenterachievement)
* [GameCenterLeaderboardEntry](leaderboard#gamecenterleaderboardentry)
* [GameCenterAuthResult](localplayer#gamecenterauthresult)
* [GameCenterSavedGamesEvent](savedgames#gamecentersavedgamesevent)

<br>

|Member|Type|Description|
|----|----|----|
|alias|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's alias (nickname)|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's display name|
|player_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's Game Center identifier (legacy)|
|game_player_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's game-scoped Game Center identifier|
|team_player_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's team-scoped Game Center identifier (may be empty on older OS versions)|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterAuthResult

This struct contains the result of a local player authentication attempt (see [gamecenter_local_player_authenticate](localplayer#gamecenter_local_player_authenticate)).

> [!NOTE]
>
>  When `success` is `false`, `error_code` and `error_message` describe the failure and the other fields may be empty.

This struct is referenced by the following functions:

* [gamecenter_local_player_authenticate](localplayer#gamecenter_local_player_authenticate)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the authentication succeeded|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code (valid when `success` is `false`)|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A description of the error (valid when `success` is `false`)|
|authentication_state|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A short string describing the authentication state (e.g. `"authenticated"`, `"presenting_view"`, `"unknown"`)|
|authenticated|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the local player is authenticated|
|player|[GameCenterPlayer](localplayer#gamecenterplayer)|A [GameCenterPlayer](localplayer#gamecenterplayer) struct with the local player's information|

<br>


---
