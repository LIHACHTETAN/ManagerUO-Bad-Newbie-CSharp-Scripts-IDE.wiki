[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# 움직임

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

캐릭터 이동, 경로 구축, 문, 장애물 및 단계 지연. 물건을 옮기는 명령은 아이템 → Moving 아이템에 있습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Follow | [UO.Follow](KO-API-UO-Follow) - 배경 추적, 거리 및 정지. |
| Move | [UO.Move](KO-API-UO-Move) |
| MoveXY | [UO.MoveXY](KO-API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](KO-API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](KO-API-UO-NewMoveXY) |
| Step | [UO.Step](KO-API-UO-Step) |
| StepQ | [UO.StepQ](KO-API-UO-StepQ) |
| PMove | [UO.PMove](KO-API-UO-PMove) |
| Direction | [UO.Direction](KO-API-UO-Direction) |
| CalcDir | [UO.CalcDir](KO-API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](KO-API-UO-AlwaysRun) |
| 길 찾기 | [UO.GetPathArray](KO-API-UO-GetPathArray) · [UO.GetPathArray3D](KO-API-UO-GetPathArray3D) · [UO.NewMoveXY](KO-API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](KO-API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](KO-API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](KO-API-UO-ClientPath) - 게임 경로가 아닌 클라이언트 폴더 경로입니다. 프로필 및 구성을 참조하세요. |
| Doors | [UO.OpenDoor](KO-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](KO-API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](KO-API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](KO-API-UO-IsWorldCellPassable) · [UO.SetBadLocation](KO-API-UO-SetBadLocation) · [UO.moveThroughNPC](KO-API-UO-moveThroughNPC) · [UO.moveThroughCorner](KO-API-UO-moveThroughCorner) |
| 이동 설정 | [UO.moveCheckStamina](KO-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](KO-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](KO-API-UO-moveHeuristicMult) · [UO.moveTurnCost](KO-API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](KO-API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](KO-API-UO-PredictedX) · [UO.PredictedY](KO-API-UO-PredictedY) · [UO.PredictedZ](KO-API-UO-PredictedZ) |
| 운동 타이머 | [UO.GetRunMountTimer](KO-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](KO-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](KO-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](KO-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](KO-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](KO-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](KO-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](KO-API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 움직임

[UO.Move](KO-API-UO-Move) · [UO.MoveXY](KO-API-UO-MoveXY) · [UO.MoveXYZ](KO-API-UO-MoveXYZ) · [UO.NewMoveXY](KO-API-UO-NewMoveXY) · [UO.Step](KO-API-UO-Step) · [UO.StepQ](KO-API-UO-StepQ) · [UO.PMove](KO-API-UO-PMove) · [UO.MoveOn](KO-API-UO-MoveOn) · [UO.MoveOff](KO-API-UO-MoveOff) · [UO.MoverStop](KO-API-UO-MoverStop) · [UO.CancelMove](KO-API-UO-CancelMove) · [UO.Moving](KO-API-UO-Moving) · [UO.IsMoving](KO-API-UO-IsMoving) · [UO.GetRun](KO-API-UO-GetRun) · [UO.IsRunning](KO-API-UO-IsRunning) · [UO.AlwaysRun](KO-API-UO-AlwaysRun) · [UO.FixWalk](KO-API-UO-FixWalk)

### Direction

[UO.Dir](KO-API-UO-Dir) · [UO.Direction](KO-API-UO-Direction) · [UO.GetDir](KO-API-UO-GetDir) · [UO.GetDirection](KO-API-UO-GetDirection) · [UO.CalcDir](KO-API-UO-CalcDir) · [UO.PredictedDirection](KO-API-UO-PredictedDirection)

### 길찾기

[UO.GetPathArray](KO-API-UO-GetPathArray) · [UO.GetPathArray3D](KO-API-UO-GetPathArray3D) · [UO.AddStep](KO-API-UO-AddStep) · [UO.AddDir](KO-API-UO-AddDir)

### 문

[UO.OpenDoor](KO-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](KO-API-UO-LastStepQUsedDoor)

### 움직임 설정

[UO.moveBetweenTwoCorners](KO-API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](KO-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](KO-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](KO-API-UO-moveHeuristicMult) · [UO.moveOpenDoor](KO-API-UO-moveOpenDoor) · [UO.moveThroughCorner](KO-API-UO-moveThroughCorner) · [UO.moveThroughNPC](KO-API-UO-moveThroughNPC) · [UO.moveTurnCost](KO-API-UO-moveTurnCost)

### 예측됨 X / Y / Z

[UO.PredictedX](KO-API-UO-PredictedX) · [UO.PredictedY](KO-API-UO-PredictedY) · [UO.PredictedZ](KO-API-UO-PredictedZ)

### 이동 타이머

[UO.GetRunMountTimer](KO-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](KO-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](KO-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](KO-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](KO-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](KO-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](KO-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](KO-API-UO-SetWalkUnmountTimer)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.NewMoveXY

[매개변수, 결과 및 모든 시나리오](KO-API-UO-NewMoveXY)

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

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetPathArray3D)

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
