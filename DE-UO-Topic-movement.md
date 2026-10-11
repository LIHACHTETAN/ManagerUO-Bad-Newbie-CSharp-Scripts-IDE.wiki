[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Bewegung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Charakterbewegung, Wegaufbau, Türen, Hindernisse und Schrittverzögerungen. Befehle zum Bewegen von Gegenständen befinden sich unter Gegenstände → Moving Gegenstände.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Follow | [UO.Follow](DE-API-UO-Follow) – Hintergrundverfolgung, Distanz und Stopp. |
| Move | [UO.Move](DE-API-UO-Move) |
| MoveXY | [UO.MoveXY](DE-API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](DE-API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](DE-API-UO-NewMoveXY) |
| Step | [UO.Step](DE-API-UO-Step) |
| StepQ | [UO.StepQ](DE-API-UO-StepQ) |
| PMove | [UO.PMove](DE-API-UO-PMove) |
| Direction | [UO.Direction](DE-API-UO-Direction) |
| CalcDir | [UO.CalcDir](DE-API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](DE-API-UO-AlwaysRun) |
| Wegfindung | [UO.GetPathArray](DE-API-UO-GetPathArray) · [UO.GetPathArray3D](DE-API-UO-GetPathArray3D) · [UO.NewMoveXY](DE-API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](DE-API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](DE-API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](DE-API-UO-ClientPath) – Pfad zum Client-Ordner, nicht zur Spielroute; siehe Profile & Konfiguration. |
| Doors | [UO.OpenDoor](DE-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](DE-API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](DE-API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](DE-API-UO-IsWorldCellPassable) · [UO.SetBadLocation](DE-API-UO-SetBadLocation) · [UO.moveThroughNPC](DE-API-UO-moveThroughNPC) · [UO.moveThroughCorner](DE-API-UO-moveThroughCorner) |
| Bewegungseinstellungen | [UO.moveCheckStamina](DE-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](DE-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](DE-API-UO-moveHeuristicMult) · [UO.moveTurnCost](DE-API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](DE-API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](DE-API-UO-PredictedX) · [UO.PredictedY](DE-API-UO-PredictedY) · [UO.PredictedZ](DE-API-UO-PredictedZ) |
| Bewegungstimer | [UO.GetRunMountTimer](DE-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](DE-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](DE-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](DE-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](DE-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](DE-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](DE-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](DE-API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Bewegung

[UO.Move](DE-API-UO-Move) · [UO.MoveXY](DE-API-UO-MoveXY) · [UO.MoveXYZ](DE-API-UO-MoveXYZ) · [UO.NewMoveXY](DE-API-UO-NewMoveXY) · [UO.Step](DE-API-UO-Step) · [UO.StepQ](DE-API-UO-StepQ) · [UO.PMove](DE-API-UO-PMove) · [UO.MoveOn](DE-API-UO-MoveOn) · [UO.MoveOff](DE-API-UO-MoveOff) · [UO.MoverStop](DE-API-UO-MoverStop) · [UO.CancelMove](DE-API-UO-CancelMove) · [UO.Moving](DE-API-UO-Moving) · [UO.IsMoving](DE-API-UO-IsMoving) · [UO.GetRun](DE-API-UO-GetRun) · [UO.IsRunning](DE-API-UO-IsRunning) · [UO.AlwaysRun](DE-API-UO-AlwaysRun) · [UO.FixWalk](DE-API-UO-FixWalk)

### Direction

[UO.Dir](DE-API-UO-Dir) · [UO.Direction](DE-API-UO-Direction) · [UO.GetDir](DE-API-UO-GetDir) · [UO.GetDirection](DE-API-UO-GetDirection) · [UO.CalcDir](DE-API-UO-CalcDir) · [UO.PredictedDirection](DE-API-UO-PredictedDirection)

### Wegfindung

[UO.GetPathArray](DE-API-UO-GetPathArray) · [UO.GetPathArray3D](DE-API-UO-GetPathArray3D) · [UO.AddStep](DE-API-UO-AddStep) · [UO.AddDir](DE-API-UO-AddDir)

### Türen

[UO.OpenDoor](DE-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](DE-API-UO-LastStepQUsedDoor)

### Bewegungseinstellungen

[UO.moveBetweenTwoCorners](DE-API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](DE-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](DE-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](DE-API-UO-moveHeuristicMult) · [UO.moveOpenDoor](DE-API-UO-moveOpenDoor) · [UO.moveThroughCorner](DE-API-UO-moveThroughCorner) · [UO.moveThroughNPC](DE-API-UO-moveThroughNPC) · [UO.moveTurnCost](DE-API-UO-moveTurnCost)

### Voraussichtlich X / Y / Z

[UO.PredictedX](DE-API-UO-PredictedX) · [UO.PredictedY](DE-API-UO-PredictedY) · [UO.PredictedZ](DE-API-UO-PredictedZ)

### Bewegungstimer

[UO.GetRunMountTimer](DE-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](DE-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](DE-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](DE-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](DE-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](DE-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](DE-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](DE-API-UO-SetWalkUnmountTimer)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.NewMoveXY

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-NewMoveXY)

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

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetPathArray3D)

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
