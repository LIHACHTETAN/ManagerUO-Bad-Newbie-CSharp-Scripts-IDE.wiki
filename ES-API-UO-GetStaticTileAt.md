[Українська](API-UO-GetStaticTileAt) · [Русский](RU-API-UO-GetStaticTileAt) · [English](EN-API-UO-GetStaticTileAt) · [Deutsch](DE-API-UO-GetStaticTileAt) · [Français](FR-API-UO-GetStaticTileAt) · [Italiano](IT-API-UO-GetStaticTileAt) · [Español](ES-API-UO-GetStaticTileAt) · [繁體中文](ZH-TW-API-UO-GetStaticTileAt) · [日本語](JA-API-UO-GetStaticTileAt) · [한국어](KO-API-UO-GetStaticTileAt)

# UO.GetStaticTileAt

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2);
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2, object? arg3);
```

Devuelve un registro extendido de un único registro sobre el suelo de la celda seleccionada.

## Parámetros

- `x` — Celda X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celda Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.
- `index`: el número de secuencia del registro en los resultados GetStaticTiles, comenzando con 0. Esto no es graphic, ni Z, ni una capa de equipo. En la forma de argumentos 3, el índice ocupa el tercer lugar; en forma de 4 los argumentos se asignan en tercer lugar, el índice en cuarto lugar.

## Valor devuelto

Matriz de campos 11 de un registro; los índices comienzan con 0:

- `[0] kind` — string: "tierra", "estático" o "object".
- `[1] serial` - int: serial elemento dinámico; para tierra/estático es 0.
- `[2] graphic` - int: gráficos type.
- `[3] x`, `[4] y` - int: coordenadas mundiales de la celda.
- `[5] z` - int: la altura de la base en el mundo.
- `[6] hue` - int: color, cerca del suelo 0.
- `[7] flags` - int: bajo 32 bits de indicadores de datos de mosaico.
- `[8] name` - string: nombre de Tiledata.
- `[9] layer` - int: capa de equipo de Tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - int: altura graphic desde los datos del mosaico, cerca del suelo 0; no la coordenada Z.

Una matriz vacía `[]` significa que no hay entrada o que hay una tarjeta/celda inaccesible. Para GetStaticTileAt, un índice negativo/demasiado grande también produce `[]`; El desbordamiento del índice no selecciona la entrada de otra persona.

## Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Lea type, Z y capas por separado: guión directo

**Parámetros y flujo de ejecución:**

- x/y — posición del carácter; la tarjeta se baja y se selecciona automáticamente. Para GetStaticTileAt index=0 significa la primera entrada.
- Los campos [2], [5], [9] tienen significados diferentes; todos se leen solo después de verificar la longitud de 11.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Obtener nombre y altura graphic - función de script

**Parámetros y flujo de ejecución:**

- Se utilizan las mismas coordenadas; GetStaticTileAt lee índice=0.
- mosaico[8] es la cadena del título, mosaico[10] es la dimensión de altura de los datos del mosaico, no la base Z.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Preparar objetivo por type y coordenadas - clase de escenario

**Parámetros y flujo de ejecución:**

- WaitTargetTile recibe graphic, x, y, z de los campos 2…5.
- Esto es sólo una preparación para el próximo objetivo. El ejemplo no activa una herramienta o hechizo. serial=0 para estática no debe pasarse como ID del elemento.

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
