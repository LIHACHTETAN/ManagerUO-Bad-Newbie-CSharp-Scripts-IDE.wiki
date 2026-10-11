[Українська](API-UO-GetPrice) · [Русский](RU-API-UO-GetPrice) · [English](EN-API-UO-GetPrice) · [Deutsch](DE-API-UO-GetPrice) · [Français](FR-API-UO-GetPrice) · [Italiano](IT-API-UO-GetPrice) · [Español](ES-API-UO-GetPrice) · [繁體中文](ZH-TW-API-UO-GetPrice) · [日本語](JA-API-UO-GetPrice) · [한국어](KO-API-UO-GetPrice)

# UO.GetPrice

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetPrice(object? arg0);
```

Lee el Artículo.Precio conocido por el cliente para el artículo serial.

## Parámetros

- `ObjID` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

## Valor devuelto

int: conversión no verificada de uint Item.Price a int. Un elemento faltante da 0; los precios superiores a 2147483647 se muestran como int negativos.

## Comportamiento

- El equipo no solicita una propuesta de proveedor. El valor depende de los datos recibidos previamente por el cliente. Cero puede indicar un precio desconocido/cero o la ausencia de un artículo; para probar un objeto use Exists.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Precio del artículo seleccionado - guión directo

**Parámetros y flujo de ejecución:**

- El resultado es un Item.Price almacenado en caché.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Cero serial – función de script

**Parámetros y flujo de ejecución:**

- Un elemento faltante da 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

### 3. Resumen de precios: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Sólo una nueva llamada relee el modelo; la pausa en sí no exige un precio.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
