# UO.moveHiddenObstacleRadius

[Funciones internas y código fuente](ES-Runtime-Movement-Internals#hidden-radius)

[Українська](API-UO-moveHiddenObstacleRadius) · [English](EN-API-UO-moveHiddenObstacleRadius) · [Русский](RU-API-UO-moveHiddenObstacleRadius) · [Deutsch](DE-API-UO-moveHiddenObstacleRadius) · [Français](FR-API-UO-moveHiddenObstacleRadius) · [Italiano](IT-API-UO-moveHiddenObstacleRadius) · [Español](ES-API-UO-moveHiddenObstacleRadius) · [繁體中文](ZH-TW-API-UO-moveHiddenObstacleRadius) · [日本語](JA-API-UO-moveHiddenObstacleRadius) · [한국어](KO-API-UO-moveHiddenObstacleRadius)

```csharp
int UO.moveHiddenObstacleRadius();
int UO.moveHiddenObstacleRadius(int cells);
```

## Parámetros

- `cells` — Un número entero positivo de casillas. Sin argumentos, el comando lee el radio. El valor inicial es 10.

## Valor devuelto

int — El radio actual después de la llamada.

## Comportamiento

Configura el radio antes de moverte. Se mide desde la casilla de origen del paso rechazado. El motor respeta los límites del mapa. El comando cambia el ajuste de la ejecución actual.

## Llamadas internas

- `InjectionApiUO.Register` → `NumberConversions.ToInt` → `InjectionRuntimeState.MoveHiddenObstacleRadius`
- [`Pathfinder.GetHiddenRecoveryRadius(x, y)`](ES-Runtime-Movement-Internals#hidden-radius) ← `InjectionRuntimeState.MoveHiddenObstacleRadius`

[Llamadas del motor y funciones internas](ES-Runtime-Call-Flow)

## Ejemplos

### Leer y cambiar temporalmente el radio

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

[UO.MoveXY](ES-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](ES-UO-Topic-movement#uo-movexyz) · [UO.FollowState](ES-API-UO-FollowState)
