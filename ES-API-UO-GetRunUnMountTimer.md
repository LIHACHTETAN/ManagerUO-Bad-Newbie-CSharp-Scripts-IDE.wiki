[Українська](API-UO-GetRunUnMountTimer) · [Русский](RU-API-UO-GetRunUnMountTimer) · [English](EN-API-UO-GetRunUnMountTimer) · [Deutsch](DE-API-UO-GetRunUnMountTimer) · [Français](FR-API-UO-GetRunUnMountTimer) · [Italiano](IT-API-UO-GetRunUnMountTimer) · [Español](ES-API-UO-GetRunUnMountTimer) · [繁體中文](ZH-TW-API-UO-GetRunUnMountTimer) · [日本語](JA-API-UO-GetRunUnMountTimer) · [한국어](KO-API-UO-GetRunUnMountTimer)

# UO.GetRunUnMountTimer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetRunUnMountTimer();
```

Muestra el intervalo configurado de un paso de caminata en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.

## Parámetros

No hay parámetros.

## Valor devuelto

int de 200 a 2000 inclusive: intervalo configurado en milisegundos. El valor predeterminado es 200. Esta es la cantidad de veces, no true/false, no ID, ni la cantidad de celdas pasadas.

## Comportamiento

- La configuración se aplica al modo caminar. El valor estándar y mínimo permitido es 200 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Verificar intervalo actual - script directo

**Parámetros y flujo de ejecución:**

- UO.GetRunUnmountTimer() se llama sin argumentos. delayMs - intervalo de carrera a pie; otros modos no se miden aquí.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

### 2. Estimar la contribución de los retrasos a una ruta corta - función de escenario

**Parámetros y flujo de ejecución:**

- pasos=5 es el número de pasos a evaluar, no un parámetro de comando. La multiplicación da sólo la contribución de los retrasos configurados; no es una promesa de hora de llegada ni de tiempo de espera de ruta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

### 3. Eliminar desaceleración agregada previamente - clase de script

**Parámetros y flujo de ejecución:**

- anterior se compara con 200 ms. Se establece el intervalo estándar, se guardan los otros tres modos. El personaje no se mueve más allá del desafío en sí.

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
        var previous = UO.GetRunUnMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
