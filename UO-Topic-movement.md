# Movement

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Движение персонажа, построение пути, двери, препятствия и задержки шагов. Команды переноса вещей находятся в Items → Moving Items.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Follow | [UO.Follow](API-UO-Follow) — фоновое следование, дистанция и остановка. |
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
| Pathfinding | [UO.GetPathArray](API-UO-GetPathArray) · [UO.GetPathArray3D](API-UO-GetPathArray3D) · [UO.NewMoveXY](API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](API-UO-ClientPath) — путь к папке клиента, не игровой маршрут; см. Profiles & Configuration. |
| Doors | [UO.OpenDoor](API-UO-OpenDoor) · [UO.LastStepQUsedDoor](API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](API-UO-IsWorldCellPassable) · [UO.SetBadLocation](API-UO-SetBadLocation) · [UO.moveThroughNPC](API-UO-moveThroughNPC) · [UO.moveThroughCorner](API-UO-moveThroughCorner) |
| Movement Settings | [UO.moveCheckStamina](API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](API-UO-moveHeuristicMult) · [UO.moveTurnCost](API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](API-UO-PredictedX) · [UO.PredictedY](API-UO-PredictedY) · [UO.PredictedZ](API-UO-PredictedZ) |
| Movement Timers | [UO.GetRunMountTimer](API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](API-UO-SetWalkUnmountTimer) |


<a id="все-команды-темы"></a>
## Все команды темы


### Movement


[UO.Move](API-UO-Move) · [UO.MoveXY](API-UO-MoveXY) · [UO.MoveXYZ](API-UO-MoveXYZ) · [UO.NewMoveXY](API-UO-NewMoveXY) · [UO.Step](API-UO-Step) · [UO.StepQ](API-UO-StepQ) · [UO.PMove](API-UO-PMove) · [UO.MoveOn](API-UO-MoveOn) · [UO.MoveOff](API-UO-MoveOff) · [UO.MoverStop](API-UO-MoverStop) · [UO.CancelMove](API-UO-CancelMove) · [UO.Moving](API-UO-Moving) · [UO.IsMoving](API-UO-IsMoving) · [UO.GetRun](API-UO-GetRun) · [UO.IsRunning](API-UO-IsRunning) · [UO.AlwaysRun](API-UO-AlwaysRun) · [UO.FixWalk](API-UO-FixWalk)


### Direction


[UO.Dir](API-UO-Dir) · [UO.Direction](API-UO-Direction) · [UO.GetDir](API-UO-GetDir) · [UO.GetDirection](API-UO-GetDirection) · [UO.CalcDir](API-UO-CalcDir) · [UO.PredictedDirection](API-UO-PredictedDirection)


### Pathfinding


[UO.GetPathArray](API-UO-GetPathArray) · [UO.GetPathArray3D](API-UO-GetPathArray3D) · [UO.AddStep](API-UO-AddStep) · [UO.AddDir](API-UO-AddDir)


### Doors


[UO.OpenDoor](API-UO-OpenDoor) · [UO.LastStepQUsedDoor](API-UO-LastStepQUsedDoor)


### Movement Settings


[UO.moveBetweenTwoCorners](API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](API-UO-moveHeuristicMult) · [UO.moveOpenDoor](API-UO-moveOpenDoor) · [UO.moveThroughCorner](API-UO-moveThroughCorner) · [UO.moveThroughNPC](API-UO-moveThroughNPC) · [UO.moveTurnCost](API-UO-moveTurnCost)


### Predicted X / Y / Z


[UO.PredictedX](API-UO-PredictedX) · [UO.PredictedY](API-UO-PredictedY) · [UO.PredictedZ](API-UO-PredictedZ)


### Movement Timers


[UO.GetRunMountTimer](API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](API-UO-SetWalkUnmountTimer)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.NewMoveXY

[Полная карточка: параметры, возврат и разбор](API-UO-NewMoveXY)

```vb
SUB Main()
    # x/y — мировая цель; Optimized=TRUE, Accuracy=0 требуют точных X/Y, Running=FALSE задаёт
    # ходьбу.
    # ok — Integer 1 или 0, а не количество пройденных клеток. Цель должна быть доступна на текущей
    # карте.

    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE)
    IF ok THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

### UO.GetPathArray3D

[Полная карточка: параметры, возврат и разбор](API-UO-GetPathArray3D)

```vb
SUB Main()
    # Первые три значения — исходные X/Y/Z; следующие три — назначение.
    # map=WorldNum(), accuracyXY=0, accuracyZ=0 требуют точной позиции. run=FALSE не запускает
    # ходьбу.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, FALSE)
    IF GetArrayLength(path) > 0 THEN
        UO.Print('Steps: ' + STR(GetArrayLength(path) - 1))
    END IF
END SUB
```
