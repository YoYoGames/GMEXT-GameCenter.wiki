<a id="top"></a>

# **Saved Games**



## Functions

The following functions are provided for working with saved games:

* [gamecenter_saved_games_callback_subscribe](savedgames#gamecenter_saved_games_callback_subscribe)
* [gamecenter_saved_games_fetch](savedgames#gamecenter_saved_games_fetch)
* [gamecenter_saved_games_save](savedgames#gamecenter_saved_games_save)
* [gamecenter_saved_games_delete](savedgames#gamecenter_saved_games_delete)
* [gamecenter_saved_games_data_request](savedgames#gamecenter_saved_games_data_request)
* [gamecenter_saved_games_data_fetch](savedgames#gamecenter_saved_games_data_fetch)
* [gamecenter_saved_games_data_release](savedgames#gamecenter_saved_games_data_release)
* [gamecenter_saved_games_resolve_conflict](savedgames#gamecenter_saved_games_resolve_conflict)

## Structs

The following structs are used by the saved games functions:

* [GameCenterSavedGame](savedgames#gamecentersavedgame)
* [GameCenterSavedGamesFetchResult](savedgames#gamecentersavedgamesfetchresult)
* [GameCenterSavedGamesSaveResult](savedgames#gamecentersavedgamessaveresult)
* [GameCenterSavedGamesDeleteResult](savedgames#gamecentersavedgamesdeleteresult)
* [GameCenterSavedGamesDataResult](savedgames#gamecentersavedgamesdataresult)
* [GameCenterSavedGamesResolveResult](savedgames#gamecentersavedgamesresolveresult)
* [GameCenterSavedGamesEvent](savedgames#gamecentersavedgamesevent)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_saved_games_callback_subscribe

This function registers a listener for saved-games events. Unlike the other saved-games functions, the callback registered here is not tied to a single call: it fires whenever GameKit reports that a saved game was modified on another device or that a save conflict exists.

> [!NOTE]
>
>  Saved games are an **Apple-only** feature (iOS and macOS) and are stored in the player's iCloud account.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_saved_games_callback_subscribe(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call whenever a saved-games event occurs|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered whenever a saved-games event is reported by GameKit.

|Key|Type|Description|
|----|----|----|
|result|[GameCenterSavedGamesEvent](savedgames#gamecentersavedgamesevent)|A [GameCenterSavedGamesEvent](savedgames#gamecentersavedgamesevent) struct describing the event|

<br>

**Example:**

```gml
gamecenter_saved_games_callback_subscribe(function(_result) {
    if (_result.type == "modified") {
        show_debug_message($"Saved game modified: {_result.slot.name}");
    } else if (_result.type == "conflict") {
        show_debug_message($"Conflict for id: {_result.conflict_id}");
    }
});
```
This code registers a saved-games event listener that reacts to modification and conflict events.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_saved_games_fetch

This function fetches the list of saved games stored in the player's iCloud account. The result is delivered to the callback.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_saved_games_fetch(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call with the result of the operation|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the fetch operation completes.

|Key|Type|Description|
|----|----|----|
|result|[GameCenterSavedGamesFetchResult](savedgames#gamecentersavedgamesfetchresult)|A [GameCenterSavedGamesFetchResult](savedgames#gamecentersavedgamesfetchresult) struct containing the fetched saved games|

<br>

**Example:**

```gml
gamecenter_saved_games_fetch(function(_result) {
    if (_result.success) {
        for (var _i = 0; _i < array_length(_result.slots); _i++) {
            show_debug_message(_result.slots[_i].name);
        }
    }
});
```
This code fetches all saved games and outputs their names in debug messages.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_saved_games_save

This function saves data to a saved game with the given name. If a slot with `name` already exists it is overwritten, otherwise a new one is created. The result is delivered to the callback.

> [!NOTE]
>
>  `data` is a [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm), so any binary payload is supported (not just UTF-8 text).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_saved_games_save(name, data, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the saved game to write|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) holding the bytes to store in the saved game|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call with the result of the operation|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the save operation completes.

|Key|Type|Description|
|----|----|----|
|result|[GameCenterSavedGamesSaveResult](savedgames#gamecentersavedgamessaveresult)|A [GameCenterSavedGamesSaveResult](savedgames#gamecentersavedgamessaveresult) struct describing the saved slot|

<br>

**Example:**

```gml
var _dataJSON = json_stringify(["level=5", "gold=100"]);
var _buff = buffer_create(string_byte_length(_dataJSON) + 1, buffer_fixed, 1);
buffer_write(_buff, buffer_string, _dataJSON);

gamecenter_saved_games_save("slot1", _buff, function(_result) {
    if (_result.success) {
        show_debug_message($"Saved: {_result.name}");
    }
});

buffer_delete(_buff);
```
This code writes a JSON string into a buffer and saves it to a saved game named "slot1".

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_saved_games_delete

This function deletes the saved game with the given name. The result is delivered to the callback.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_saved_games_delete(name, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the saved game to delete|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call with the result of the operation|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the delete operation completes.

|Key|Type|Description|
|----|----|----|
|result|[GameCenterSavedGamesDeleteResult](savedgames#gamecentersavedgamesdeleteresult)|A [GameCenterSavedGamesDeleteResult](savedgames#gamecentersavedgamesdeleteresult) struct describing the deleted saved game|

<br>

**Example:**

```gml
gamecenter_saved_games_delete("slot1", function(_result) {
    if (_result.success) {
        show_debug_message($"Deleted: {_result.name}");
    }
});
```
This code deletes the saved game named "slot1".

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_saved_games_data_request

This function starts retrieving the data stored in the saved game with the given name. The result delivered to the callback carries **metadata only** (`handle_id` and `required_size`) — the native side holds the fetched bytes until you call [gamecenter_saved_games_data_fetch](savedgames#gamecenter_saved_games_data_fetch) with a correctly-sized buffer to copy them out.

When several saves share the same name (an unresolved conflict), the most-recently-modified one is returned.

> [!IMPORTANT]
>
>  A successful result holds the data on the native side until you call [gamecenter_saved_games_data_fetch](savedgames#gamecenter_saved_games_data_fetch). If you decide not to fetch it (e.g. you no longer need the slot), call [gamecenter_saved_games_data_release](savedgames#gamecenter_saved_games_data_release) with the same `handle_id` to free it — otherwise it is held for the rest of the process lifetime.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_saved_games_data_request(name, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the saved game to read|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call with the result of the operation|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered once the saved game's metadata is available.

|Key|Type|Description|
|----|----|----|
|result|[GameCenterSavedGamesDataResult](savedgames#gamecentersavedgamesdataresult)|A [GameCenterSavedGamesDataResult](savedgames#gamecentersavedgamesdataresult) struct containing the `handle_id`/`required_size` needed to fetch the data|

<br>

**Example:**

```gml
gamecenter_saved_games_data_request("slot1", function(_result) {
    if (!_result.success) return;

    var _buff = buffer_create(_result.required_size, buffer_fixed, 1);
    if (!gamecenter_saved_games_data_fetch(_result.handle_id, _buff)) {
        gamecenter_saved_games_data_release(_result.handle_id);
        buffer_delete(_buff);
        return;
    }

    buffer_seek(_buff, buffer_seek_start, 0);
    var _dataJSON = buffer_read(_buff, buffer_string);
    buffer_delete(_buff);

    show_debug_message($"Data: {_dataJSON}");
});
```
This code requests the data for "slot1", then fetches it into a correctly-sized buffer once the metadata arrives.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_saved_games_data_fetch

This function copies the data held by a prior [gamecenter_saved_games_data_request](savedgames#gamecenter_saved_games_data_request) call into `data`, a caller-provided [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm). This is a synchronous call — no callback is involved.

> [!NOTE]
>
>  Size `data` to at least the `required_size` reported by [gamecenter_saved_games_data_request](savedgames#gamecenter_saved_games_data_request)'s result. If `data` is too small the function returns `false` and the native-side hold is kept, so you can retry with a bigger buffer using the same `handle_id`. A successful fetch consumes the handle — it becomes invalid afterwards.

<br>

**Syntax:**

> ```gml
> gamecenter_saved_games_data_fetch(handle_id, data)
> ```

|Argument|Type|Description|
|----|----|----|
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle id from a [GameCenterSavedGamesDataResult](savedgames#gamecentersavedgamesdataresult)|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|A [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) sized to at least `required_size`, to receive the saved game's bytes|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether the data was copied into `data` successfully

<br>

**Example:**

```gml
var _buff = buffer_create(_result.required_size, buffer_fixed, 1);
if (gamecenter_saved_games_data_fetch(_result.handle_id, _buff)) {
    // Use the data in _buff
}
buffer_delete(_buff);
```
This code fetches a saved game's data into a buffer sized from a previous [gamecenter_saved_games_data_request](savedgames#gamecenter_saved_games_data_request) result.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_saved_games_data_release

This function releases the native-side hold on a saved game's data started by [gamecenter_saved_games_data_request](savedgames#gamecenter_saved_games_data_request), without fetching it. Call this if a `handle_id` from a successful result is never going to be passed to [gamecenter_saved_games_data_fetch](savedgames#gamecenter_saved_games_data_fetch) (for example, you decided you no longer need that slot's data), so the extension does not keep the bytes in memory indefinitely.

> [!NOTE]
>
>  This is a no-op error, not a crash, if `handle_id` is invalid or was already consumed (by a successful fetch, or a previous release) — it simply returns `false`.

<br>

**Syntax:**

> ```gml
> gamecenter_saved_games_data_release(handle_id)
> ```

|Argument|Type|Description|
|----|----|----|
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle id from a [GameCenterSavedGamesDataResult](savedgames#gamecentersavedgamesdataresult)|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether a held data entry for `handle_id` was found and released

<br>

**Example:**

```gml
gamecenter_saved_games_data_request("slot1", function(_result) {
    if (!_result.success) return;

    if (!shouldLoadThisSlot(_result)) {
        gamecenter_saved_games_data_release(_result.handle_id);
        return;
    }

    // ... fetch and use the data
});
```
This code releases the held data for a saved game without fetching it, based on some condition.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# gamecenter_saved_games_resolve_conflict

This function resolves a saved game conflict. Pass the `conflict_id` from a "conflict" [GameCenterSavedGamesEvent](savedgames#gamecentersavedgamesevent) and the `data` you want to keep for that save name. The result is delivered to the callback.

> [!NOTE]
>
>  `data` is a [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm), so any binary payload is supported (not just UTF-8 text).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> gamecenter_saved_games_resolve_conflict(conflict_id, data, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|conflict_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The conflict id taken from a "conflict" saved-games event|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) holding the bytes to keep as the resolved saved game|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call with the result of the operation|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the conflict has been resolved.

|Key|Type|Description|
|----|----|----|
|result|[GameCenterSavedGamesResolveResult](savedgames#gamecentersavedgamesresolveresult)|A [GameCenterSavedGamesResolveResult](savedgames#gamecentersavedgamesresolveresult) struct describing the resolved saved games|

<br>

**Example:**

```gml
var _dataJSON = "level=5,gold=100";
var _buff = buffer_create(string_byte_length(_dataJSON) + 1, buffer_fixed, 1);
buffer_write(_buff, buffer_string, _dataJSON);

gamecenter_saved_games_resolve_conflict(_conflict_id, _buff, function(_result) {
    if (_result.success) {
        show_debug_message($"Resolved conflict: {_result.conflict_id}");
    }
});

buffer_delete(_buff);
```
This code resolves a save conflict, keeping the supplied data for the conflicting save name.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterSavedGame

This struct represents a single saved game slot stored in the player's iCloud account.

This struct is referenced by the following structs:

* [GameCenterSavedGamesFetchResult](savedgames#gamecentersavedgamesfetchresult)
* [GameCenterSavedGamesSaveResult](savedgames#gamecentersavedgamessaveresult)
* [GameCenterSavedGamesResolveResult](savedgames#gamecentersavedgamesresolveresult)
* [GameCenterSavedGamesEvent](savedgames#gamecentersavedgamesevent)

<br>

|Member|Type|Description|
|----|----|----|
|device_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the device on which the saved game was created or last modified|
|modification_date|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The date the saved game was last modified, as a GameMaker datetime|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the saved game|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterSavedGamesDeleteResult

This struct is passed to the callback of [gamecenter_saved_games_delete](savedgames#gamecenter_saved_games_delete).

This struct is referenced by the following functions:

* [gamecenter_saved_games_delete](savedgames#gamecenter_saved_games_delete)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the operation succeeded|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code (only meaningful when `success` is `false`)|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable error description (only meaningful when `success` is `false`)|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the saved game that was deleted|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterSavedGamesDataResult

This struct is passed to the callback of [gamecenter_saved_games_data_request](savedgames#gamecenter_saved_games_data_request). It carries metadata only — pass `handle_id` to [gamecenter_saved_games_data_fetch](savedgames#gamecenter_saved_games_data_fetch) (or [gamecenter_saved_games_data_release](savedgames#gamecenter_saved_games_data_release)) to obtain (or discard) the actual bytes.

This struct is referenced by the following functions:

* [gamecenter_saved_games_data_request](savedgames#gamecenter_saved_games_data_request)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the operation succeeded|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code (only meaningful when `success` is `false`)|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable error description (only meaningful when `success` is `false`)|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the saved game that was read|
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle id identifying the held data, to pass to [gamecenter_saved_games_data_fetch](savedgames#gamecenter_saved_games_data_fetch) or [gamecenter_saved_games_data_release](savedgames#gamecenter_saved_games_data_release) (only meaningful when `success` is `true`)|
|required_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size, in bytes, the buffer passed to [gamecenter_saved_games_data_fetch](savedgames#gamecenter_saved_games_data_fetch) must be at least (only meaningful when `success` is `true`)|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterSavedGamesFetchResult

This struct is passed to the callback of [gamecenter_saved_games_fetch](savedgames#gamecenter_saved_games_fetch).

This struct is referenced by the following functions:

* [gamecenter_saved_games_fetch](savedgames#gamecenter_saved_games_fetch)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the operation succeeded|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code (only meaningful when `success` is `false`)|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable error description (only meaningful when `success` is `false`)|
|slots|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GameCenterSavedGame](savedgames#gamecentersavedgame)|An array of [GameCenterSavedGame](savedgames#gamecentersavedgame) structs, one per fetched saved game|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterSavedGamesSaveResult

This struct is passed to the callback of [gamecenter_saved_games_save](savedgames#gamecenter_saved_games_save).

This struct is referenced by the following functions:

* [gamecenter_saved_games_save](savedgames#gamecenter_saved_games_save)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the operation succeeded|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code (only meaningful when `success` is `false`)|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable error description (only meaningful when `success` is `false`)|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the saved game that was written|
|slot|[GameCenterSavedGame](savedgames#gamecentersavedgame)|The [GameCenterSavedGame](savedgames#gamecentersavedgame) struct describing the written saved game|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterSavedGamesResolveResult

This struct is passed to the callback of [gamecenter_saved_games_resolve_conflict](savedgames#gamecenter_saved_games_resolve_conflict).

This struct is referenced by the following functions:

* [gamecenter_saved_games_resolve_conflict](savedgames#gamecenter_saved_games_resolve_conflict)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the operation succeeded|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The error code (only meaningful when `success` is `false`)|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable error description (only meaningful when `success` is `false`)|
|conflict_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The conflict id that was resolved (echoed from the request)|
|slots|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GameCenterSavedGame](savedgames#gamecentersavedgame)|An array of [GameCenterSavedGame](savedgames#gamecentersavedgame) structs describing the resolved saved games|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenterSavedGamesEvent

This struct is passed to the callback registered with [gamecenter_saved_games_callback_subscribe](savedgames#gamecenter_saved_games_callback_subscribe). The `type` field determines which other fields are set.

When `type` is `"modified"`, the `player` and `slot` fields are set (a saved game was changed on another device).

When `type` is `"conflict"`, the `conflict_id`, `player` and `slots` fields are set.

> [!NOTE]
>
>  GameKit can report conflicts for several filenames at once; this extension emits one "conflict" event (with its own `conflict_id`) per filename, so each `conflict_id` corresponds to a single save name.

This struct is referenced by the following functions:

* [gamecenter_saved_games_callback_subscribe](savedgames#gamecenter_saved_games_callback_subscribe)

<br>

|Member|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The event type, either `"conflict"` or `"modified"`|
|conflict_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The conflict id (set when `type` is `"conflict"`), to be passed to [gamecenter_saved_games_resolve_conflict](savedgames#gamecenter_saved_games_resolve_conflict)|
|player|[GameCenterPlayer](localplayer#gamecenterplayer)|The [GameCenterPlayer](localplayer#gamecenterplayer) associated with the event|
|slot|[GameCenterSavedGame](savedgames#gamecentersavedgame)|The [GameCenterSavedGame](savedgames#gamecentersavedgame) that was modified (set when `type` is `"modified"`)|
|slots|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GameCenterSavedGame](savedgames#gamecentersavedgame)|An array of conflicting [GameCenterSavedGame](savedgames#gamecentersavedgame) structs (set when `type` is `"conflict"`)|

<br>


---
