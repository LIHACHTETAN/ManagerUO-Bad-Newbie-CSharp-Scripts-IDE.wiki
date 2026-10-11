[Українська](API-UO-FunRunning) · [Русский](RU-API-UO-FunRunning) · [English](EN-API-UO-FunRunning) · [Deutsch](DE-API-UO-FunRunning) · [Français](FR-API-UO-FunRunning) · [Italiano](IT-API-UO-FunRunning) · [Español](ES-API-UO-FunRunning) · [繁體中文](ZH-TW-API-UO-FunRunning) · [日本語](JA-API-UO-FunRunning) · [한국어](KO-API-UO-FunRunning)

# UO.FunRunning

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.FunRunning(object? arg0);
```

Comprueba si se ejecuta la devolución de llamada C# registrada con el nombre especificado. El resultado 1 habilita la pausa manual; una tarea completada o cancelada da 0.

## Parámetros

- `arg0` es el nombre de cadena dado por RegisterRoutine. Se eliminan los espacios en blanco alrededor de los bordes; Las búsquedas de nombres registrados no distinguen entre mayúsculas y minúsculas.

## Valor devuelto

int: 1 - se cumple la condición, 0 - no se cumple. Guarde el resultado de una llamada si varias comprobaciones lo necesitan.

## Comportamiento

- El registro y las tareas pertenecen a la misma ejecución. Otro personaje, perfil o ejecución posterior tiene su propio registro.
- RegisterRoutine acepta `Action`, `Func<Task>` o un delegado con una serie de argumentos de cadena para Exec. Eliminar el registro no ejecuta el código e impide realizar más búsquedas del nombre.
- El script principal debe permanecer activo mientras se necesitan sus ayudantes: una vez finalizado, las tareas se cancelan y se liberan los registros y suscripciones.
- FunRunning no es un índice de administrador. GetScriptsList y GetScriptState describen lanzamientos de archivos independientes; la devolución de llamada local no recibe un índice separado.
- El error de devolución de llamada se pasa al script principal en la siguiente verificación. Los bucles WaitAsync, UO.Wait y C# instrumentados admiten pausa, cancelación y procesamiento de cola de eventos.

## Archivos C# cargados

Además de los delegados locales, el administrador actual admite entradas C# cargadas explícitamente con una clave como Child.csx::Main. SubExists y FunRunning aceptan dicha clave; CallSub ejecuta el archivo sin Args y Exec("exec Child.csx::Main 'north gate' 42") pasa Args. La clave con espacios está entre comillas dentro de Exec. Se acepta un nombre corto único, un nombre ambiguo no selecciona un archivo aleatorio. El registro local tiene prioridad. El lanzamiento de un archivo obtiene su propio contexto y duración en el mundo/administrador actual; Los delegados locales pertenecen a la ejecución que los registró.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Ejecutar observador registrado sin superposición: script directo

**Parámetros y flujo de ejecución:**

- Primero, RegisterRoutine asocia el nombre con la función C#. FunRunning comprueba la tarea de esta ejecución, incluida la pausa. El script principal permanece activo hasta que se completa el asistente.

```csharp
var registration = RegisterRoutine("WeightWatch", WatchWeight);
if (UO.FunRunning("WeightWatch") == 0) UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

async Task WatchWeight()
{
    for (int sample = 0; sample < 3; sample++)
    {
        UO.Print($"Weight: {UO.Weight()}");
        await WaitAsync(250);
    }
}
```

### 2. Espere a que finalice y lea el resultado del trabajo en segundo plano: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El delegado asíncrono cambia el contador compartido mediante `Interlocked`. Después de FunRunning=0, el resultado se lee hasta `Volatile`. Esta es una devolución de llamada local; no tiene un índice separado GetScriptsList.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int completed = 0;
    var registration = RegisterRoutine("Worker", async () =>
    {
        await WaitAsync(150);
        Interlocked.Exchange(ref completed, 1);
    });
    UO.CallSub("Worker");
    UO.Print($"Worker active: {UO.FunRunning("Worker") != 0}");
    while (UO.FunRunning("Worker") != 0)
        await WaitAsync(25);
    return Volatile.Read(ref completed) == 1;
    return null;
}
```

### 3. Cancelar ayudante asíncrono registrado - clase de script

**Parámetros y flujo de ejecución:**

- Terminate selecciona la tarea registrada de la ejecución actual. Esperando a que WaitAsync use su token de cancelación. `finally` realiza la limpieza; No se permiten más acciones de juego de la tarea cancelada.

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
        int cleanupDone = 0;
        var registration = RegisterRoutine("Worker", async () =>
        {
            try
            {
                await WaitAsync(5000);
            }
            finally
            {
                Interlocked.Exchange(ref cleanupDone, 1);
            }
        });
        UO.CallSub("Worker");
        await WaitAsync(100);
        if (UO.FunRunning("Worker") != 0)
            UO.Terminate("Worker");
        while (UO.FunRunning("Worker") != 0)
            await WaitAsync(25);
        while (Volatile.Read(ref cleanupDone) == 0)
            await WaitAsync(25);
        return true;
        return null;
    }

    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
