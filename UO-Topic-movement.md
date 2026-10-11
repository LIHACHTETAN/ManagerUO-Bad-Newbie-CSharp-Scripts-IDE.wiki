[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Рух

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Рух персонажа, побудова шляху, двері, перешкоди та затримки кроків. Команди перенесення речей знаходяться в Items → Moving Items.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Follow | [UO.Follow](API-UO-Follow) — фонове проходження, дистанція та зупинка. |
| Move | [UO.Move](API-UO-Move) |
| MoveXY | [UO.MoveXY](API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](API-UO-NewMoveXY) |
| Step | [UO.Step](API-UO-Step) |
| StepQ | [UO.StepQ](API-UO-StepQ) |
| PMove | [UO.PMove](API-UO-PMove) |
| Direction | [UO.Direction](API-UO-Direction) |
| CalcDir | [UO.CalcDir](API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](API-UO-AlwaysRun) |
| Пошук шляху | [UO.GetPathArray](API-UO-GetPathArray) · [UO.GetPathArray3D](API-UO-GetPathArray3D) · [UO.NewMoveXY](API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](API-UO-ClientPath) - шлях до папки клієнта, не ігровий маршрут; див. Profiles & Configuration. |
| Doors | [UO.OpenDoor](API-UO-OpenDoor) · [UO.LastStepQUsedDoor](API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](API-UO-IsWorldCellPassable) · [UO.SetBadLocation](API-UO-SetBadLocation) · [UO.moveThroughNPC](API-UO-moveThroughNPC) · [UO.moveThroughCorner](API-UO-moveThroughCorner) |
| Налаштування руху | [UO.moveCheckStamina](API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](API-UO-moveHeuristicMult) · [UO.moveTurnCost](API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](API-UO-PredictedX) · [UO.PredictedY](API-UO-PredictedY) · [UO.PredictedZ](API-UO-PredictedZ) |
| Таймери руху | [UO.GetRunMountTimer](API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Рух

[UO.Move](API-UO-Move) · [UO.MoveXY](API-UO-MoveXY) · [UO.MoveXYZ](API-UO-MoveXYZ) · [UO.NewMoveXY](API-UO-NewMoveXY) · [UO.Step](API-UO-Step) · [UO.StepQ](API-UO-StepQ) · [UO.PMove](API-UO-PMove) · [UO.MoveOn](API-UO-MoveOn) · [UO.MoveOff](API-UO-MoveOff) · [UO.MoverStop](API-UO-MoverStop) · [UO.CancelMove](API-UO-CancelMove) · [UO.Moving](API-UO-Moving) · [UO.IsMoving](API-UO-IsMoving) · [UO.GetRun](API-UO-GetRun) · [UO.IsRunning](API-UO-IsRunning) · [UO.AlwaysRun](API-UO-AlwaysRun) · [UO.FixWalk](API-UO-FixWalk)

### Direction

[UO.Dir](API-UO-Dir) · [UO.Direction](API-UO-Direction) · [UO.GetDir](API-UO-GetDir) · [UO.GetDirection](API-UO-GetDirection) · [UO.CalcDir](API-UO-CalcDir) · [UO.PredictedDirection](API-UO-PredictedDirection)

### Пошук шляху

[UO.GetPathArray](API-UO-GetPathArray) · [UO.GetPathArray3D](API-UO-GetPathArray3D) · [UO.AddStep](API-UO-AddStep) · [UO.AddDir](API-UO-AddDir)

### Двері

[UO.OpenDoor](API-UO-OpenDoor) · [UO.LastStepQUsedDoor](API-UO-LastStepQUsedDoor)

### Налаштування руху

[UO.moveBetweenTwoCorners](API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](API-UO-moveHeuristicMult) · [UO.moveOpenDoor](API-UO-moveOpenDoor) · [UO.moveThroughCorner](API-UO-moveThroughCorner) · [UO.moveThroughNPC](API-UO-moveThroughNPC) · [UO.moveTurnCost](API-UO-moveTurnCost)

### Передбачено X / Y / Z

[UO.PredictedX](API-UO-PredictedX) · [UO.PredictedY](API-UO-PredictedY) · [UO.PredictedZ](API-UO-PredictedZ)

### Таймери руху

[UO.GetRunMountTimer](API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](API-UO-SetWalkUnmountTimer)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.NewMoveXY

[Параметри, результат та всі сценарії](API-UO-NewMoveXY)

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

[Параметри, результат та всі сценарії](API-UO-GetPathArray3D)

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
