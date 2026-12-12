# UO.moveHiddenObstacleRadius

[Internal functions and their source](EN-Runtime-Movement-Internals#hidden-radius)

[Українська](API-UO-moveHiddenObstacleRadius) · [English](EN-API-UO-moveHiddenObstacleRadius) · [Русский](RU-API-UO-moveHiddenObstacleRadius) · [Deutsch](DE-API-UO-moveHiddenObstacleRadius) · [Français](FR-API-UO-moveHiddenObstacleRadius) · [Italiano](IT-API-UO-moveHiddenObstacleRadius) · [Español](ES-API-UO-moveHiddenObstacleRadius) · [繁體中文](ZH-TW-API-UO-moveHiddenObstacleRadius) · [日本語](JA-API-UO-moveHiddenObstacleRadius) · [한국어](KO-API-UO-moveHiddenObstacleRadius)

```csharp
int UO.moveHiddenObstacleRadius();
int UO.moveHiddenObstacleRadius(int cells);
```

## Parameters

- `cells` — A positive whole number of tiles. Call with no arguments to read the radius. The initial value is 10.

## Return value

int — The current radius after the call.

## Behavior

Set the radius before starting movement. It is measured from the tile where the rejected step began. The engine limits the search to the map bounds. The command only changes the current run's setting.

## Internal calls

- `InjectionApiUO.Register` → `NumberConversions.ToInt` → `InjectionRuntimeState.MoveHiddenObstacleRadius`
- [`Pathfinder.GetHiddenRecoveryRadius(x, y)`](EN-Runtime-Movement-Internals#hidden-radius) ← `InjectionRuntimeState.MoveHiddenObstacleRadius`

[Engine calls and internal functions](EN-Runtime-Call-Flow)

## Examples

### Read and temporarily change the radius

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

[UO.MoveXY](EN-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](EN-UO-Topic-movement#uo-movexyz) · [UO.FollowState](EN-API-UO-FollowState)
