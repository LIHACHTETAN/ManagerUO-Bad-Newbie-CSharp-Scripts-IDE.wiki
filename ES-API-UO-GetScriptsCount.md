[Українська](API-UO-GetScriptsCount) · [Русский](RU-API-UO-GetScriptsCount) · [English](EN-API-UO-GetScriptsCount) · [Deutsch](DE-API-UO-GetScriptsCount) · [Français](FR-API-UO-GetScriptsCount) · [Italiano](IT-API-UO-GetScriptsCount) · [Español](ES-API-UO-GetScriptsCount) · [繁體中文](ZH-TW-API-UO-GetScriptsCount) · [日本語](JA-API-UO-GetScriptsCount) · [한국어](KO-API-UO-GetScriptsCount)

# UO.GetScriptsCount

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GetScriptsCount();
```

Cuenta las ejecuciones activas en este cliente.

## Parámetros

No hay parámetros.

## Valor devuelto

int >= 0: número de ejecuciones activas, incluidas las pausadas. Esta es una cantidad, no un bool o un índice de script.

## Comportamiento

- Se tienen en cuenta los lanzamientos en ejecución y en pausa; Se excluyen aquellos completados y que hayan recibido una solicitud de cancelación. Un script en ejecución generalmente se tiene en cuenta a sí mismo. Simplemente cargar la pestaña IDE no se considera un inicio.
- Los índices son las posiciones actuales en orden de inicio. Iniciar/detener guiones puede cambiar de posición. Diferentes llamadas no forman una instantánea atómica común; Vuelva a leer la lista antes del siguiente comando de control.
- GetScriptsList da los índices, GetScriptsCount la cantidad, GetScriptState el código de tres estados. No sustituya uno por otro ni trate ningún resultado distinto de cero como el valor de true.
- No hay argumentos. El conteo no ordena la lista y no cambia el estado de las ejecuciones.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Primera convocatoria y resultado - guión directo

**Parámetros y flujo de ejecución:**

- Ejecute el script C# proporcionado. El número 0, donde se pasa, denota el índice; Los paréntesis vacíos significan que no hay argumentos. El texto Print es solo un mensaje de ejemplo.
- No hay argumentos. El conteo no ordena la lista y no cambia el estado de las ejecuciones.
- int >= 0: número de ejecuciones activas, incluidas las pausadas. Esta es una cantidad, no un bool o un índice de script.

```csharp
var count = UO.GetScriptsCount();
UO.Print(Convert.ToString(count));
```

### 2. Uso en un bucle o condición: función de script

**Parámetros y flujo de ejecución:**

- Este es un ejemplo específico de uso compartido de comandos. La indexación de matrices comienza desde cero; Comprueba la longitud antes de manipularlo. UO.Wait(250), donde se usa, espera 250 milisegundos.
- No hay argumentos. El conteo no ordena la lista y no cambia el estado de las ejecuciones.
- int >= 0: número de ejecuciones activas, incluidas las pausadas. Esta es una cantidad, no un bool o un índice de script.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetScriptsCount();
    await Delay(250);
    var after = UO.GetScriptsCount();
    UO.Print(Convert.ToString(after - before));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Debajo de Main está la función completa. Sus parámetros y resultados se explican por separado del comando API que llama.
- HasOtherScripts compara el recuento con 1: el script de llamada normalmente ocupa una entrada. A diferencia de GetScriptsCount, la función auxiliar devuelve true/false.
- int >= 0: número de ejecuciones activas, incluidas las pausadas. Esta es una cantidad, no un bool o un índice de script.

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
        if (Truth(HasOtherScripts()))
        {
            UO.Print("Other executions are active");
        }
        else
        {
            UO.Print("No other active executions");
        }

        return null;
    }

    dynamic HasOtherScripts()
    {
        var count = UO.GetScriptsCount();
        return count > 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
