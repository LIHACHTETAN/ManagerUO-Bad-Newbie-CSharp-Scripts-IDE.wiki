[Українська](API-UO-ClearFigures) · [Русский](RU-API-UO-ClearFigures) · [English](EN-API-UO-ClearFigures) · [Deutsch](DE-API-UO-ClearFigures) · [Français](FR-API-UO-ClearFigures) · [Italiano](IT-API-UO-ClearFigures) · [Español](ES-API-UO-ClearFigures) · [繁體中文](ZH-TW-API-UO-ClearFigures) · [日本語](JA-API-UO-ClearFigures) · [한국어](KO-API-UO-ClearFigures)

# UO.ClearFigures

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ClearFigures();
```

Elimina todas las formas de mapas personalizados y sus entradas de tiempo de ejecución.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Borra WorldMapGump.ClearYokoMapFigures y estado.MapFigures. El mapa base y UserStatics no se modifican.
- ClearYokoMapFigures borra la colección estática en progreso de WorldMapGump, luego el comando borra MapFigures de su estado de tiempo de ejecución. Este alcance de limpieza está determinado por la colección general de clientes, no solo por el nombre del script de llamada.
- Se conservan las etiquetas de mapas personalizadas habituales (userMarkers.usr).

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina todas las formas de mapas personalizados y sus entradas de tiempo de ejecución.

```csharp
UO.ClearFigures();
```

### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Cree una forma local para el mapa actual y luego elimine todas las formas personalizadas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```
