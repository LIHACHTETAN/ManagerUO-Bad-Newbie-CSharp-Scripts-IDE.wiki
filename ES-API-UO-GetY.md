[Українська](API-UO-GetY) · [Русский](RU-API-UO-GetY) · [English](EN-API-UO-GetY) · [Deutsch](DE-API-UO-GetY) · [Français](FR-API-UO-GetY) · [Italiano](IT-API-UO-GetY) · [Español](ES-API-UO-GetY) · [繁體中文](ZH-TW-API-UO-GetY) · [日本語](JA-API-UO-GetY) · [한국어](KO-API-UO-GetY)

# UO.GetY

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GetY();
int UO.GetY(object? arg0);
```

Lee el campo Y del objeto cargado o carácter actual.

## Parámetros

- `id` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.
- `ObjID` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.

## Valor devuelto

int es la coordenada Y. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

## Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Marque Exists y las condiciones de una acción en particular.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. El artículo dentro del contenedor tiene una posición X/Y dentro del chicle; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

## Ejemplo .csx

```csharp
int y = UO.GetY();
UO.Print($"Y = {y}");
```

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Lea su coordenada - guión directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- La posición contiene la coordenada Y, no serial.

```csharp
var position = UO.GetY();
UO.Print("Y: " + Convert.ToString(position));
```

### 2. Comparar con el carácter seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe apuntar al personaje o elemento cargado en el suelo.
- delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser negativo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetY(other) - UO.GetY();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Recuerde señalar y comparar más tarde - clase de script

**Parámetros y flujo de ejecución:**

- id="self" es una forma explícita de selección de caracteres. UO.Wait=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje Y. Aquí no se tienen en cuenta los cambios en el otro eje ni la rotación.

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
        var before = UO.GetY("self");
        await Delay(500);
        var after = UO.GetY("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
