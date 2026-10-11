[Українська](API-UO-GetLandscapeTile) · [Русский](RU-API-UO-GetLandscapeTile) · [English](EN-API-UO-GetLandscapeTile) · [Deutsch](DE-API-UO-GetLandscapeTile) · [Français](FR-API-UO-GetLandscapeTile) · [Italiano](IT-API-UO-GetLandscapeTile) · [Español](ES-API-UO-GetLandscapeTile) · [繁體中文](ZH-TW-API-UO-GetLandscapeTile) · [日本語](JA-API-UO-GetLandscapeTile) · [한국어](KO-API-UO-GetLandscapeTile)

# UO.GetLandscapeTile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetLandscapeTile(object? arg0, object? arg1, object? arg2);
```

Lee la tierra de una celda de la tarjeta actual.

## Parámetros

- `x` — Celda X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celda Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

## Valor devuelto

Conjunto de tres tierras int: `[0] graphic` - type; `[1] z` — altitud mundial de la tierra; `[2] flags`: bits bajos de 32 de indicadores de datos de mosaico. Si la tarjeta/loseta no está disponible o no hay tierra, se devuelve una matriz vacía `[]`. Este es un registro plano, no una lista de tres mosaicos.

## Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mostrar el terreno debajo del personaje - guión directo

**Parámetros y flujo de ejecución:**

- x/y se toman de la posición del personaje; map=WorldNum() selecciona el mapa actual.
- La presencia de tres campos se verifica antes de la indexación; tierra[0] - graphic, tierra[1] - Z.

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Comparar la altura de la celda vecina - función de script

**Parámetros y flujo de ejecución:**

- x+1 es una celda vecina, y y el mapa se conservan.
- deltaZ compara terreno y carácter. Esta no es una prueba de pasabilidad: los puentes y la estática se cuentan por separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lea el nombre de la tierra encontrada - clase de escenario

**Parámetros y flujo de ejecución:**

- grupo=0 selecciona terreno; tierra[0] — graphic.
- GetTileName devuelve texto, mientras que GetLandscapeTile devuelve una matriz.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
