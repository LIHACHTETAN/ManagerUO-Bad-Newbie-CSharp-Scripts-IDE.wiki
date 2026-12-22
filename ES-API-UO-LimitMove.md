[Українська](API-UO-LimitMove) · [Русский](RU-API-UO-LimitMove) · [English](EN-API-UO-LimitMove) · [Deutsch](DE-API-UO-LimitMove) · [Français](FR-API-UO-LimitMove) · [Italiano](IT-API-UO-LimitMove) · [Español](ES-API-UO-LimitMove) · [繁體中文](ZH-TW-API-UO-LimitMove) · [日本語](JA-API-UO-LimitMove) · [한국어](KO-API-UO-LimitMove)

# UO.LimitMove

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-limitmove)

```csharp
int UO.LimitMove();
int UO.LimitMove(object? distance);
```

UO.LimitMove() devuelve la distancia máxima al destino en casillas. UO.LimitMove(distance) la cambia y devuelve el nuevo valor. Valor inicial: 2000. Cero elimina el límite; un valor negativo produce un error sin cambiar el ajuste.

La distancia es max(abs(targetX-startX), abs(targetY-startY)). Mide el destino indicado, no la longitud de un desvío. Los argumentos explícitos maxDistance, maxSteps y timeout siguen vigentes.

El límite cubre MoveXY, MoveXYZ, Follow, GetPathArray/GetPathArray3D y los desplazamientos desde el mapa de Manager. Los datos del mapa se cargan con o sin ventana del juego. Hace falta una sesión activa; las paredes y los límites del mapa siguen vigentes.

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

## Ejemplos

```csharp
int previousLimit = UO.LimitMove();
UO.LimitMove(2000);
UO.Print(UO.LimitMove().ToString());
```


```csharp
int previousLimit = UO.LimitMove();
try
{
    UO.LimitMove(6000);
    var route = UO.GetPathArray(5000, 1500, true, 1);
    UO.Print(route.Length.ToString());
}
finally
{
    UO.LimitMove(previousLimit);
}
```

## Funciones internas

`InjectionRuntimeState.LimitMove` → `InjectionApiUO.MoveToCanonical` / `BuildPortablePath` → `ClassicUOInjectionApiBridge.MoveTo` → `Pathfinder.WalkTo`. `NativeFollowController` / `WorldMapController` → `Pathfinder.WalkTo`.

UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.


```csharp
int savedLimit = UO.LimitMove();
try
{
    int applied = ApplyLimit(6000);
    UO.Print(applied.ToString());
}
finally { UO.LimitMove(savedLimit); }

int ApplyLimit(int distance)
{
    if (distance < 0) throw new ArgumentOutOfRangeException(nameof(distance));
    return UO.LimitMove(distance);
}
```

```csharp
UO.Print(new MovementLimits(UO).Current().ToString());

class MovementLimits(ClassicUO.CSharp.CSharpGameApi api)
{
    public int Current() => api.LimitMove();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

Extracto del código fuente `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            for (int arity = 0; arity <= 1; arity++)
            {
                int count = arity;
                metadata.Add(new NativeSubrutineDefinition("UO.LimitMove", count,
                    values =>
                    {
                        if (count != 0)
                        {
                            int limit = NumberConversions.ToInt(values[0]);
                            if (limit < 0) throw new NativeSubrutineException("UO.LimitMove requires a non-negative tile distance; 0 means unlimited.");
                            state.LimitMove = limit;
                        }
                        return new InjectionValue(state.LimitMove);
                    }, count == 0 ? Array.Empty<string>() : new[] { "distance" },
                    new[] { "STATE -> InjectionRuntimeState.LimitMove; default 2000; 0 disables the distance bound",
                        "RESULT -> current maximum Chebyshev distance to a movement/pathfinding destination" }, InjectionValueKind.Integer));
            }
```

- **Llama o utiliza** · `InjectionRuntimeState.LimitMove` → `InjectionApiUO.MoveToCanonical` → `NativeFollowController.Start` → `NativeFollowController.StartAt` → `Pathfinder.WalkTo`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
