<a id="top"></a>

# **LocalPlayer**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GameCenter_LocalPlayer_Authenticate](localplayer#gamecenter_localplayer_authenticate)
* [GameCenter_LocalPlayer_IsAuthenticated](localplayer#gamecenter_localplayer_isauthenticated)
* [GameCenter_LocalPlayer_IsUnderage](localplayer#gamecenter_localplayer_isunderage)
* [GameCenter_LocalPlayer_GetInfo](localplayer#gamecenter_localplayer_getinfo)
* [GameCenter_LocalPlayer_IsMultiplayerGamingRestricted](localplayer#gamecenter_localplayer_ismultiplayergamingrestricted)
* [GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted](localplayer#gamecenter_localplayer_ispersonalizedcommunicationrestricted)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_LocalPlayer_Authenticate

This function requests the API for user authentication with GameCenter credentials. When using the Apple GameCenter extension you need to call this function before using any other functions. The function will not return any value but it will create a request that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback upon completion.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_LocalPlayer_Authenticate()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"GameCenter_Authenticate"|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task succeeded.|

<br>

**Example:**

```gml
GameCenter_LocalPlayer_Authenticate();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_LocalPlayer_IsAuthenticated

This function checks if the currently logged in user is authenticated or not.

<br>

**Syntax:**

> ```gml
> GameCenter_LocalPlayer_IsAuthenticated()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether or not authentication succeeded.

<br>

**Example:**

```gml
var _auth = GameCenter_LocalPlayer_IsAuthenticated();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_LocalPlayer_IsUnderage

This function checks if the currently logged in user is underage or not.

<br>

**Syntax:**

> ```gml
> GameCenter_LocalPlayer_IsUnderage()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether or not the current player is underaged.

<br>

**Example:**

```gml
var _underage = GameCenter_LocalPlayer_IsUnderage();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_LocalPlayer_GetInfo

This function queries the Apple GameCenter server for information on the current player. The function will return a JSON formatted string that can be parsed into a struct using [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).

<br>

**Syntax:**

> ```gml
> GameCenter_LocalPlayer_GetInfo()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

A **JSON formatted string** containing player information.

<br>

**Example:**

```gml
var _json = GameCenter_LocalPlayer_GetInfo();
var _player_info = json_parse(_json);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_LocalPlayer_IsMultiplayerGamingRestricted

This function returns whether multiplayer gaming is restricted or not.

<br>

**Syntax:**

> ```gml
> GameCenter_LocalPlayer_IsMultiplayerGamingRestricted()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether multiplayer gaming is restricted or not.

<br>

**Example:**

```gml
var _multiplayer_restricted = GameCenter_LocalPlayer_IsMultiplayerGamingRestricted();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted

A value that indicates whether the player can use personalized communication on the device.

See: [personalizedCommunicationRestricted](https://developer.apple.com/documentation/gamekit/gklocalplayer/3547278-personalizedcommunicationrestric)

<br>

**Syntax:**

> ```gml
> GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether personalized communication is restricted or not.

<br>

**Example:**

```gml
GameCenter_LocalPlayer_IsPersonalizedCommunicationRestricted();
```

<br>

<br>