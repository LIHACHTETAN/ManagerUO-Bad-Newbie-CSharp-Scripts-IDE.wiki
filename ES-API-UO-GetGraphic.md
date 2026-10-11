[Українська](API-UO-GetGraphic) · [Русский](RU-API-UO-GetGraphic) · [English](EN-API-UO-GetGraphic) · [Deutsch](DE-API-UO-GetGraphic) · [Français](FR-API-UO-GetGraphic) · [Italiano](IT-API-UO-GetGraphic) · [Español](ES-API-UO-GetGraphic) · [繁體中文](ZH-TW-API-UO-GetGraphic) · [日本語](JA-API-UO-GetGraphic) · [한국어](KO-API-UO-GetGraphic)

# UO.GetGraphic

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? arg0);
```

Lee el graphic de un elemento o el body de un carácter y lo devuelve en texto hexadecimal.

## Parámetros

- `id`: serie de un objeto específico o un alias que se puede resolver, por ejemplo, "self", "backpack", "lasttarget" o el nombre guardado por AddObject. El gráfico/type no se transfiere aquí. La forma sin argumentos utiliza self.

## Valor devuelto

string de la forma "0x0EED" - objeto gráfico type/body. Este no es un ID/serial único. Para un objeto desconocido, el puente devuelve graphic 0, que tiene el formato "0x0000". El comando no devuelve true/false.

## Comportamiento

- El comando lee los datos locales del cliente. No envía destino y no cambia el objeto en el servidor.
- El número 0 puede ser un valor de datos válido. Verifique la ausencia de un objeto mediante Exists(serial), y no solo por el valor de su propiedad.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Verifique type de un elemento encontrado: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- FindType recibe type oro y devuelve serial.
- GetGraphic(serial) devuelve el texto "0x0EED"; las variables item y graphic tienen significados diferentes.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Lee la función de script body de tu personaje

**Parámetros y flujo de ejecución:**

- La forma sin argumentos usa self.
- body es el código para la apariencia del personaje, no su serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

### 3. Pase la lectura graphic a una nueva búsqueda - clase de script

**Parámetros y flujo de ejecución:**

- lastobject—muestra; graphic es una cadena hexadecimal que FindType acepta como type.
- -1 permite cualquier color, backpack especifica el área de búsqueda. sameType es nuevamente serial.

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
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
