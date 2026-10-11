[Українська](API-UO-GetTileFlags) · [Русский](RU-API-UO-GetTileFlags) · [English](EN-API-UO-GetTileFlags) · [Deutsch](DE-API-UO-GetTileFlags) · [Français](FR-API-UO-GetTileFlags) · [Italiano](IT-API-UO-GetTileFlags) · [Español](ES-API-UO-GetTileFlags) · [繁體中文](ZH-TW-API-UO-GetTileFlags) · [日本語](JA-API-UO-GetTileFlags) · [한국어](KO-API-UO-GetTileFlags)

# UO.GetTileFlags

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetTileFlags(object? arg0, object? arg1);
```

Lee la máscara de bits de propiedad graphic de la entrada de datos de mosaico.

## Parámetros

- `group` - 0 - mesa de tierra; 1 — tabla de estática graphic. La implementación considera cualquier grupo no nulo como una segunda tabla; utilice 0 o 1.
- `tileId`: entradas gráficas/type en mosaicos, generalmente el número entero 0…65535. Este no es el serial de un objeto o un índice de estática dentro de una celda.

## Valor devuelto

int: bits bajos 32 de indicadores de datos de mosaico. El conjunto de bits más significativo da como resultado un número de signo negativo. 0 significa la ausencia de estas banderas o tileId no válido; Esto no es un signo independiente de error y no es un bool. Se pueden configurar varias propiedades al mismo tiempo.

## Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic, no del estado actual de un elemento en particular.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer propiedad de estática conocida graphic - script directo

**Parámetros y flujo de ejecución:**

- group=1 selecciona datos de mosaicos estáticos; tileId=0x0CCA - graphic árbol.
- el valor contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Leer propiedad graphic de un elemento encontrado - función de script

**Parámetros y flujo de ejecución:**

- FindType devuelve serial. GetType lo convierte en numérico graphic.
- group=1 se usa para artículos; en tileId graphic se transmite, no el elemento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Leer la propiedad del terreno bajo el personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 selecciona datos de mosaicos de terreno. Para GetTileLayer/GetTileHeight el terreno da 0.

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
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
