# UO.moveHiddenObstacleRadius

[內部函式與原始程式碼](ZH-TW-Runtime-Movement-Internals#hidden-radius)

[Українська](API-UO-moveHiddenObstacleRadius) · [English](EN-API-UO-moveHiddenObstacleRadius) · [Русский](RU-API-UO-moveHiddenObstacleRadius) · [Deutsch](DE-API-UO-moveHiddenObstacleRadius) · [Français](FR-API-UO-moveHiddenObstacleRadius) · [Italiano](IT-API-UO-moveHiddenObstacleRadius) · [Español](ES-API-UO-moveHiddenObstacleRadius) · [繁體中文](ZH-TW-API-UO-moveHiddenObstacleRadius) · [日本語](JA-API-UO-moveHiddenObstacleRadius) · [한국어](KO-API-UO-moveHiddenObstacleRadius)

```csharp
int UO.moveHiddenObstacleRadius();
int UO.moveHiddenObstacleRadius(int cells);
```

## 參數

- `cells` — 正整數格數。無引數時會讀取半徑。初始值為 10。

## 傳回值

int — 呼叫後的目前半徑。

## 行為

請在移動前設定半徑。從遭拒步伐的起始格起算，搜尋範圍受地圖邊界限制。此命令只修改目前執行個體的設定。

## 內部呼叫

- `InjectionApiUO.Register` → `NumberConversions.ToInt` → `InjectionRuntimeState.MoveHiddenObstacleRadius`
- [`Pathfinder.GetHiddenRecoveryRadius(x, y)`](ZH-TW-Runtime-Movement-Internals#hidden-radius) ← `InjectionRuntimeState.MoveHiddenObstacleRadius`

[引擎呼叫與內部函式](ZH-TW-Runtime-Call-Flow)

## 範例

### 讀取並暫時變更半徑

```csharp
int previousRadius = UO.moveHiddenObstacleRadius();
try
{
    int radius = UO.moveHiddenObstacleRadius(30);
    UO.Print(radius.ToString());
    UO.MoveXY(1200, 930, true, 1, true);
}
finally
{
    UO.moveHiddenObstacleRadius(previousRadius);
}
```

[UO.MoveXY](ZH-TW-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](ZH-TW-UO-Topic-movement#uo-movexyz) · [UO.FollowState](ZH-TW-API-UO-FollowState)
