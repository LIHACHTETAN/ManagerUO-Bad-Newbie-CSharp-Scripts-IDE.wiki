[Українська](API-UO-GetPauseScriptOnDisconnectStatus) · [Русский](RU-API-UO-GetPauseScriptOnDisconnectStatus) · [English](EN-API-UO-GetPauseScriptOnDisconnectStatus) · [Deutsch](DE-API-UO-GetPauseScriptOnDisconnectStatus) · [Français](FR-API-UO-GetPauseScriptOnDisconnectStatus) · [Italiano](IT-API-UO-GetPauseScriptOnDisconnectStatus) · [Español](ES-API-UO-GetPauseScriptOnDisconnectStatus) · [繁體中文](ZH-TW-API-UO-GetPauseScriptOnDisconnectStatus) · [日本語](JA-API-UO-GetPauseScriptOnDisconnectStatus) · [한국어](KO-API-UO-GetPauseScriptOnDisconnectStatus)

# UO.GetPauseScriptOnDisconnectStatus

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetPauseScriptOnDisconnectStatus();
```

Lee la configuración de pausa del script cuando el administrador está deshabilitado.

## Parámetros

No hay parámetros.

## Valor devuelto

int 1 — PauseScriptsOnDisconnect habilitado; 0 - deshabilitado.

## Comportamiento

- Lee la bandera del administrador, no la pausa actual de un script individual. La llamada en sí no se detiene ni se reanuda.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- El valor describe la configuración del administrador.

```csharp
var enabled = UO.GetPauseScriptOnDisconnectStatus();
UO.Print(Convert.ToString(enabled));
```

### 2. Verifique por separado la conexión - función de script

**Parámetros y flujo de ejecución:**

- El indicador de configuración y la conexión se leen de forma independiente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(pauseOnDisconnect) + " " + Convert.ToString(online));
    return null;
}
```

### 3. Guardar valor: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La variable contiene una instantánea de la configuración en el momento de la lectura.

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
        var saved = UO.GetPauseScriptOnDisconnectStatus();
        await Delay(100);
        UO.Print(Convert.ToString(saved));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
