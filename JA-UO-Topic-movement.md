[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# 動き

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

キャラクターの動き、パスの構築、ドア、障害物、ステップの遅延。物を動かすためのコマンドはアイテム→Movingアイテムにあります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Follow | [UO.Follow](JA-API-UO-Follow) - 背景追従、距離、停止。 |
| Move | [UO.Move](JA-API-UO-Move) |
| MoveXY | [UO.MoveXY](JA-API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](JA-API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](JA-API-UO-NewMoveXY) |
| Step | [UO.Step](JA-API-UO-Step) |
| StepQ | [UO.StepQ](JA-API-UO-StepQ) |
| PMove | [UO.PMove](JA-API-UO-PMove) |
| Direction | [UO.Direction](JA-API-UO-Direction) |
| CalcDir | [UO.CalcDir](JA-API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](JA-API-UO-AlwaysRun) |
|パスファインディング | [UO.GetPathArray](JA-API-UO-GetPathArray) · [UO.GetPathArray3D](JA-API-UO-GetPathArray3D) ​​· [UO.NewMoveXY](JA-API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](JA-API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](JA-API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](JA-API-UO-ClientPath) - ゲームルートではなく、クライアントフォルダーへのパス。 「プロファイルと設定」を参照してください。 |
| Doors | [UO.OpenDoor](JA-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](JA-API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](JA-API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](JA-API-UO-IsWorldCellPassable) · [UO.SetBadLocation](JA-API-UO-SetBadLocation) · [UO.moveThroughNPC](JA-API-UO-moveThroughNPC) · [UO.moveThroughCorner](JA-API-UO-moveThroughCorner) |
|動作設定 | [UO.moveCheckStamina](JA-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](JA-API-UO-moveExitOnDisconnect) ​​· [UO.moveHeuristicMult](JA-API-UO-moveHeuristicMult) · [UO.moveTurnCost](JA-API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](JA-API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](JA-API-UO-PredictedX) · [UO.PredictedY](JA-API-UO-PredictedY) · [UO.PredictedZ](JA-API-UO-PredictedZ) |
|移動タイマー | [UO.GetRunMountTimer](JA-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](JA-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](JA-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](JA-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](JA-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](JA-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](JA-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](JA-API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 動き

[UO.Move](JA-API-UO-Move) · [UO.MoveXY](JA-API-UO-MoveXY) · [UO.MoveXYZ](JA-API-UO-MoveXYZ) · [UO.NewMoveXY](JA-API-UO-NewMoveXY) · [UO.Step](JA-API-UO-Step) · [UO.StepQ](JA-API-UO-StepQ) · [UO.PMove](JA-API-UO-PMove) · [UO.MoveOn](JA-API-UO-MoveOn) · [UO.MoveOff](JA-API-UO-MoveOff) · [UO.MoverStop](JA-API-UO-MoverStop) · [UO.CancelMove](JA-API-UO-CancelMove) · [UO.Moving](JA-API-UO-Moving) · [UO.IsMoving](JA-API-UO-IsMoving) · [UO.GetRun](JA-API-UO-GetRun) · [UO.IsRunning](JA-API-UO-IsRunning) · [UO.AlwaysRun](JA-API-UO-AlwaysRun) · [UO.FixWalk](JA-API-UO-FixWalk)

### Direction

[UO.Dir](JA-API-UO-Dir) · [UO.Direction](JA-API-UO-Direction) · [UO.GetDir](JA-API-UO-GetDir) · [UO.GetDirection](JA-API-UO-GetDirection) · [UO.CalcDir](JA-API-UO-CalcDir) · [UO.PredictedDirection](JA-API-UO-PredictedDirection)

### 経路探索

[UO.GetPathArray](JA-API-UO-GetPathArray) · [UO.GetPathArray3D](JA-API-UO-GetPathArray3D) · [UO.AddStep](JA-API-UO-AddStep) · [UO.AddDir](JA-API-UO-AddDir)

### ドア

[UO.OpenDoor](JA-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](JA-API-UO-LastStepQUsedDoor)

### 動作設定

[UO.moveBetweenTwoCorners](JA-API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](JA-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](JA-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](JA-API-UO-moveHeuristicMult) · [UO.moveOpenDoor](JA-API-UO-moveOpenDoor) · [UO.moveThroughCorner](JA-API-UO-moveThroughCorner) · [UO.moveThroughNPC](JA-API-UO-moveThroughNPC) · [UO.moveTurnCost](JA-API-UO-moveTurnCost)

### 予測 X / Y / Z

[UO.PredictedX](JA-API-UO-PredictedX) · [UO.PredictedY](JA-API-UO-PredictedY) · [UO.PredictedZ](JA-API-UO-PredictedZ)

### 移動タイマー

[UO.GetRunMountTimer](JA-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](JA-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](JA-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](JA-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](JA-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](JA-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](JA-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](JA-API-UO-SetWalkUnmountTimer)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.NewMoveXY

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-NewMoveXY)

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

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetPathArray3D)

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
