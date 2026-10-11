[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Wait(object? arg0);
```

Pausa el script actual durante el número especificado de milisegundos. Útil entre comprobaciones de estado repetidas para evitar que el script se ejecute en un bucle continuo.

## Parámetros

- `WaitTimeMS` — Tiempo entero en milisegundos: 1000 = un segundo. Utilice 0...2147483647. Este no es el número de pasos, ni los segundos, ni el tiempo de espera de confirmación del servidor.

## Valor devuelto

void - sin resultado. Llame en una línea separada. El final del retraso no significa que el objeto se haya movido, que el hechizo se haya completado o que se haya establecido la conexión: verifique el estado deseado por separado.

## Comportamiento

- Zero no crea ningún retraso real y no es adecuado como pausa en un bucle rápido. El tiempo negativo no significa infinito: UO.Wait lo reduce a 0; UO.Wait/sleep puede rechazarlo con devoluciones de llamada activas, y en el puente del cliente sin ellas no esperará. Para una secuencia de comandos portátil, utilice únicamente tiempos no negativos.

## Ejemplo .csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. UO.Wait - 1 - guión directo

**Parámetros y flujo de ejecución:**

- 250 - cuarto de segundo. La siguiente línea se ejecuta después de esperar; El mensaje de retraso completo es el texto del ejemplo, no el resultado devuelto.

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2. UO.Wait — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- WaitForOnline está completamente declarado en este script. El argumento 20 significa un máximo de veinte pausas de 250 ms. La conexión se comprueba antes de las pausas y nuevamente después de la última. El ayudante devuelve el estado Connected (1/0); El comando de espera en sí no devuelve nada y no se conecta al servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.Wait - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- El bucle realiza exactamente tres lecturas de peso. Entre lecturas hay dos pausas de 500 ms, después de la última no hay pausa. Se imprime un mensaje la primera vez que se lee y cuando cambia el peso. La variable anterior almacena el valor a comparar, en lugar de ajustar el peso del juego.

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
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
