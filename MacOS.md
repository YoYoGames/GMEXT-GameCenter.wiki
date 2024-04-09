<a id="top"></a>

# **MacOS**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GameCenter_MacOS_SetWindowHandle](macos#gamecenter_macos_setwindowhandle)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameCenter_MacOS_SetWindowHandle

This function passes the GameMaker window handle, as returned by [window_handle](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Cameras_And_Display/The_Game_Window/window_handle.htm), to the extension.

On MacOS we need to pass this to the extension before actually using any functionality, or else the extension won't show any GameCenter pop-ups.

<br>

**Syntax:**

> ```gml
> GameCenter_MacOS_SetWindowHandle(result_of_window_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|result_of_window_handle|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The result of a call to [window_handle](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Cameras_And_Display/The_Game_Window/window_handle.htm)|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _handle = window_handle();
GameCenter_MacOS_SetWindowHandle(_handle);
```

<br>

<br>