[Українська](API-UO-GetAutoBuyDelay) · [Русский](RU-API-UO-GetAutoBuyDelay) · [English](EN-API-UO-GetAutoBuyDelay) · [Deutsch](DE-API-UO-GetAutoBuyDelay) · [Français](FR-API-UO-GetAutoBuyDelay) · [Italiano](IT-API-UO-GetAutoBuyDelay) · [Español](ES-API-UO-GetAutoBuyDelay) · [繁體中文](ZH-TW-API-UO-GetAutoBuyDelay) · [日本語](JA-API-UO-GetAutoBuyDelay) · [한국어](KO-API-UO-GetAutoBuyDelay)

# UO.GetAutoBuyDelay

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetAutoBuyDelay();
```

Lee el retraso de compra automático actual desde el perfil del cliente.

## Parámetros

No hay parámetros.

## Valor devuelto

int: retraso actual en milisegundos. Los valores escritos por el configurador están limitados a 0…65535. 0 significa que no hay demora adicional; esto no es un error. Si no hay ningún perfil cargado, se devuelve 3. La lectura no devuelve la cantidad del artículo ni confirma la transacción.

## Comportamiento

- La configuración es general para el perfil actual: los cambios en otro script o UI serán visibles la próxima vez que lo lea. Cero es una configuración válida, no una señal de que faltan datos ni una razón para devolver el caché de script anterior.
- El valor predeterminado es 3 ms. Después de enviar una operación automática, el administrador establece la hora para la siguiente operación permitida. Las listas de proveedores que llegaron antes no se procesan con este pase; getter no activa una espera y no envía una compra/venta por sí mismo.
- Esto no es un retraso de MassMove, Drag/Drop ni operaciones manuales. El nuevo valor se aplica al programar el próximo retraso; el momento ya asignado no se recalcula.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mostrar el retraso actual - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. retraso: tiempo en milisegundos.
- El valor refleja el perfil en el momento de la llamada. La var guardada no se actualizará más adelante.

```csharp
var delay = UO.GetAutoBuyDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2. Cambiar configuración y leer valor limitado - función de script

**Parámetros y flujo de ejecución:**

- el emisor obtiene 70000 ms; el máximo permitido es 65535. El ejemplo cambia la configuración del perfil.
- real debe contener 65535 cuando se carga el perfil. Getter devuelve el valor restringido real en lugar del argumento original 70000.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoBuyDelay(70000);
    var actual = UO.GetAutoBuyDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3. Distinguir entre retraso cero y distinto de cero: clase de escenario

**Parámetros y flujo de ejecución:**

- El cero se comprueba explícitamente. Este ejemplo no cambia el perfil.
- La latencia cero no significa que la operación se haya completado. Para conocer el resultado de la transacción, consulte los objetos del juego.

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
        var current = UO.GetAutoBuyDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
