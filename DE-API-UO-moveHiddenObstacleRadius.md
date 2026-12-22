# UO.moveHiddenObstacleRadius

[Interne Funktionen und Quellcode](DE-Runtime-Movement-Internals#hidden-radius)

[Українська](API-UO-moveHiddenObstacleRadius) · [English](EN-API-UO-moveHiddenObstacleRadius) · [Русский](RU-API-UO-moveHiddenObstacleRadius) · [Deutsch](DE-API-UO-moveHiddenObstacleRadius) · [Français](FR-API-UO-moveHiddenObstacleRadius) · [Italiano](IT-API-UO-moveHiddenObstacleRadius) · [Español](ES-API-UO-moveHiddenObstacleRadius) · [繁體中文](ZH-TW-API-UO-moveHiddenObstacleRadius) · [日本語](JA-API-UO-moveHiddenObstacleRadius) · [한국어](KO-API-UO-moveHiddenObstacleRadius)

```csharp
int UO.moveHiddenObstacleRadius();
int UO.moveHiddenObstacleRadius(int cells);
```

## Parameter

- `cells` — Eine positive ganze Anzahl von Feldern. Ohne Argument liest der Befehl den Radius. Der Anfangswert ist 10.

## Rückgabewert

int — Der aktuelle Radius nach dem Aufruf.

## Verhalten

Lege den Radius vor der Bewegung fest. Er wird vom Startfeld des abgelehnten Schritts gemessen. Die Suche bleibt innerhalb der Kartengrenzen. Der Befehl ändert die Einstellung des aktuellen Laufs.

## Interne Aufrufe

- `InjectionApiUO.Register` → `NumberConversions.ToInt` → `InjectionRuntimeState.MoveHiddenObstacleRadius`
- [`Pathfinder.GetHiddenRecoveryRadius(x, y)`](DE-Runtime-Movement-Internals#hidden-radius) ← `InjectionRuntimeState.MoveHiddenObstacleRadius`

[Engine-Aufrufe und interne Funktionen](DE-Runtime-Call-Flow)

## Beispiele

### Radius lesen und vorübergehend ändern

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

### Aktuellen Radius abfragen

```csharp
int radius = UO.moveHiddenObstacleRadius();
UO.Print(radius.ToString());
```

### Radius auf mindestens 16 Felder erhöhen

```csharp
const int minimumRadius = 16;
int radius = UO.moveHiddenObstacleRadius();
if (radius < minimumRadius)
{
    radius = UO.moveHiddenObstacleRadius(minimumRadius);
}
UO.Print(radius.ToString());
```

[UO.MoveXY](DE-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](DE-UO-Topic-movement#uo-movexyz) · [UO.FollowState](DE-API-UO-FollowState)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

Ausschnitt aus dem Quellcode `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.moveHiddenObstacleRadius", 0,
                _ => new InjectionValue(state.MoveHiddenObstacleRadius), Array.Empty<string>(),
                new[] { "STATE -> InjectionRuntimeState.MoveHiddenObstacleRadius; default 10" },
                InjectionValueKind.Integer));
            metadata.Add(new NativeSubrutineDefinition("UO.moveHiddenObstacleRadius", 1,
                values =>
                {
                    int cells = NumberConversions.ToInt(values[0]);
                    if (cells <= 0)
                        throw new NativeSubrutineException("UO.moveHiddenObstacleRadius requires a positive radius in tiles.");
                    state.MoveHiddenObstacleRadius = cells;
                    return new InjectionValue(cells);
                }, new[] { "cells" },
                new[] { "STATE -> InjectionRuntimeState.MoveHiddenObstacleRadius; radius from the rejected step's origin" },
                InjectionValueKind.Integer));
```

- **Ruft auf oder verwendet** · `InjectionRuntimeState.MoveHiddenObstacleRadius` → `Pathfinder.CreateHiddenRecovery` → `Pathfinder.GetHiddenRecoveryRadius`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
