[Українська](API-UO-PMove) · [Русский](RU-API-UO-PMove) · [English](EN-API-UO-PMove) · [Deutsch](DE-API-UO-PMove) · [Français](FR-API-UO-PMove) · [Italiano](IT-API-UO-PMove) · [Español](ES-API-UO-PMove) · [繁體中文](ZH-TW-API-UO-PMove) · [日本語](JA-API-UO-PMove) · [한국어](KO-API-UO-PMove)

# UO.PMove

```csharp
void UO.PMove(object? targetX, object? targetY);
void UO.PMove(object? x, object? y, object? z);
```

PMove は経路探索と移動の終了を待ちます。XY 形式は正確な XY、XYZ は指定高度も要求します。戻り値は void なので実際の座標を比較してください。数値結果には NewMoveXY または MoveXYZ を使用します。暗黙の 30 秒制限はありません。

[UO.LimitMove](JA-API-UO-LimitMove)

## 例

```csharp
int destinationX = UO.GetX() + 1;
int destinationY = UO.GetY();
UO.PMove(destinationX, destinationY);
bool arrived = UO.GetX() == destinationX && UO.GetY() == destinationY;
UO.Print(arrived.ToString());
```

```csharp
int savedLimit = UO.LimitMove();
try
{
    UO.LimitMove(0);
    UO.PMove(5000, 1500, 0);
    UO.Print($"{UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
}
finally
{
    UO.LimitMove(savedLimit);
}
```

`InjectionRuntimeState.LimitMove` → `InjectionApiUO.MoveToCanonical` / `BuildPortablePath` → `ClassicUOInjectionApiBridge.MoveTo` → `Pathfinder.WalkTo`. `NativeFollowController` / `WorldMapController` → `Pathfinder.WalkTo`.


```csharp
bool arrived = WalkTo(UO.GetX() + 1, UO.GetY());
UO.Print(arrived.ToString());

bool WalkTo(int destinationX, int destinationY)
{
    UO.PMove(destinationX, destinationY);
    return UO.GetX() == destinationX && UO.GetY() == destinationY;
}
```

```csharp
var walker = new CoordinateWalker(UO);
bool arrived = walker.Walk(UO.GetX() + 1, UO.GetY(), UO.GetZ());
UO.Print(arrived.ToString());

class CoordinateWalker(ClassicUO.CSharp.CSharpGameApi api)
{
    public bool Walk(int x, int y, int z)
    {
        api.PMove(x, y, z);
        return api.GetX() == x && api.GetY() == y && api.GetZ() == z;
    }
}
```
