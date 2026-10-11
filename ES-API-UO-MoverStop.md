[Українська](API-UO-MoverStop) · [Русский](RU-API-UO-MoverStop) · [English](EN-API-UO-MoverStop) · [Deutsch](DE-API-UO-MoverStop) · [Français](FR-API-UO-MoverStop) · [Italiano](IT-API-UO-MoverStop) · [Español](ES-API-UO-MoverStop) · [繁體中文](ZH-TW-API-UO-MoverStop) · [日本語](JA-API-UO-MoverStop) · [한국어](KO-API-UO-MoverStop)

# UO.MoverStop

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.MoverStop();
```

Detiene la ruta automática de Pathfinder.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

## Comportamiento

- Elimina el movimiento automático local. Los pasos ya enviados y las confirmaciones del servidor no se recuperan.
- Esto no es TerminateAll: la ejecución de las líneas de script restantes y otros procedimientos continúa.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Eliminar ruta - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- El comando no devuelve un código de éxito.

```csharp
UO.MoverStop();
```

### 2. Detener sólo cuando la ruta esté activa - función de script

**Parámetros y flujo de ejecución:**

- Move() lee el movimiento automático.
- Print — mensaje de script local; No es una confirmación del servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Deje de moverse y verifique la posición - clase de script

**Parámetros y flujo de ejecución:**

- UO.Wait=100 ms permite al cliente procesar los siguientes eventos.
- Después de detenerse, las coordenadas se leen por separado; el retraso no garantiza la recepción de todos los acuses de recibo de la red.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
