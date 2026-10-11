[Українська](API-UO-Time) · [Русский](RU-API-UO-Time) · [English](EN-API-UO-Time) · [Deutsch](DE-API-UO-Time) · [Français](FR-API-UO-Time) · [Italiano](IT-API-UO-Time) · [Español](ES-API-UO-Time) · [繁體中文](ZH-TW-API-UO-Time) · [日本語](JA-API-UO-Time) · [한국어](KO-API-UO-Time)

# UO.Time

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Time();
```

Lee la hora local del día de la computadora usando el número HHMMSS. Conveniente para seleccionar el tiempo de funcionamiento permitido, no para medir la duración.

## Parámetros

No hay parámetros.

## Valor devuelto

int HHMMSS, 0..235959 con minutos y segundos válidos. 07:29:35 -> 72935; medianoche -> 0. Cero es un tiempo válido, no un error o una bandera lógica false.

## Comportamiento

- No hay parámetros, ni formularios con argumentos. Los paréntesis vacíos solo leen la hora: la llamada no espera, no inicia un cronómetro ni envía paquetes al juego.
- RealTimeSource. Ahora se lee DateTime. Ahora: la fecha/hora local de la computadora, no UTC, ni la hora del fragmento ni el reloj del juego. La zona horaria, el horario de verano y el cambio manual del reloj afectan los resultados. Cada llamada captura un momento diferente.
- Los ceros a la izquierda no se conservan ni los milisegundos. Numéricamente, 13:00:00 menos 12:59:59 da 4041, aunque haya pasado un segundo. A medianoche el valor vuelve a ser cero.
- No reste los códigos del calendario para calcular el retraso. Utilice Timer() y dos marcas de una ejecución. El reloj del calendario puede retroceder.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mostrar campos de tiempo individuales - script directo

**Parámetros y flujo de ejecución:**

- El sello se lee una vez para no mezclar segundos diferentes. Int(sello/10000) — horas; Int(sello/100) MOD 100 — minutos; MOD 100 – segundos. Una cadena simple no rellena los campos con ceros.

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

### 2. Permitir series solo en horario nocturno - función de guión

**Parámetros y flujo de ejecución:**

- 180000 - 18:00:00 inclusive; 220000 - 22:00:00 no incluido. Una verificación decide si continuar con Main. El horario no queda registrado y la serie no comienza automáticamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Considere el intervalo después de medianoche - clase de escenario

**Parámetros y flujo de ejecución:**

- ClockInWindow(sello,primero,último) acepta HHMMSS válido. 230000..20000 significa desde 23:00 inclusive hasta 02:00 no inclusivo: OR tiene en cuenta la medianoche. Límites iguales significan intervalo vacío. Durante el período de tranquilidad, Main termina; La función se da en su totalidad.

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
