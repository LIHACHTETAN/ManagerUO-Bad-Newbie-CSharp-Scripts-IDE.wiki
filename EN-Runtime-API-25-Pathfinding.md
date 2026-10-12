[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Route search

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](EN-UO-Topic-scripts-runtime#uo-getscriptpath)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Returns the full path to the script file with index ScriptIndex .

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](EN-UO-Topic-movement-Part-2#uo-newmovexy)

[Movement](EN-UO-Topic-movement)

Uses the same A* search as MoveXY and returns 1 only when a point within the specified tolerance is reached. Optional StepCallback - a string with the name of the procedure/function or 0; called after the coordinates have actually changed, returning 0 stops the movement. Additional parameters: timeout in ms, maxSteps, maxDistance (0 - without additional limitation), AccuracyZ (default 255), avoidMobiles and openDoors (if omitted, runtime settings apply), stopOnStuck (default 0). Tolerance XY is limited to 0–20, Z to 0–255.

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](EN-UO-Topic-profiles-configuration#uo-setmulpath)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Stores the string mulPath in this runtime state. This field is not used to toggle game data: the command does not reload MUL or change settings.json. Configure the path to the game through the client configuration.

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](EN-UO-Topic-client-connection#uo-shardpath)

[Client & Connection](EN-UO-Topic-client-connection)

Returns the file system path to the application data directory for the shard.

<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](EN-UO-Topic-profiles-configuration#uo-clientpath)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

A compatible name for the installation path of the current ClassicUO client (bridge.ClientPath). The path is read from the current client.

<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](EN-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

A compatible name for the directory of the current ClassicUO profile (bridge.CurrentProfilePath). The path refers to the active ClassicUO profile.

<a id="api-uo-track"></a>
### [UO.Track](EN-UO-Topic-skills#uo-track)

[Skills](EN-UO-Topic-skills)

Includes a Quest Arrow in the client at the specified coordinates.
