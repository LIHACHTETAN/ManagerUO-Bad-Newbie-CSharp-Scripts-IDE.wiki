[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Движение

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Движение персонажа, построение пути, двери, препятствия и задержки шагов. Команды переноса вещей находятся в Items → Moving Items.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Follow | [UO.Follow](RU-API-UO-Follow) — фоновое следование, дистанция и остановка. |
| Move | [UO.Move](RU-API-UO-Move) |
| MoveXY | [UO.MoveXY](RU-API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](RU-API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](RU-API-UO-NewMoveXY) |
| Step | [UO.Step](RU-API-UO-Step) |
| StepQ | [UO.StepQ](RU-API-UO-StepQ) |
| PMove | [UO.PMove](RU-API-UO-PMove) |
| Direction | [UO.Direction](RU-API-UO-Direction) |
| CalcDir | [UO.CalcDir](RU-API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](RU-API-UO-AlwaysRun) |
| Поиск пути | [UO.GetPathArray](RU-API-UO-GetPathArray) · [UO.GetPathArray3D](RU-API-UO-GetPathArray3D) · [UO.NewMoveXY](RU-API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](RU-API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](RU-API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](RU-API-UO-ClientPath) — путь к папке клиента, не игровой маршрут; см. Profiles & Configuration. |
| Doors | [UO.OpenDoor](RU-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](RU-API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](RU-API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](RU-API-UO-IsWorldCellPassable) · [UO.SetBadLocation](RU-API-UO-SetBadLocation) · [UO.moveThroughNPC](RU-API-UO-moveThroughNPC) · [UO.moveThroughCorner](RU-API-UO-moveThroughCorner) |
| Настройки движения | [UO.moveCheckStamina](RU-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](RU-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](RU-API-UO-moveHeuristicMult) · [UO.moveTurnCost](RU-API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](RU-API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](RU-API-UO-PredictedX) · [UO.PredictedY](RU-API-UO-PredictedY) · [UO.PredictedZ](RU-API-UO-PredictedZ) |
| Таймеры движения | [UO.GetRunMountTimer](RU-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](RU-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](RU-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](RU-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](RU-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](RU-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](RU-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](RU-API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## Все команды темы

### Движение

[UO.Move](RU-API-UO-Move) · [UO.MoveXY](RU-API-UO-MoveXY) · [UO.MoveXYZ](RU-API-UO-MoveXYZ) · [UO.NewMoveXY](RU-API-UO-NewMoveXY) · [UO.Step](RU-API-UO-Step) · [UO.StepQ](RU-API-UO-StepQ) · [UO.PMove](RU-API-UO-PMove) · [UO.MoveOn](RU-API-UO-MoveOn) · [UO.MoveOff](RU-API-UO-MoveOff) · [UO.MoverStop](RU-API-UO-MoverStop) · [UO.CancelMove](RU-API-UO-CancelMove) · [UO.Moving](RU-API-UO-Moving) · [UO.IsMoving](RU-API-UO-IsMoving) · [UO.GetRun](RU-API-UO-GetRun) · [UO.IsRunning](RU-API-UO-IsRunning) · [UO.AlwaysRun](RU-API-UO-AlwaysRun) · [UO.FixWalk](RU-API-UO-FixWalk)

### Direction

[UO.Dir](RU-API-UO-Dir) · [UO.Direction](RU-API-UO-Direction) · [UO.GetDir](RU-API-UO-GetDir) · [UO.GetDirection](RU-API-UO-GetDirection) · [UO.CalcDir](RU-API-UO-CalcDir) · [UO.PredictedDirection](RU-API-UO-PredictedDirection)

### Поиск пути

[UO.GetPathArray](RU-API-UO-GetPathArray) · [UO.GetPathArray3D](RU-API-UO-GetPathArray3D) · [UO.AddStep](RU-API-UO-AddStep) · [UO.AddDir](RU-API-UO-AddDir)

### Двери

[UO.OpenDoor](RU-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](RU-API-UO-LastStepQUsedDoor)

### Настройки движения

[UO.moveBetweenTwoCorners](RU-API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](RU-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](RU-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](RU-API-UO-moveHeuristicMult) · [UO.moveOpenDoor](RU-API-UO-moveOpenDoor) · [UO.moveThroughCorner](RU-API-UO-moveThroughCorner) · [UO.moveThroughNPC](RU-API-UO-moveThroughNPC) · [UO.moveTurnCost](RU-API-UO-moveTurnCost)

### Прогнозируемый X / Y / Z

[UO.PredictedX](RU-API-UO-PredictedX) · [UO.PredictedY](RU-API-UO-PredictedY) · [UO.PredictedZ](RU-API-UO-PredictedZ)

### Таймеры движения

[UO.GetRunMountTimer](RU-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](RU-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](RU-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](RU-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](RU-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](RU-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](RU-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](RU-API-UO-SetWalkUnmountTimer)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.NewMoveXY

[Параметры, результат и все сценарии](RU-API-UO-NewMoveXY)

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

[Параметры, результат и все сценарии](RU-API-UO-GetPathArray3D)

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
