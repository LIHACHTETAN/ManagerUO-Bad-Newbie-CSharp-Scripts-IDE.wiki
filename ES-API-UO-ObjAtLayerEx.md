[Українська](API-UO-ObjAtLayerEx) · [Русский](RU-API-UO-ObjAtLayerEx) · [English](EN-API-UO-ObjAtLayerEx) · [Deutsch](DE-API-UO-ObjAtLayerEx) · [Français](FR-API-UO-ObjAtLayerEx) · [Italiano](IT-API-UO-ObjAtLayerEx) · [Español](ES-API-UO-ObjAtLayerEx) · [繁體中文](ZH-TW-API-UO-ObjAtLayerEx) · [日本語](JA-API-UO-ObjAtLayerEx) · [한국어](KO-API-UO-ObjAtLayerEx)

# UO.ObjAtLayerEx

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.ObjAtLayerEx(object? arg0, object? arg1);
```

Lee un elemento/contenedor en la capa especificada para el carácter cargado especificado.

## Parámetros

- `LayerType` — Número numérico de la capa 1...29. Acepta un número entero o una cadena numérica, como 26 o "0x1A". Los nombres de cadenas Rhand/ShopBuyRestock y las constantes de capa desnuda no se convierten a números aquí. Utilice un número.
- `PlayerID`: serie de caracteres/mobile, un número, una cadena hexadecimal o un nombre de objeto que se puede resolver, como "self"/"lasttarget". El gráfico/type del artículo o ID del propio contenedor no son adecuados.

## Valor devuelto

int: serial del artículo/contenedor en la capa o 0 si la capa está vacía/desconocida, el número no es válido o no hay ningún Móvil cargado. Esto no es un bool ni un número de capa.

## Comportamiento

- La lectura es local, sin target, compra, apertura de contenedores y solicitud de red.
- Se comprueba el rango 1..29. La conversión de un parámetro de cadena inadecuado puede provocar un error; No se debe pasar un nombre de capa arbitrario en lugar de un número.
- Hay un UO.ObjAtLayer separado disponible para un carácter personalizado con un nombre de capa de cadena. No confunda la capa con world Z, el índice estático o la coordenada gump.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Recibir un contenedor de tienda y enumerar productos: guión directo

**Parámetros y flujo de ejecución:**

- LayerType=26; ID del jugador=proveedor; tienda - contenedor serial. Para GetContent se pasa la tienda, no el número de capa.
- La matriz está indexada desde 0 hasta la longitud menos 1. Cada elemento es serial. Una matriz vacía significa que no hay elementos inmediatos cargados; la compra no se cumple.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Seleccione los productos del graphic deseado y cuente las unidades - función de script

**Parámetros y flujo de ejecución:**

- wantedType es graphic y el artículo es ID de un artículo individual. pilas cuenta registros/pilas; unidades suma el número que hay en ellas.
- Esta es una lectura de la cantidad ya recibida, no del saldo garantizado por una compra futura. No hay ningún precio especificado aquí.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Compare tres capas de tienda mediante el procedimiento completo: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- ShowVendorLayer se declara en su totalidad. proveedor: ID NPC, layerNumber - 26/27/28, título: solo firma.
- Es posible que el cliente desconozca los contenedores. 0 se verifica antes de GetContent: un GetContent(0) explícito significaría solicitar elementos en el terreno, lo cual no es necesario aquí.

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
