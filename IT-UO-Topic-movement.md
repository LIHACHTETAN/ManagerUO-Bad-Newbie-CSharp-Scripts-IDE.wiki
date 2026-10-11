[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Movimento

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Movimento dei personaggi, costruzione del percorso, porte, ostacoli e ritardi nei passi. I comandi per spostare gli oggetti si trovano in Oggetti → Moving Oggetti.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Follow | [UO.Follow](IT-API-UO-Follow) - inseguimento dello sfondo, distanza e stop. |
| Move | [UO.Move](IT-API-UO-Move) |
| MoveXY | [UO.MoveXY](IT-API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](IT-API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](IT-API-UO-NewMoveXY) |
| Step | [UO.Step](IT-API-UO-Step) |
| StepQ | [UO.StepQ](IT-API-UO-StepQ) |
| PMove | [UO.PMove](IT-API-UO-PMove) |
| Direction | [UO.Direction](IT-API-UO-Direction) |
| CalcDir | [UO.CalcDir](IT-API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](IT-API-UO-AlwaysRun) |
| Ricerca del percorso | [UO.GetPathArray](IT-API-UO-GetPathArray) · [UO.GetPathArray3D](IT-API-UO-GetPathArray3D) · [UO.NewMoveXY](IT-API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](IT-API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](IT-API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](IT-API-UO-ClientPath) - percorso della cartella del client, non il percorso del gioco; vedere Profili e configurazione. |
| Doors | [UO.OpenDoor](IT-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](IT-API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](IT-API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](IT-API-UO-IsWorldCellPassable) · [UO.SetBadLocation](IT-API-UO-SetBadLocation) · [UO.moveThroughNPC](IT-API-UO-moveThroughNPC) · [UO.moveThroughCorner](IT-API-UO-moveThroughCorner) |
| Impostazioni movimento | [UO.moveCheckStamina](IT-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](IT-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](IT-API-UO-moveHeuristicMult) · [UO.moveTurnCost](IT-API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](IT-API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](IT-API-UO-PredictedX) · [UO.PredictedY](IT-API-UO-PredictedY) · [UO.PredictedZ](IT-API-UO-PredictedZ) |
| Temporizzatori di movimento | [UO.GetRunMountTimer](IT-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](IT-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](IT-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](IT-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](IT-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](IT-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](IT-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](IT-API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Movimento

[UO.Move](IT-API-UO-Move) · [UO.MoveXY](IT-API-UO-MoveXY) · [UO.MoveXYZ](IT-API-UO-MoveXYZ) · [UO.NewMoveXY](IT-API-UO-NewMoveXY) · [UO.Step](IT-API-UO-Step) · [UO.StepQ](IT-API-UO-StepQ) · [UO.PMove](IT-API-UO-PMove) · [UO.MoveOn](IT-API-UO-MoveOn) · [UO.MoveOff](IT-API-UO-MoveOff) · [UO.MoverStop](IT-API-UO-MoverStop) · [UO.CancelMove](IT-API-UO-CancelMove) · [UO.Moving](IT-API-UO-Moving) · [UO.IsMoving](IT-API-UO-IsMoving) · [UO.GetRun](IT-API-UO-GetRun) · [UO.IsRunning](IT-API-UO-IsRunning) · [UO.AlwaysRun](IT-API-UO-AlwaysRun) · [UO.FixWalk](IT-API-UO-FixWalk)

### Direction

[UO.Dir](IT-API-UO-Dir) · [UO.Direction](IT-API-UO-Direction) · [UO.GetDir](IT-API-UO-GetDir) · [UO.GetDirection](IT-API-UO-GetDirection) · [UO.CalcDir](IT-API-UO-CalcDir) · [UO.PredictedDirection](IT-API-UO-PredictedDirection)

### Ricerca del percorso

[UO.GetPathArray](IT-API-UO-GetPathArray) · [UO.GetPathArray3D](IT-API-UO-GetPathArray3D) · [UO.AddStep](IT-API-UO-AddStep) · [UO.AddDir](IT-API-UO-AddDir)

### Porte

[UO.OpenDoor](IT-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](IT-API-UO-LastStepQUsedDoor)

### Impostazioni di movimento

[UO.moveBetweenTwoCorners](IT-API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](IT-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](IT-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](IT-API-UO-moveHeuristicMult) · [UO.moveOpenDoor](IT-API-UO-moveOpenDoor) · [UO.moveThroughCorner](IT-API-UO-moveThroughCorner) · [UO.moveThroughNPC](IT-API-UO-moveThroughNPC) · [UO.moveTurnCost](IT-API-UO-moveTurnCost)

### Previsto X / Y / Z

[UO.PredictedX](IT-API-UO-PredictedX) · [UO.PredictedY](IT-API-UO-PredictedY) · [UO.PredictedZ](IT-API-UO-PredictedZ)

### Temporizzatori di movimento

[UO.GetRunMountTimer](IT-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](IT-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](IT-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](IT-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](IT-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](IT-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](IT-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](IT-API-UO-SetWalkUnmountTimer)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.NewMoveXY

[Parametri, risultato e tutti gli scenari](IT-API-UO-NewMoveXY)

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

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetPathArray3D)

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
