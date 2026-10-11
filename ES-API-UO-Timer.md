[Українська](API-UO-Timer) · [Русский](RU-API-UO-Timer) · [English](EN-API-UO-Timer) · [Deutsch](DE-API-UO-Timer) · [Français](FR-API-UO-Timer) · [Italiano](IT-API-UO-Timer) · [Español](ES-API-UO-Timer) · [繁體中文](ZH-TW-API-UO-Timer) · [日本語](JA-API-UO-Timer) · [한국어](KO-API-UO-Timer)

# UO.Timer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Timer();
```

Lee el tiempo de ejecución del tiempo de ejecución actual en décimas de segundo. Adecuado para sus propios retrasos y marcas de acción.

## Parámetros

No hay parámetros.

## Valor devuelto

int 0..2147483647; la unidad es 100 ms. En 399 se devolverá ms 3. Esta es la lectura del reloj, no true/false ni la recarga restante.

## Comportamiento

- No hay parámetros, ni formularios con argumentos. Los paréntesis vacíos solo leen la hora: la llamada no espera, no inicia un cronómetro ni envía paquetes al juego.
- El origen pertenece a esta instancia de tiempo de ejecución. Un nuevo procedimiento en ejecución puede recibir un nuevo reloj; No puede comparar valores de diferentes ejecuciones ni almacenarlos como una fecha absoluta. Durante UO.Wait y una pausa del guión, el tiempo real continúa corriendo.
- Se descarta la parte fraccionaria de las décimas. Después de aproximadamente 2485.5 días, el número llega a 2147483647 y permanece allí sin desbordarse.
- Este es su retraso, no un tiempo de reutilización del servidor de una habilidad/hechizo o una confirmación de éxito. El comando no le permite eludir las restricciones del servidor sobre movimiento, hechizos o scripts.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Medir la duración de una operación - script directo

**Parámetros y flujo de ejecución:**

- WaitAsync(250) solicita 250 ms; El retraso real puede ser mayor. La diferencia entre las dos marcas se divide por 10.0 para obtener los segundos. Paso de indicación UO.Timer - 100 ms.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 2. Limite la espera de una mira ya solicitada a tres segundos: función de script

**Parámetros y flujo de ejecución:**

- El límite 30 se da en unidades de esta función. UO.Wait(50) libera la ejecución entre comprobaciones. UO.Targeting lee la presencia de una vista; El ejemplo no lanza ni apunta. Si la vista no aparece, el ciclo finaliza.
- Una comprobación adicional del límite superior finaliza la espera incluso si el contador se ha detenido en el límite int. El estado del osciloscopio se lee repetidamente y puede cambiar entre lecturas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función de intervalo de reintento personalizado: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- IntervalPassed(iniciado, actual, intervalo) está completamente definido en Principal. intervalo=5 — medio segundo en unidades de este reloj. Intervalo negativo, inversión y int en el límite superior dan false; lograr el intervalo exactamente da true.
- Este es su retraso, no un tiempo de reutilización del servidor de una habilidad/hechizo o una confirmación de éxito. El comando no le permite eludir las restricciones del servidor sobre movimiento, hechizos o scripts.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
