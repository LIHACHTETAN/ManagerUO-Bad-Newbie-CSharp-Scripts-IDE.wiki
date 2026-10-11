[Українська](API-UO-GetStaticTileData) · [Русский](RU-API-UO-GetStaticTileData) · [English](EN-API-UO-GetStaticTileData) · [Deutsch](DE-API-UO-GetStaticTileData) · [Français](FR-API-UO-GetStaticTileData) · [Italiano](IT-API-UO-GetStaticTileData) · [Español](ES-API-UO-GetStaticTileData) · [繁體中文](ZH-TW-API-UO-GetStaticTileData) · [日本語](JA-API-UO-GetStaticTileData) · [한국어](KO-API-UO-GetStaticTileData)

# UO.GetStaticTileData

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetStaticTileData(object? arg0);
```

Lee la entrada de referencia extendida estática graphic de Tiledata.

## Parámetros

- `Tile` es una entrada Gráfico/type, no serial ni un índice dentro de una celda. La tabla estática se selecciona por el propio nombre del comando.

## Valor devuelto

Matriz de campos 17 para graphic válido. Todos los campos int excepto el nombre (string):

- `[0] graphic` — graphic/type registros.
- `[1] flags`: bits de bandera 32 de orden inferior.
- `[2] name`: nombre de Tiledata (string).
- `[3] weight`: peso de los datos del mosaico.
- `[4] layer` — número de capa de equipo.
- `[5] count` es el campo Count de Tiledata, no la cantidad de elementos en el mundo.
- Animaciones `[6] animId` - ID.
- `[7] hue` — hue de Tiledata.
- `[8] lightIndex` — índice de la fuente de luz.
- `[9] height` - altura graphic, no altura mundial Z.
- `[10] wet` — 1 si se instala húmedo, en caso contrario 0.
- `[11] impassable` — 1 si es intransitable, en caso contrario 0.
- `[12] surface` — 1 si es superficie, en caso contrario 0.
- `[13] foliage` — 1 si es follaje, en caso contrario 0.
- `[14] door` — 1 si es puerta, en caso contrario 0.
- `[15] wall` — 1 si es pared, en caso contrario 0.
- `[16] container` — 1 si es contenedor, en caso contrario 0.

Para un graphic no válido no hay propiedades de referencia: se devuelve una matriz corta `[переданный graphic, 0, ""]`. Verifique la extensión completa antes de leer las propiedades. Este no es un registro de Pascal ni una lista de objetos.

## Comportamiento

- El comando lee datos de mosaicos y no requiere un elemento con ese graphic en el mundo. Las banderas describen el recurso; el resultado no reemplaza una verificación de ruta completa.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer nombre de entrada - guión directo

**Parámetros y flujo de ejecución:**

- El mosaico es el número graphic de la tabla seleccionada.
- data[2] contiene el nombre. La verificación de longitud separa una entrada completa de una entrada corta de un graphic no válido.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Verificar indicador booleano individual: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- data[11] es un campo separado e intransitable: 1 (condición cumplida), 0 (condición no cumplida).
- Esta verificación no tiene en cuenta otros objetos en la celda ni las habilidades del personaje.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Imprimir graphic y la máscara de bandera general - clase de script

**Parámetros y flujo de ejecución:**

- data[0] repite el graphic transmitido, data[1] es una máscara de bandera general.
- La máscara puede contener varios bits al mismo tiempo; su valor numérico no es serial.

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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
