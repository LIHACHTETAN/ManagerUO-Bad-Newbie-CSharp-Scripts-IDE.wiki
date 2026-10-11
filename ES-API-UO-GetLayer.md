[Українська](API-UO-GetLayer) · [Русский](RU-API-UO-GetLayer) · [English](EN-API-UO-GetLayer) · [Deutsch](DE-API-UO-GetLayer) · [Français](FR-API-UO-GetLayer) · [Italiano](IT-API-UO-GetLayer) · [Español](ES-API-UO-GetLayer) · [繁體中文](ZH-TW-API-UO-GetLayer) · [日本語](JA-API-UO-GetLayer) · [한국어](KO-API-UO-GetLayer)

# UO.GetLayer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetLayer();
string UO.GetLayer(object? arg0);
```

## Parámetros

- `id`: serie de un objeto específico o un alias que se puede resolver, por ejemplo, "self", "backpack", "lasttarget" o el nombre guardado por AddObject. El gráfico/type no se transfiere aquí. La forma sin argumentos utiliza self.

## Valor devuelto

string es el nombre de la capa, como "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Se devuelve el primer nombre canónico para el número de capa, por lo que Casco aparece como "Sombrero" y Backpack como "Bpack". Capa 0, elemento desconocido o self indica "No válido". Un número desconocido distinto de cero tiene el formato "0xNN". No es serial, ni graphic, ni la altura Z.

## Comportamiento

- El comando lee los datos locales del cliente. No envía destino y no cambia el objeto en el servidor.
- El número 0 puede ser un valor de datos válido. Verifique la ausencia de un objeto mediante Exists(serial), y no solo por el valor de su propiedad.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Determinar la capa de un objeto en la mano derecha - guión directo

**Parámetros y flujo de ejecución:**

- ObjAtLayer("Rhand") selecciona un elemento en la mano derecha; 0 significa ranura vacía.
- GetLayer recibe serial del elemento encontrado y devuelve la cadena "Rhand".

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Comprobar nombre de capa de mochila: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- id="backpack" — serial de la mochila del personaje actual.
- Se marca el nombre canónico Bpack, no el alias Backpack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Manejar la falta de equipo - Clase de guión

**Parámetros y flujo de ejecución:**

- lastobject debe ser un alias real del elemento.
- No válido significa capa cero. Esto en sí mismo no prueba que falte el artículo: el artículo en la bolsa tampoco está equipado.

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
