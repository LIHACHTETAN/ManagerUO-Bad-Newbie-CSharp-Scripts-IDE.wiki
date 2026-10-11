[Українська](API-UO-Date) · [Русский](RU-API-UO-Date) · [English](EN-API-UO-Date) · [Deutsch](DE-API-UO-Date) · [Français](FR-API-UO-Date) · [Italiano](IT-API-UO-Date) · [Español](ES-API-UO-Date) · [繁體中文](ZH-TW-API-UO-Date) · [日本語](JA-API-UO-Date) · [한국어](KO-API-UO-Date)

# UO.Date

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Date();
```

Lee la fecha del calendario local de la computadora con el número YYMMDD. Útil para nombrar una serie diaria de actividades o detectar cambios de fecha.

## Parámetros

No hay parámetros.

## Valor devuelto

int YYMMDD: 2026-09-30 -> 260930. No se almacenan delimitadores ni ceros a la izquierda. No es la duración, ni el tiempo de Unix, ni true/false.

## Comportamiento

- No hay parámetros, ni formularios con argumentos. Los paréntesis vacíos solo leen la hora: la llamada no espera, no inicia un cronómetro ni envía paquetes al juego.
- RealTimeSource. Ahora se lee DateTime. Ahora: la fecha/hora local de la computadora, no UTC, ni la hora del fragmento ni el reloj del juego. La zona horaria, el horario de verano y el cambio manual del reloj afectan los resultados. Cada llamada captura un momento diferente.
- Solo se conservan los dos últimos dígitos del año: tanto 2000-01-01 como 2100-01-01 dan 101. Los diferentes siglos no son diferentes. Las llamadas individuales Date y Time pueden aterrizar en lados opuestos de la medianoche.
- No reste los códigos del calendario para calcular el retraso. Utilice Timer() y dos marcas de una ejecución. El reloj del calendario puede retroceder.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Nombra la serie de recopilación diaria de recursos: guión directo

**Parámetros y flujo de ejecución:**

- El resultado de la llamada sin parámetros se guarda una vez. sessionLabel es una cadena como cosecha-260930. Print solo muestra el nombre: el archivo no se crea, la recopilación de recursos no comienza.

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

### 2. Finalizar serie cuando cambia el día local: función de script

**Parámetros y flujo de ejecución:**

- originalDate almacena la fecha original. Timer limita la observación a 60 segundos, UO.Wait(1000) comprueba aproximadamente una vez por segundo. El cambio de fecha finaliza en Principal. El ejemplo no espera indefinidamente hasta la medianoche y no afirma que el día haya cambiado en el servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Seleccione año, mes y día - clase de guión

**Parámetros y flujo de ejecución:**

- MonthPart(sello) se muestra en su totalidad: división redondeada hacia abajo y MOD 100 extrae el mes. día: dos últimos dígitos; shortYear—año incompleto. Para 260930 obtenemos 26, 9, 30.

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```
