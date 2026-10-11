[Українська](API-UO-StepQ) · [Русский](RU-API-UO-StepQ) · [English](EN-API-UO-StepQ) · [Deutsch](DE-API-UO-StepQ) · [Français](FR-API-UO-StepQ) · [Italiano](IT-API-UO-StepQ) · [Español](ES-API-UO-StepQ) · [繁體中文](ZH-TW-API-UO-StepQ) · [日本語](JA-API-UO-StepQ) · [한국어](KO-API-UO-StepQ)

# UO.StepQ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.StepQ(object? arg0, object? arg1);
int UO.StepQ(object? arg0, object? arg1, object? arg2);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Solicita un paso en la cola; el formulario adicional podrá esperar a que la cola quede libre y confirmada.

## Parámetros

- `direction` — Dirección 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=O, 7=NW. La implementación aplica un bit a bit &7; utilice 0..7 para mayor claridad.
- `run` - true/1 - ejecutar solicitud, false/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.
- `timeout`: tiempo de espera de cola opcional en ms. 0/negativo no espera su liberación; con waitForAck=true y tiempo de espera=0 se espera confirmación antes de 10000 ms. Si el valor es positivo, la espera de confirmación recibe un período separado de la misma duración.
- `queue`: indicador opcional, predeterminado true. false transmite forcePacket al solicitar un paso; no anula las restricciones del servidor ni borra la cola acumulada.
- `waitForAck` - false/ausente: devuelve el resultado de la declaración inmediatamente. true — para el paso enviado, espere la confirmación/rechazo.

## Valor devuelto

int sin waitForAck: 0..255 — secuencia de la solicitud enviada, incluido el 0 válido; 256 - solo girar; -2 — obstáculo para el cliente; -1 - fallo general/cola llena/apagado/resistencia. Con waitForAck=true: 7 - confirmación, 5 - fallo del servidor, 4 - tiempo de espera; -1/-2/256 conserva el significado anterior. El número 7 en el formulario sin esperar es una secuencia, no una confirmación. Verificar códigos numéricos específicos; si (resultado) para int en C# no es válido.

## Comportamiento

- Un equipo puede rotar al personaje primero; Esto no significa necesariamente pasar al siguiente cuadrado.
- Se tienen en cuenta moveCheckStamina, moveExitOnDisconnect y moveOpenDoor. La prohibición del servidor y la prohibición local son diferentes.
- No repita el comando en bucle sin analizar el resultado y UO.Wait: La cola de movimiento y la velocidad del servidor están limitadas.
- Sin esperar, el comando no confirma el cambio de posición. LastStepQUsedDoor indica un intento de abrir la puerta, no el resultado del paso.
- QueueStep en la transmisión del juego verifica el jugador, la conexión, la dirección, la cola, el tempo y el tráfico local. Antes de Player.Walk, cada llamada registra por separado las generaciones Confirmar/Denegar de su secuencia y Walker; luego devuelve el resultado junto con esta instantánea. Step y pendiente StepControlled verifican solo este par almacenado, no los campos comunes de la siguiente solicitud; el jugador sustituto/Walker finaliza la espera con una negativa general. La confirmación de otro comando regular no confirma este paso. La rotación sin movimiento sigue siendo un caso aparte.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Obtener secuencia sin esperar - guión directo

**Parámetros y flujo de ejecución:**

- dirección=2 - E, ejecutar=false. Dos argumentos significa configuración normal sin esperar confirmación.
- secuencia=0 es un éxito de preparación válido; secuencia=256 significa rotación.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Espere confirmación - función de script

**Parámetros y flujo de ejecución:**

- direction=4 — S, run=true, timeout=1500 EM. cola =true, waitForAck=true.
- Es posible que se necesiten hasta dos intervalos de 1500 ms para esperar un asiento y luego reconocerlo. 256 requiere una consideración separada de la rotación.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Procese por separado el muro local - clase de script

**Parámetros y flujo de ejecución:**

- dirección=6 — W, correr=false; timeout=0 no espera en la fila; cola=false solicita forcePacket, waitForAck=false.
- ForcePacket no da derecho a atravesar el muro. Para -2, calcule una ruta diferente en lugar de enviar a la misma celda nuevamente.

## Velocidad de conducción estándar

Intervalo mínimo de paso: caminar - caminar 400 ms, correr 200 ms; montar a caballo - caminar 200 ms, correr 100 ms.

Estos son límites de cliente estándar, no configuraciones definidas automáticamente para su fragmento. La velocidad del servidor y los modos de vuelo se cuentan por separado. Los temporizadores de guiones pueden ralentizar el movimiento, pero no reducen estos límites.

Los pasos, las rutas, Follow, los controles del mouse/teclas y el mapa utilizan la cola compartida del personaje. Reemplazar la ruta, girar o ajustar la posición por parte del servidor no cancela la pausa restante después de la solicitud del paso. Después del retraso, no hay una ráfaga rápida para compensar los fotogramas perdidos. La espera de confirmación, los obstáculos y la mala comunicación pueden ralentizar el movimiento.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
