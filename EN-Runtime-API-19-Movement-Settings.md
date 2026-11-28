[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# Runtime API — Motion settings

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.



<!-- PATHFINDING-INITIAL-SETTINGS -->
### Initial pathfinding settings

In a new script context, `UO.moveHeuristicMult()` is `120` and `UO.moveTurnCost()` is `14`. An explicit value set by the script is retained for its following movement commands. Multiplier `100` uses the ordinary diagonal-aware distance estimate; a higher multiplier usually speeds up searching but does not guarantee the shortest route. A lower value can substantially increase calculation time. Turn cost `0` disables the extra penalty for changing direction. These settings affect route search, rather than character speed or the `UO.LimitMove` bound.

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](EN-UO-Topic-movement-Part-2#uo-movecheckstamina)

[Movement](EN-UO-Topic-movement)

Minimum stamina for movement commands.


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](EN-UO-Topic-movement-Part-2#uo-moveopendoor)

[Movement](EN-UO-Topic-movement)

Attempts to open doors in the direction of travel.


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](EN-UO-Topic-movement-Part-2#uo-movethroughcorner)

[Movement](EN-UO-Topic-movement)

Resolution of the diagonal between cells with one side cell blocked.


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](EN-UO-Topic-movement-Part-2#uo-movethroughnpc)

[Movement](EN-UO-Topic-movement)

Allowing attempts to pass through characters.


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[Movement](EN-UO-Topic-movement)

Sets the step interval for walking on horseback. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[Movement](EN-UO-Topic-movement)

Sets the walking step interval. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.
<!-- EXECUTION-OWNERSHIP -->

## Execution state and gameplay settings

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

The graphical C# IDE checkbox controls the editor, not engine execution. Explicit session-module permission in Manager is a separate control.

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)
