[Українська](API-UO-ObjAtLayer) · [Русский](RU-API-UO-ObjAtLayer) · [English](EN-API-UO-ObjAtLayer) · [Deutsch](DE-API-UO-ObjAtLayer) · [Français](FR-API-UO-ObjAtLayer) · [Italiano](IT-API-UO-ObjAtLayer) · [Español](ES-API-UO-ObjAtLayer) · [繁體中文](ZH-TW-API-UO-ObjAtLayer) · [日本語](JA-API-UO-ObjAtLayer) · [한국어](KO-API-UO-ObjAtLayer)

# UO.ObjAtLayer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.ObjAtLayer(object? arg0);
```

Encuentra un elemento en la capa especificada del equipo de tu propio personaje.

## Parámetros

- `layer`: un argumento obligatorio: número de capa 1...29 o un nombre de cadena de la lista siguiente. El número 0 y el nombre Inválido dan 0. Se ignoran las mayúsculas y minúsculas y los espacios finales del nombre. Un nombre de cadena desconocido provoca un error de secuencia de comandos; la cadena numérica "1" no reemplaza el número 1.
- `LayerType`: un argumento obligatorio: número de capa 1...29 o un nombre de cadena de la lista siguiente. El número 0 y el nombre Inválido dan 0. Se ignoran las mayúsculas y minúsculas y los espacios finales del nombre. Un nombre de cadena desconocido provoca un error de secuencia de comandos; la cadena numérica "1" no reemplaza el número 1.

## Valor devuelto

La forma numérica devuelve int - serial para el elemento, o 0 para una capa vacía/no válida. El formato de cadena devuelve string del formulario "0x40001001" si se encuentra el elemento; de lo contrario, int 0. Este es el ID del artículo, no el número de capa, graphic/type o la cantidad. ¿Metadatos object? La forma de cadena refleja dos posibles tipos de resultados.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- Se verifican los datos del equipo self. El equipo no abre la bolsa, no se pone el artículo ni envía una solicitud de inspección.
- Los números fuera de 1..29 dan 0 sin conversión de módulo 256; por ejemplo, 257 no puede seleccionar la mano derecha.
- Todas las capas numéricas y nombres de cadenas admitidos:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Elemento a la derecha por nombre de capa: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- Rhand selecciona la capa 1. Si tiene éxito, la mano es una cadena hexadecimal; en caso de ausencia, el número 0.
- Convert.ToString le permite generar ambos tipos posibles. El resultado no puede tomarse como el graphic del arma.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Propiedades de elementos y capas numéricas: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El número 2 selecciona TwoHanded. Este formulario siempre devuelve int.
- Exists comprueba que el elemento esté disponible para leer sus propiedades. GetGraphic devuelve un type separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Obtenga la mochila y verifique si hay una capa no válida: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 21—capa Backpack; El resultado 0 es posible antes de cargar el equipo.
- 257 está fuera de la lista y siempre da 0. Esta no es una designación alternativa para la capa 1.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```
