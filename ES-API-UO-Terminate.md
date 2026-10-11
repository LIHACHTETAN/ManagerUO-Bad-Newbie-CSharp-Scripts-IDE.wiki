[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## Parámetros

- `subrutineName` - Cadena opcional: nombre del procedimiento en ejecución, por ejemplo Harvest; o la clave exacta del directorio, por ejemplo, Harvest.csx::Main. El caso no es importante. "todos" significa detener todo y equivale a UO.TerminateAll(). Una cadena vacía, como ningún argumento, selecciona el último procedimiento en ejecución. Un nombre desconocido y no vacío no detiene nada.

## Valor devuelto

void: el comando no devuelve un número y no espera a que finalice el subproceso de trabajo. Ella inmediatamente solicita una cancelación. La ejecución se detiene en el siguiente cheque de cancelación; se interrumpen las pausas, los puntos de interrupción y las esperas integradas. Las acciones del servidor que ya se enviaron antes de la cancelación no se revierten.

## Comportamiento

- UO.Terminate() selecciona procedimientos por orden de ejecución en lugar de por nombre, línea del editor, hora de la última acción u orden de visualización. También se considera en ejecución un procedimiento pausado.
- El objetivo local perteneciente a esta carrera se borra y la ruta automática restante se cancela. La cancelación de movimiento se realiza en el hilo del juego; si la ruta ya ha sido reemplazada por otro recorrido o usuario, el propietario anterior no la detiene. Los pasos enviados al servidor no se recuperan.
- El comando permanece disponible cuando la configuración para un inicio simultáneo está habilitada. Un procedimiento cancelado libera espacio sólo después de que se haya borrado su subproceso de trabajo; Antes de esto, se omite el nuevo lanzamiento.
- La parada por nombre también cancela las correspondientes salidas pendientes. Los procedimientos completados no se modifican. El cliente informa la ausencia de un lanzamiento adecuado en el estado. Una llamada bloqueada a un complemento nativo de terceros que no admite la cancelación no se puede interrumpir de forma segura eliminando el hilo a la fuerza.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Dejar de cosechar por nombre, dejando otros procedimientos - guión directo

**Parámetros y flujo de ejecución:**

- El parámetro único subrutineName recibe el valor procedureName, que es la cadena Harvest.
- Todos los procedimientos que se ejecutan simultáneamente con el nombre Harvest reciben cancelación, incluso de diferentes archivos. Se continúa ejecutando un procedimiento con un nombre diferente, como Sanar.
- Print indica que se ha enviado una solicitud de cancelación, en lugar de confirmar la finalización de todos los hilos. Este método de utilidad debe poder ejecutarse; cuando la prohibición de procedimientos paralelos esté habilitada, use el mismo UO.Terminate("Harvest") directamente en la macro de comando.

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2. Seleccione Principal solo desde un archivo específico - función de script

**Parámetros y flujo de ejecución:**

- El parámetro subrutineName recibe la clave completa Harvest.csx::Main: el nombre del archivo relativo a la carga automática, dos dos puntos y el nombre del procedimiento.
- Reemplace la clave de ejemplo con la clave exacta de su procedimiento. Para el segundo anuncio con el mismo nombre, el directorio puede contener el sufijo #2.
- Esta clave no coincide con heal.csx::Main: el otro archivo sigue ejecutándose. Si no se encuentra la clave, no se selecciona ningún procedimiento aleatorio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3. Formulario de consola compatible a través de Exec - clase de script

**Parámetros y flujo de ejecución:**

- UO.Exec recibe un parámetro de comando de cadena. Dentro de la línea, terminar es un comando y Harvest es su único argumento con el nombre del procedimiento.
- Esta es la misma solicitud de detención que UO.Terminate("Harvest"). En el chat del juego, el prefijo estándar es terminar Harvest.
- No agregue el nombre del archivo en lugar del nombre del procedimiento sin ::; separador. Para una selección precisa, utilice el formulario del ejemplo anterior.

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
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4. Detener la última ejecución cuando el estado sea bajo: script directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumentos selecciona el último script en ejecución, incluido el que está en pausa. Esta es una política que da ejemplo, no una respuesta obligatoria a la mala salud; Se muestra un mensaje antes de la solicitud de cancelación.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
