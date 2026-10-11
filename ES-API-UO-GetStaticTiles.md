[Українська](API-UO-GetStaticTiles) · [Русский](RU-API-UO-GetStaticTiles) · [English](EN-API-UO-GetStaticTiles) · [Deutsch](DE-API-UO-GetStaticTiles) · [Français](FR-API-UO-GetStaticTiles) · [Italiano](IT-API-UO-GetStaticTiles) · [Español](ES-API-UO-GetStaticTiles) · [繁體中文](ZH-TW-API-UO-GetStaticTiles) · [日本語](JA-API-UO-GetStaticTiles) · [한국어](KO-API-UO-GetStaticTiles)

# UO.GetStaticTiles

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetStaticTiles(object? arg0, object? arg1, object? arg2);
```

Lee entradas sobre el suelo en una celda del mapa actual.

## Parámetros

- `x` — Celda X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celda Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

## Valor devuelto

La matriz es una secuencia plana de int-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. El número de entradas es igual a la longitud de la matriz / 3. Para la notación i, graphic está en `[i*3]`, Z está en `[i*3+1]`, hue está en `[i*3+2]`. Una matriz vacía significa que no hay entradas o que hay una tarjeta/celda inaccesible. Los números de serie y de capa no se devuelven aquí.

## Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.
- El puente actual enumera elementos estáticos, múltiples y mundiales en la cadena de celdas. El nombre del comando no limita el resultado únicamente a las entradas de statics.mul. El orden de la cadena no garantiza la clasificación Z.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Contar registros de celdas: guión directo

**Parámetros y flujo de ejecución:**

- x/y/map selecciona la celda actual.
- La longitud de la matriz es el número de campos. Al dividir por 3 se obtiene el número de entradas.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Recorre graphic y la altura de todas las entradas: función de script

**Parámetros y flujo de ejecución:**

- offset es el índice del primer campo del siguiente triple, aumentado en 3.
- La verificación offset+2 protege todo el registro para que no pueda leerse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lea hue de la primera entrada - clase de script

**Parámetros y flujo de ejecución:**

- x+1 selecciona una celda adyacente.
- mosaicos[2] — color de la primera entrada; Esta no es la tercera ficha.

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
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
