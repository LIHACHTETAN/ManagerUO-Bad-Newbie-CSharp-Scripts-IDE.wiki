# UO.moveHiddenObstacleRadius

[Funzioni interne e codice sorgente](IT-Runtime-Movement-Internals#hidden-radius)

[Українська](API-UO-moveHiddenObstacleRadius) · [English](EN-API-UO-moveHiddenObstacleRadius) · [Русский](RU-API-UO-moveHiddenObstacleRadius) · [Deutsch](DE-API-UO-moveHiddenObstacleRadius) · [Français](FR-API-UO-moveHiddenObstacleRadius) · [Italiano](IT-API-UO-moveHiddenObstacleRadius) · [Español](ES-API-UO-moveHiddenObstacleRadius) · [繁體中文](ZH-TW-API-UO-moveHiddenObstacleRadius) · [日本語](JA-API-UO-moveHiddenObstacleRadius) · [한국어](KO-API-UO-moveHiddenObstacleRadius)

```csharp
int UO.moveHiddenObstacleRadius();
int UO.moveHiddenObstacleRadius(int cells);
```

## Parametri

- `cells` — Un numero intero positivo di caselle. Senza argomenti, il comando legge il raggio. Il valore iniziale è 10.

## Valore restituito

int — Il raggio corrente dopo la chiamata.

## Comportamento

Imposta il raggio prima di spostarti. Si misura dalla casella di partenza del passo rifiutato. Il motore rispetta i confini della mappa. Il comando modifica l’impostazione dell’esecuzione corrente.

## Chiamate interne

- `InjectionApiUO.Register` → `NumberConversions.ToInt` → `InjectionRuntimeState.MoveHiddenObstacleRadius`
- [`Pathfinder.GetHiddenRecoveryRadius(x, y)`](IT-Runtime-Movement-Internals#hidden-radius) ← `InjectionRuntimeState.MoveHiddenObstacleRadius`

[Chiamate del motore e funzioni interne](IT-Runtime-Call-Flow)

## Esempi

### Leggere e modificare temporaneamente il raggio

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

### Leggere il raggio attuale

```csharp
int radius = UO.moveHiddenObstacleRadius();
UO.Print(radius.ToString());
```

### Aumentare il raggio ad almeno 16 caselle

```csharp
const int minimumRadius = 16;
int radius = UO.moveHiddenObstacleRadius();
if (radius < minimumRadius)
{
    radius = UO.moveHiddenObstacleRadius(minimumRadius);
}
UO.Print(radius.ToString());
```

[UO.MoveXY](IT-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](IT-UO-Topic-movement#uo-movexyz) · [UO.FollowState](IT-API-UO-FollowState)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

Estratto del codice sorgente `InjectionApiUO.cs`.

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

- **Chiama o usa** · `InjectionRuntimeState.MoveHiddenObstacleRadius` → `Pathfinder.CreateHiddenRecovery` → `Pathfinder.GetHiddenRecoveryRadius`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
