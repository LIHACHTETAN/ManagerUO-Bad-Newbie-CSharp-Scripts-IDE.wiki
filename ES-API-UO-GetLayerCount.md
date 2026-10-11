[Українська](API-UO-GetLayerCount) · [Русский](RU-API-UO-GetLayerCount) · [English](EN-API-UO-GetLayerCount) · [Deutsch](DE-API-UO-GetLayerCount) · [Français](FR-API-UO-GetLayerCount) · [Italiano](IT-API-UO-GetLayerCount) · [Español](ES-API-UO-GetLayerCount) · [繁體中文](ZH-TW-API-UO-GetLayerCount) · [日本語](JA-API-UO-GetLayerCount) · [한국어](KO-API-UO-GetLayerCount)

# UO.GetLayerCount

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetLayerCount(object? arg0, object? arg1, object? arg2);
```

Cuenta registros de geometría no terrestre en una celda.

## Parámetros

- `X` — Coordenada mundial X de la celda del mapa actual, no la posición en el gump.
- `Y` — Coordenada mundial Y de la celda del mapa actual.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.

## Valor devuelto

int — número de triples graphic/Z/hue recibidos por GetStaticTiles. En el cliente actual, se tienen en cuenta Estático, Múltiple y Artículo: varios registros de la misma altura se cuentan por separado. Un cuadrado vacío/otra carta da 0. Este no es el número de capa de equipo, el número de pisos, el número de alturas únicas o bool.

## Comportamiento

- El comando lee el mapa local y no activa movimiento ni objetivo. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Nulo graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.
- La composición corresponde a ReadStaticsXY, no a GetLayer o ObjAtLayer. Este cliente incluye elementos dinámicos y piezas múltiples.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Contar registros bajo un carácter - guión directo

**Parámetros y flujo de ejecución:**

- recuento: número de registros de celda; 1 significa una entrada, no un éxito lógico.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

### 2. Verificar celda adyacente - función de script

**Parámetros y flujo de ejecución:**

- La ausencia de registros no prueba el paso de tierra. La presencia de una grabación tampoco prueba que se trate de una pared.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Comparar el contenido de dos capas de mapa: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se verifican las celdas actuales y vecinas en el mismo mundo. El número de capas no es su altura o graphic.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```
