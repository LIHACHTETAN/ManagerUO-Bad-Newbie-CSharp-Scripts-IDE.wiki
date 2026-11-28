[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Route search

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](EN-UO-Topic-movement#uo-movexy)

[Movement](EN-UO-Topic-movement)

Moves the character to X/Y with five required parameters and waits for the result. Up to eight optional arguments can follow the five required arguments in the order shown.


<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](EN-UO-Topic-scripts-runtime#uo-getscriptpath)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Reads the path of the active startup source file.


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](EN-UO-Topic-profiles-configuration#uo-setmulpath)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Saves the path string mulPath at runtime.


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](EN-UO-Topic-client-connection#uo-shardpath)

[Client & Connection](EN-UO-Topic-client-connection)

Reads the path of the current profile.


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](EN-UO-Topic-profiles-configuration#uo-clientpath)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Returns the client installation/executable directory.


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](EN-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Returns the current client profile directory.


<a id="api-uo-track"></a>
### [UO.Track](EN-UO-Topic-skills#uo-track)

[Skills](EN-UO-Topic-skills)

Creates or removes a local arrow to coordinates. Helps mark the place of return. Does not trigger the Tracking skill, does not search for creatures, and does not move the character.

[UO.LimitMove](EN-API-UO-LimitMove) — Movement distance limit. UO.LimitMove controls destination distance: default 2000, zero unlimited. There are no hidden 4096-step/node or 10000-node caps. Work is sliced and can be stopped. GetPathArray respects the numeric moveThroughNPC stamina threshold and moveOpenDoor.
