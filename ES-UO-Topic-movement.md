[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Movimiento

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Movimiento de personajes, construcción de caminos, puertas, obstáculos y retrasos de pasos. Los comandos para mover cosas se encuentran en Elementos → Moving Elementos.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Follow | [UO.Follow](ES-API-UO-Follow) - seguimiento en segundo plano, distancia y parada. |
| Move | [UO.Move](ES-API-UO-Move) |
| MoveXY | [UO.MoveXY](ES-API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](ES-API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](ES-API-UO-NewMoveXY) |
| Step | [UO.Step](ES-API-UO-Step) |
| StepQ | [UO.StepQ](ES-API-UO-StepQ) |
| PMove | [UO.PMove](ES-API-UO-PMove) |
| Direction | [UO.Direction](ES-API-UO-Direction) |
| CalcDir | [UO.CalcDir](ES-API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](ES-API-UO-AlwaysRun) |
| Búsqueda de caminos | [UO.GetPathArray](ES-API-UO-GetPathArray) · [UO.GetPathArray3D](ES-API-UO-GetPathArray3D) · [UO.NewMoveXY](ES-API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](ES-API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](ES-API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](ES-API-UO-ClientPath) - ruta a la carpeta del cliente, no la ruta del juego; consulte Perfiles y configuración. |
| Doors | [UO.OpenDoor](ES-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](ES-API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](ES-API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](ES-API-UO-IsWorldCellPassable) · [UO.SetBadLocation](ES-API-UO-SetBadLocation) · [UO.moveThroughNPC](ES-API-UO-moveThroughNPC) · [UO.moveThroughCorner](ES-API-UO-moveThroughCorner) |
| Configuración de movimiento | [UO.moveCheckStamina](ES-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](ES-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](ES-API-UO-moveHeuristicMult) · [UO.moveTurnCost](ES-API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](ES-API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](ES-API-UO-PredictedX) · [UO.PredictedY](ES-API-UO-PredictedY) · [UO.PredictedZ](ES-API-UO-PredictedZ) |
| Temporizadores de movimiento | [UO.GetRunMountTimer](ES-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](ES-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](ES-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](ES-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](ES-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](ES-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](ES-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](ES-API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Movimiento

[UO.Move](ES-API-UO-Move) · [UO.MoveXY](ES-API-UO-MoveXY) · [UO.MoveXYZ](ES-API-UO-MoveXYZ) · [UO.NewMoveXY](ES-API-UO-NewMoveXY) · [UO.Step](ES-API-UO-Step) · [UO.StepQ](ES-API-UO-StepQ) · [UO.PMove](ES-API-UO-PMove) · [UO.MoveOn](ES-API-UO-MoveOn) · [UO.MoveOff](ES-API-UO-MoveOff) · [UO.MoverStop](ES-API-UO-MoverStop) · [UO.CancelMove](ES-API-UO-CancelMove) · [UO.Moving](ES-API-UO-Moving) · [UO.IsMoving](ES-API-UO-IsMoving) · [UO.GetRun](ES-API-UO-GetRun) · [UO.IsRunning](ES-API-UO-IsRunning) · [UO.AlwaysRun](ES-API-UO-AlwaysRun) · [UO.FixWalk](ES-API-UO-FixWalk)

### Direction

[UO.Dir](ES-API-UO-Dir) · [UO.Direction](ES-API-UO-Direction) · [UO.GetDir](ES-API-UO-GetDir) · [UO.GetDirection](ES-API-UO-GetDirection) · [UO.CalcDir](ES-API-UO-CalcDir) · [UO.PredictedDirection](ES-API-UO-PredictedDirection)

### Encontrar caminos

[UO.GetPathArray](ES-API-UO-GetPathArray) · [UO.GetPathArray3D](ES-API-UO-GetPathArray3D) · [UO.AddStep](ES-API-UO-AddStep) · [UO.AddDir](ES-API-UO-AddDir)

### puertas

[UO.OpenDoor](ES-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](ES-API-UO-LastStepQUsedDoor)

### Configuración de movimiento

[UO.moveBetweenTwoCorners](ES-API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](ES-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](ES-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](ES-API-UO-moveHeuristicMult) · [UO.moveOpenDoor](ES-API-UO-moveOpenDoor) · [UO.moveThroughCorner](ES-API-UO-moveThroughCorner) · [UO.moveThroughNPC](ES-API-UO-moveThroughNPC) · [UO.moveTurnCost](ES-API-UO-moveTurnCost)

### Predicho X / Y / Z

[UO.PredictedX](ES-API-UO-PredictedX) · [UO.PredictedY](ES-API-UO-PredictedY) · [UO.PredictedZ](ES-API-UO-PredictedZ)

### Temporizadores de movimiento

[UO.GetRunMountTimer](ES-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](ES-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](ES-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](ES-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](ES-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](ES-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](ES-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](ES-API-UO-SetWalkUnmountTimer)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.NewMoveXY

[Parámetros, resultado y todos los escenarios](ES-API-UO-NewMoveXY)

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

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetPathArray3D)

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
