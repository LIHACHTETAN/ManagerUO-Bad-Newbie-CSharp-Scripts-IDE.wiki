[Українська](API-UO-ConnectedTime) · [Русский](RU-API-UO-ConnectedTime) · [English](EN-API-UO-ConnectedTime) · [Deutsch](DE-API-UO-ConnectedTime) · [Français](FR-API-UO-ConnectedTime) · [Italiano](IT-API-UO-ConnectedTime) · [Español](ES-API-UO-ConnectedTime) · [繁體中文](ZH-TW-API-UO-ConnectedTime) · [日本語](JA-API-UO-ConnectedTime) · [한국어](KO-API-UO-ConnectedTime)

# UO.ConnectedTime

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.ConnectedTime();
```

Devuelve el sello del calendario de la última entrada exitosa del personaje al mundo. Le ayuda a comprender si la conexión ha cambiado mientras espera o hace una pausa antes de continuar con la misma tarea.

## Parámetros

No hay parámetros.

## Valor devuelto

double: número de días desde 1899-12-30, parte fraccionaria - hora del día (OLE fecha de automatización). 0 significa que el propietario de esta sesión aún no ha ingresado al mundo. Después de la desconexión se conserva la última marca de entrada. No es bool ni la duración en segundos.

## Comportamiento

- No hay argumentos. El historial es común para scripts del mismo propietario de sesión: inicio tardío, pausa y cierre IDE no cambian las marcas. Un nuevo proceso de sesión inicia una nueva historia; no es un registro de todas las conexiones.
- Un intento fallido de inicio de sesión sin que el personaje aparezca en el mundo no se considera un inicio de sesión exitoso. Las comprobaciones repetidas fuera de línea no cambian el tiempo de apagado. Para el estado actual, utilice UO.Connected() en lugar de una fecha distinta de cero.
- Los relojes se toman del reloj local de la computadora. La diferencia multiplicada por 86400 da segundos calendario; Cambiar el reloj/zona horaria puede distorsionar los resultados. Para tiempos de espera, use Timer() monótono. Las llamadas individuales no forman una instantánea atómica; la misma marca no es una conexión ID única.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Solicite la primera entrada: guión directo

**Parámetros y flujo de ejecución:**

- 0 comprueba la ausencia de entradas en este proceso en particular. Connect utiliza el perfil guardado y solo solicita iniciar sesión. Este ejemplo no restaura intencionalmente una conexión ya finalizada.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Restablecer el objetivo esperado después de un nuevo inicio de sesión: función de script

**Parámetros y flujo de ejecución:**

- 30.0 — seguimiento del presupuesto en segundos Timer; 250 — intervalo UO.Wait en ms. Después de cambiar la marca de entrada, CancelWaitTarget borra el objetivo diferido anterior. Si no hay ninguna entrada nueva, el ciclo finaliza sin esta acción.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Pruebe la conexión antes de continuar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- SameConnection(iniciar sesión) devuelve bool. Guardamos la marca, esperamos 500 ms, luego prohibimos la continuación si no hay conexión o la entrada cambia. Esta es una nueva prueba y no una garantía de disponibilidad futura del servidor.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
