<a id="top"></a>

# **AccessPoint**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GameCenter_AccessPoint_SetActive](accesspoint#gamecenter_accesspoint_setactive)
* [GameCenter_AccessPoint_GetActive](accesspoint#gamecenter_accesspoint_getactive)
* [GameCenter_AccessPoint_SetLocation](accesspoint#gamecenter_accesspoint_setlocation)
* [GameCenter_AccessPoint_GetLocation](accesspoint#gamecenter_accesspoint_getlocation)
* [GameCenter_AccessPoint_IsPresentingGameCenter](accesspoint#gamecenter_accesspoint_ispresentinggamecenter)
* [GameCenter_AccessPoint_IsVisible](accesspoint#gamecenter_accesspoint_isvisible)
* [GameCenter_AccessPoint_SetShowHighlights](accesspoint#gamecenter_accesspoint_setshowhighlights)
* [GameCenter_AccessPoint_GetShowHighlights](accesspoint#gamecenter_accesspoint_getshowhighlights)
* [GameCenter_AccessPoint_GetCoordinate](accesspoint#gamecenter_accesspoint_getcoordinate)
* [GameCenter_AccessPoint_PresentWithState](accesspoint#gamecenter_accesspoint_presentwithstate)
* [GameCenter_AccessPoint_Present](accesspoint#gamecenter_accesspoint_present)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [GameCenter_AccessPoint_Location](accesspoint#gamecenter_accesspoint_location)
* [GameCenter_AccessPoint_Coordinate](accesspoint#gamecenter_accesspoint_coordinate)
* [GameCenter_AccessPoint_State](accesspoint#gamecenter_accesspoint_state)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_SetActive

Set a boolean value that determines whether to display the access point.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_SetActive(isActive)
> ```

|Argument|Type|Description|
|----|----|----|
|isActive|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the access point should be active.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GameCenter_AccessPoint_SetActive(true);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_GetActive

Get a boolean value that determines whether to display the access point.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_GetActive()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether the access point is active.

<br>

**Example:**

```gml
var _active = GameCenter_AccessPoint_GetActive();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_SetLocation

Set the corner of the screen to display the access point.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_SetLocation(pointlocation)
> ```

|Argument|Type|Description|
|----|----|----|
|pointlocation|[GameCenter_AccessPoint_Location](accesspoint#gamecenter_accesspoint_location)|The corner of the screen to display the access point.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GameCenter_AccessPoint_SetLocation(GameCenter_AccessPoint_Location_BottomLeading);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_GetLocation

Get the corner of the screen to display the access point.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_GetLocation()
> ```

<br>

 <br>

<br>

**Returns:**

> [GameCenter_AccessPoint_Location](accesspoint#gamecenter_accesspoint_location)

<br>

**Example:**

```gml
var _location = GameCenter_AccessPoint_GetLocation();
switch(_location) {
    case GameCenter_AccessPoint_Location_TopLeading:
        break;
    case GameCenter_AccessPoint_Location_TopTrailing:
        break;
    case GameCenter_AccessPoint_Location_BottomLeading:
        break;
    case GameCenter_AccessPoint_Location_BottomTrailing:
        break;
 }
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_IsPresentingGameCenter

A boolean value that indicates whether the game is presenting the Game Center dashboard.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_IsPresentingGameCenter()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _presenting = GameCenter_AccessPoint_IsPresentingGameCenter();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_IsVisible

A boolean value that indicates whether the access point is visible.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_IsVisible()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _visible = GameCenter_AccessPoint_IsVisible();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_SetShowHighlights

Set a boolean value that indicates whether to display highlights for achievements and current ranks for leaderboards.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_SetShowHighlights(show)
> ```

|Argument|Type|Description|
|----|----|----|
|show|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to display highlights for achievements and current ranks for leaderboards.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GameCenter_AccessPoint_SetShowHighlights(true);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_GetShowHighlights

Get a boolean value that indicates whether to display highlights for achievements and current ranks for leaderboards.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_GetShowHighlights()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _highlights = GameCenter_AccessPoint_GetShowHighlights();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_GetCoordinate

Get information on the frame of the access point in screen coordinates.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_GetCoordinate(coordinate)
> ```

|Argument|Type|Description|
|----|----|----|
|coordinate|[GameCenter_AccessPoint_Coordinate](accesspoint#gamecenter_accesspoint_coordinate)|The type of coordinate to get.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The value of the requested coordinate.

<br>

**Example:**

```gml
var _origin = [
    GameCenter_AccessPoint_GetCoordinate(GameCenter_AccessPoint_Coordinate_OriginX),
    GameCenter_AccessPoint_GetCoordinate(GameCenter_AccessPoint_Coordinate_OriginY)
];
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_PresentWithState

This function displays the Game Center dashboard in the specified state.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_PresentWithState(state)
> ```

|Argument|Type|Description|
|----|----|----|
|state|[GameCenter_AccessPoint_State](accesspoint#gamecenter_accesspoint_state)|The state in which to display the dashboard.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GameCenter_AccessPoint_PresentWithState(GameCenter_AccessPoint_State_Achievements);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_Present

This function displays the Game Center dashboard.

<br>

**Syntax:**

> ```gml
> GameCenter_AccessPoint_Present()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GameCenter_AccessPoint_Present();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_Location

Location of the access point

These constants are referenced by the following functions:

* [GameCenter_AccessPoint_SetLocation](accesspoint#gamecenter_accesspoint_setlocation)
* [GameCenter_AccessPoint_GetLocation](accesspoint#gamecenter_accesspoint_getlocation)

<br>

|Member|Description|
|----|----|
|`GameCenter_AccessPoint_Location_TopLeading`|The access point is in the upper-left corner of the screen.|
|`GameCenter_AccessPoint_Location_TopTrailing`|The access point is in the upper-right corner of the screen.|
|`GameCenter_AccessPoint_Location_BottomLeading`|The access point is in the lower-left corner of the screen.|
|`GameCenter_AccessPoint_Location_BottomTrailing`|The access point is in the lower-right corner of the screen.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_Coordinate

Coordinate of the access point

These constants are referenced by the following functions:

* [GameCenter_AccessPoint_GetCoordinate](accesspoint#gamecenter_accesspoint_getcoordinate)

<br>

|Member|Description|
|----|----|
|`GameCenter_AccessPoint_Coordinate_OriginX`|The origin position x coordinate of the access point|
|`GameCenter_AccessPoint_Coordinate_OriginY`|The origin position y coordinate of the access point|
|`GameCenter_AccessPoint_Coordinate_SizeWidth`|The width of the access point|
|`GameCenter_AccessPoint_Coordinate_SizeHeight`|The height of the access point|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_AccessPoint_State

State of the access point

These constants are referenced by the following functions:

* [GameCenter_AccessPoint_PresentWithState](accesspoint#gamecenter_accesspoint_presentwithstate)

<br>

|Member|Description|
|----|----|
|`GameCenter_AccessPoint_State_Default`|The access point presents the default screen.|
|`GameCenter_AccessPoint_State_Leaderboards`|The access point presents leaderboard sets or leaderboards if there are no sets.|
|`GameCenter_AccessPoint_State_Achievements`|The access point presents a list of achievements.|
|`GameCenter_AccessPoint_State_Challenges`|The access point presents a list of challenges.|
|`GameCenter_AccessPoint_State_LocalPlayerProfile`|The access point presents the local player’s profile.|
|`GameCenter_AccessPoint_State_Dashboard`|The access point presents the dashboard.|
|`GameCenter_AccessPoint_State_LocalPlayerFriendsList`|The access point presents the friends list.|

<br>