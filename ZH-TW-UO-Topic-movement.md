[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# 移動

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

角色移動、路徑建置、閘、障礙物和步驟延遲。移動物品的命令位於項目 → Moving 項目中。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Follow | [UO.Follow](ZH-TW-API-UO-Follow) - 背景跟隨、距離與停止。 |
| Move | [UO.Move](ZH-TW-API-UO-Move) |
| MoveXY | [UO.MoveXY](ZH-TW-API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](ZH-TW-API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](ZH-TW-API-UO-NewMoveXY) |
| Step | [UO.Step](ZH-TW-API-UO-Step) |
| StepQ | [UO.StepQ](ZH-TW-API-UO-StepQ) |
| PMove | [UO.PMove](ZH-TW-API-UO-PMove) |
| Direction | [UO.Direction](ZH-TW-API-UO-Direction) |
| CalcDir | [UO.CalcDir](ZH-TW-API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](ZH-TW-API-UO-AlwaysRun) |
|尋路| [UO.GetPathArray](ZH-TW-API-UO-GetPathArray) · [UO.GetPathArray3D](ZH-TW-API-UO-GetPathArray3D) ​​· [UO.NewMoveXY](ZH-TW-API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](ZH-TW-API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](ZH-TW-API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](ZH-TW-API-UO-ClientPath) - 客戶端資料夾路徑，不是遊戲路徑；請參閱設定檔和設定。 |
| Doors | [UO.OpenDoor](ZH-TW-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](ZH-TW-API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](ZH-TW-API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](ZH-TW-API-UO-IsWorldCellPassable) · [UO.SetBadLocation](ZH-TW-API-UO-SetBadLocation) · [UO.moveThroughNPC](ZH-TW-API-UO-moveThroughNPC) · [UO.moveThroughCorner](ZH-TW-API-UO-moveThroughCorner) |
| 運動設定 | [UO.moveCheckStamina](ZH-TW-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](ZH-TW-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](ZH-TW-API-UO-moveHeuristicMult) · [UO.moveTurnCost](ZH-TW-API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](ZH-TW-API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](ZH-TW-API-UO-PredictedX) · [UO.PredictedY](ZH-TW-API-UO-PredictedY) · [UO.PredictedZ](ZH-TW-API-UO-PredictedZ) |
| 運動計時器 | [UO.GetRunMountTimer](ZH-TW-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](ZH-TW-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](ZH-TW-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](ZH-TW-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](ZH-TW-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](ZH-TW-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](ZH-TW-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](ZH-TW-API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 移動

[UO.Move](ZH-TW-API-UO-Move) · [UO.MoveXY](ZH-TW-API-UO-MoveXY) · [UO.MoveXYZ](ZH-TW-API-UO-MoveXYZ) · [UO.NewMoveXY](ZH-TW-API-UO-NewMoveXY) · [UO.Step](ZH-TW-API-UO-Step) · [UO.StepQ](ZH-TW-API-UO-StepQ) · [UO.PMove](ZH-TW-API-UO-PMove) · [UO.MoveOn](ZH-TW-API-UO-MoveOn) · [UO.MoveOff](ZH-TW-API-UO-MoveOff) · [UO.MoverStop](ZH-TW-API-UO-MoverStop) · [UO.CancelMove](ZH-TW-API-UO-CancelMove) · [UO.Moving](ZH-TW-API-UO-Moving) · [UO.IsMoving](ZH-TW-API-UO-IsMoving) · [UO.GetRun](ZH-TW-API-UO-GetRun) · [UO.IsRunning](ZH-TW-API-UO-IsRunning) · [UO.AlwaysRun](ZH-TW-API-UO-AlwaysRun) · [UO.FixWalk](ZH-TW-API-UO-FixWalk)

### Direction

[UO.Dir](ZH-TW-API-UO-Dir) · [UO.Direction](ZH-TW-API-UO-Direction) · [UO.GetDir](ZH-TW-API-UO-GetDir) · [UO.GetDirection](ZH-TW-API-UO-GetDirection) · [UO.CalcDir](ZH-TW-API-UO-CalcDir) · [UO.PredictedDirection](ZH-TW-API-UO-PredictedDirection)

### 尋路

[UO.GetPathArray](ZH-TW-API-UO-GetPathArray) · [UO.GetPathArray3D](ZH-TW-API-UO-GetPathArray3D) · [UO.AddStep](ZH-TW-API-UO-AddStep) · [UO.AddDir](ZH-TW-API-UO-AddDir)

### 門

[UO.OpenDoor](ZH-TW-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](ZH-TW-API-UO-LastStepQUsedDoor)

### 運動設定

[UO.moveBetweenTwoCorners](ZH-TW-API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](ZH-TW-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](ZH-TW-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](ZH-TW-API-UO-moveHeuristicMult) · [UO.moveOpenDoor](ZH-TW-API-UO-moveOpenDoor) · [UO.moveThroughCorner](ZH-TW-API-UO-moveThroughCorner) · [UO.moveThroughNPC](ZH-TW-API-UO-moveThroughNPC) · [UO.moveTurnCost](ZH-TW-API-UO-moveTurnCost)

### 預測 X / Y / Z

[UO.PredictedX](ZH-TW-API-UO-PredictedX) · [UO.PredictedY](ZH-TW-API-UO-PredictedY) · [UO.PredictedZ](ZH-TW-API-UO-PredictedZ)

### 運動計時器

[UO.GetRunMountTimer](ZH-TW-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](ZH-TW-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](ZH-TW-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](ZH-TW-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](ZH-TW-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](ZH-TW-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](ZH-TW-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](ZH-TW-API-UO-SetWalkUnmountTimer)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.NewMoveXY

[參數、結果及所有場景](ZH-TW-API-UO-NewMoveXY)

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

[參數、結果及所有場景](ZH-TW-API-UO-GetPathArray3D)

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
