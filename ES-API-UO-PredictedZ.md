[Українська](API-UO-PredictedZ) · [Русский](RU-API-UO-PredictedZ) · [English](EN-API-UO-PredictedZ) · [Deutsch](DE-API-UO-PredictedZ) · [Français](FR-API-UO-PredictedZ) · [Italiano](IT-API-UO-PredictedZ) · [Español](ES-API-UO-PredictedZ) · [繁體中文](ZH-TW-API-UO-PredictedZ) · [日本語](JA-API-UO-PredictedZ) · [한국어](KO-API-UO-PredictedZ)

# UO.PredictedZ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.PredictedZ();
```

Lee la altura Z prevista después de los pasos ya en cola del personaje.

## Parámetros

No hay parámetros.

## Valor devuelto

int Z, altura con signo -128..127; se mantiene un valor negativo. 0 - altura aceptable o ausencia del personaje.

## Comportamiento

- Sólo la función que se muestra en la sintaxis es UO sin argumentos. No hay parámetros de objetivo, serial, type, objetivo, distancia o tiempo de espera. El número que no sea bool, ID o la notación en mosaico: 1 no significa lograr el objetivo.
- GetEndPosition lee la dirección X/Y/Z/del último Mobile.Step ya agregado. Cuando la cola está vacía, lee la posición/dirección actual del personaje. Esta es una lectura O(1): el paso no se recupera, el movimiento y el paquete no se envían, la ruta no se calcula, el comando no espera un logro.
- X e Y son coordenadas mundiales/mapa, no píxeles de contenedor. Z es la altura, no el número del piso. Se devuelve un único componente, no una matriz ni el destino final de toda la ruta.
- Este es un pronóstico local, no una llegada confirmada. Los pasos nuevos/completados, la falla del servidor, la limpieza de la cola o el teletransporte pueden cambiarlo. Las llamadas a componentes individuales no son atómicas; una coincidencia X no prueba una coincidencia Y/Z ni una confirmación del servidor.
- Invoke realiza una lectura en el hilo del juego; El hilo de trabajo está esperando que el administrador procese la solicitud. La cancelación del guión interrumpe la espera. No se agregan pausas ni solicitudes de red adicionales.
- Las implementaciones externas de IApiBridge sin IPredictedMovementBridge conservan una lectura alternativa de las coordenadas/dirección actuales. Classic UO implementa una interfaz compatible con colas.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer un componente: guión directo

**Parámetros y flujo de ejecución:**

- predicho guarda una llamada sin argumentos; Convertir.ToString formatea el número del registro.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

### 2. Observar el cambio de pronóstico: función de script

**Parámetros y flujo de ejecución:**

- UO.Wait(100) pausa el ejemplo durante 100 ms. el antes y el después pueden coincidir incluso con un movimiento intermedio; estas lecturas no inician un movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función de comparación completa: clase de script

**Parámetros y flujo de ejecución:**

- esperado: un ejemplo de coordenadas/altura/dirección, no un argumento para el comando nativo. PredictionEquals verifica UO.Self(), lee el valor una vez y devuelve 1 (condición cumplida) si es igual; en caso contrario, 0 (condición no cumplida). El código de función completo se muestra debajo de Principal. La coincidencia de un componente no significa llegada.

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
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
