[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Movement

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Character movement, path building, doors, obstacles and step delays. Commands for moving things are located in Items → Moving Items.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Follow | [UO.Follow](EN-API-UO-Follow) - background following, distance and stop. |
| Move | [UO.Move](EN-API-UO-Move) |
| MoveXY | [UO.MoveXY](EN-API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](EN-API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](EN-API-UO-NewMoveXY) |
| Step | [UO.Step](EN-API-UO-Step) |
| StepQ | [UO.StepQ](EN-API-UO-StepQ) |
| PMove | [UO.PMove](EN-API-UO-PMove) |
| Direction | [UO.Direction](EN-API-UO-Direction) |
| CalcDir | [UO.CalcDir](EN-API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](EN-API-UO-AlwaysRun) |
| Pathfinding | [UO.GetPathArray](EN-API-UO-GetPathArray) · [UO.GetPathArray3D](EN-API-UO-GetPathArray3D) · [UO.NewMoveXY](EN-API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](EN-API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](EN-API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](EN-API-UO-ClientPath) - path to the client folder, not the game route; see Profiles & Configuration. |
| Doors | [UO.OpenDoor](EN-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](EN-API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](EN-API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](EN-API-UO-IsWorldCellPassable) · [UO.SetBadLocation](EN-API-UO-SetBadLocation) · [UO.moveThroughNPC](EN-API-UO-moveThroughNPC) · [UO.moveThroughCorner](EN-API-UO-moveThroughCorner) |
| Movement Settings | [UO.moveCheckStamina](EN-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](EN-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](EN-API-UO-moveHeuristicMult) · [UO.moveTurnCost](EN-API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](EN-API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](EN-API-UO-PredictedX) · [UO.PredictedY](EN-API-UO-PredictedY) · [UO.PredictedZ](EN-API-UO-PredictedZ) |
| Movement Timers | [UO.GetRunMountTimer](EN-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](EN-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](EN-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](EN-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](EN-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](EN-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](EN-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](EN-API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## All theme commands

### Movement

[UO.Move](EN-API-UO-Move) · [UO.MoveXY](EN-API-UO-MoveXY) · [UO.MoveXYZ](EN-API-UO-MoveXYZ) · [UO.NewMoveXY](EN-API-UO-NewMoveXY) · [UO.Step](EN-API-UO-Step) · [UO.StepQ](EN-API-UO-StepQ) · [UO.PMove](EN-API-UO-PMove) · [UO.MoveOn](EN-API-UO-MoveOn) · [UO.MoveOff](EN-API-UO-MoveOff) · [UO.MoverStop](EN-API-UO-MoverStop) · [UO.CancelMove](EN-API-UO-CancelMove) · [UO.Moving](EN-API-UO-Moving) · [UO.IsMoving](EN-API-UO-IsMoving) · [UO.GetRun](EN-API-UO-GetRun) · [UO.IsRunning](EN-API-UO-IsRunning) · [UO.AlwaysRun](EN-API-UO-AlwaysRun) · [UO.FixWalk](EN-API-UO-FixWalk)

### Direction

[UO.Dir](EN-API-UO-Dir) · [UO.Direction](EN-API-UO-Direction) · [UO.GetDir](EN-API-UO-GetDir) · [UO.GetDirection](EN-API-UO-GetDirection) · [UO.CalcDir](EN-API-UO-CalcDir) · [UO.PredictedDirection](EN-API-UO-PredictedDirection)

### Pathfinding

[UO.GetPathArray](EN-API-UO-GetPathArray) · [UO.GetPathArray3D](EN-API-UO-GetPathArray3D) · [UO.AddStep](EN-API-UO-AddStep) · [UO.AddDir](EN-API-UO-AddDir)

### Doors

[UO.OpenDoor](EN-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](EN-API-UO-LastStepQUsedDoor)

### Movement Settings

[UO.moveBetweenTwoCorners](EN-API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](EN-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](EN-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](EN-API-UO-moveHeuristicMult) · [UO.moveOpenDoor](EN-API-UO-moveOpenDoor) · [UO.moveThroughCorner](EN-API-UO-moveThroughCorner) · [UO.moveThroughNPC](EN-API-UO-moveThroughNPC) · [UO.moveTurnCost](EN-API-UO-moveTurnCost)

### Predicted X / Y / Z

[UO.PredictedX](EN-API-UO-PredictedX) · [UO.PredictedY](EN-API-UO-PredictedY) · [UO.PredictedZ](EN-API-UO-PredictedZ)

### Movement Timers

[UO.GetRunMountTimer](EN-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](EN-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](EN-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](EN-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](EN-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](EN-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](EN-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](EN-API-UO-SetWalkUnmountTimer)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.NewMoveXY

[Parameters, result and all scenarios](EN-API-UO-NewMoveXY)

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetPathArray3D

[Parameters, result and all scenarios](EN-API-UO-GetPathArray3D)

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
