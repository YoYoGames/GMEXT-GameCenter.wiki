# JSON Structs

## PlayerJSON

* alias: A string the player chooses to identify themself to other players.
* displayName: A string to display for the player.
* playerID: A unique identifier for a player of the game.

## AchievementJSON

* identifier: A string that identifies the current achievement.
* percentComplete: The complete percentage of the achievement.
* isComplete: Whether or not the achievement was completed.
* showsCompletionBanner: Whether or not the achievement shows a completion banner.
* player: a [`PlayerJSON`](#playerjson) struct.
* lastReportedDate: A GameMaker compliant date from when the last report occurred.

## SlotJSON

* playerID: A unique identifier for a player of the game.
* deviceName: The name of the device that the player used to save the game.
* modificationDate: The date when you saved the game data or modified it.
* name: The name of the saved game.