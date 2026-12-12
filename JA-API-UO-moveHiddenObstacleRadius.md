# UO.moveHiddenObstacleRadius

[内部関数の役割とソースコード](JA-Runtime-Movement-Internals#hidden-radius)

[Українська](API-UO-moveHiddenObstacleRadius) · [English](EN-API-UO-moveHiddenObstacleRadius) · [Русский](RU-API-UO-moveHiddenObstacleRadius) · [Deutsch](DE-API-UO-moveHiddenObstacleRadius) · [Français](FR-API-UO-moveHiddenObstacleRadius) · [Italiano](IT-API-UO-moveHiddenObstacleRadius) · [Español](ES-API-UO-moveHiddenObstacleRadius) · [繁體中文](ZH-TW-API-UO-moveHiddenObstacleRadius) · [日本語](JA-API-UO-moveHiddenObstacleRadius) · [한국어](KO-API-UO-moveHiddenObstacleRadius)

```csharp
int UO.moveHiddenObstacleRadius();
int UO.moveHiddenObstacleRadius(int cells);
```

## パラメーター

- `cells` — 正の整数でマス数を指定します。引数なしでは半径を読み取ります。初期値は 10 です。

## 戻り値

int — 呼び出し後の現在の半径です。

## 動作

移動前に半径を設定します。拒否された移動の出発マスから数え、検索範囲はマップ内に限られます。このコマンドは現在の実行の設定を変更します。

## 内部呼び出し

- `InjectionApiUO.Register` → `NumberConversions.ToInt` → `InjectionRuntimeState.MoveHiddenObstacleRadius`
- [`Pathfinder.GetHiddenRecoveryRadius(x, y)`](JA-Runtime-Movement-Internals#hidden-radius) ← `InjectionRuntimeState.MoveHiddenObstacleRadius`

[エンジンの呼び出しと内部関数](JA-Runtime-Call-Flow)

## 使用例

### 半径を読み取り、一時的に変更する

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

[UO.MoveXY](JA-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](JA-UO-Topic-movement#uo-movexyz) · [UO.FollowState](JA-API-UO-FollowState)
