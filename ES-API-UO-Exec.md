[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Exec(object? arg0);
```

Ejecuta un comando de juego de texto o ejecuta un delegado C# registrado o un archivo C# cargado.

## Parámetros

- `arg0` - cadena de comando: por ejemplo, "useskill Hiding", "exec Worker 42" o "exec Child.csx::Main 'north gate' 42". Una expresión C# como 2+3 dentro de una cadena no se evalúa automáticamente.

## Valor devuelto

void: sin resultado. La devolución del control no significa el final del inicio o la confirmación de la acción del juego por parte del servidor.

## Comportamiento

- Primero se verifica el registro local RegisterRoutine. Se admiten "Name args", "exec Name args" y "_exec Name args". El delegado recibe string[]: el argumento 42 sigue siendo la cadena "42" y '00123' conserva los ceros a la izquierda. Las comillas simples o dobles concatenan un argumento con espacios; '' especifica una cadena vacía. Una cotización no cerrada provoca un error. En esta ruta, la barra invertida se mantiene literalmente; No utilice la sintaxis de escape C# dentro del texto de comando escrito previamente.
- El delegado local se ejecuta de forma asincrónica. Para esperar a que termine, use FunRunning y WaitAsync. Reiniciar el nombre activo no crea una copia y no elimina la pausa. El error de ayuda se pasa al script principal en el punto de control.
- El administrador actual inicia las entradas de archivos cargadas explícitamente con su propio Args y duración. El solo hecho de aceptar la solicitud de inicio no significa que el archivo haya terminado de funcionar.
- Los comandos habituales del juego se pasan al despachador nativo. Allí se guardan los contratos de parámetros del correspondiente comando UO; Print/Msg/Say/ConsolePrint/TextPrint combina el resto de la línea en texto. Para tipos y expresiones C# precisos, utilice una llamada directa como UO.UseSkill("Hiding"). Un comando desconocido, argumentos no válidos o comillas pueden provocar que try/catch detecte una excepción.
- Alias ​​de consola: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

## Archivos C# cargados

Además de los delegados locales, el administrador actual admite entradas C# cargadas explícitamente con una clave como Child.csx::Main. SubExists y FunRunning aceptan dicha clave; CallSub ejecuta el archivo sin Args y Exec("exec Child.csx::Main 'north gate' 42") pasa Args. La clave con espacios está entre comillas dentro de Exec. Se acepta un nombre corto único, un nombre ambiguo no selecciona un archivo aleatorio. El registro local tiene prioridad. El lanzamiento de un archivo obtiene su propio contexto y duración en el mundo/administrador actual; Los delegados locales pertenecen a la ejecución que los registró.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Usar la habilidad seleccionada - guión directo

**Parámetros y flujo de ejecución:**

- Ocultar es el único argumento para UseSkill. Al ingresar al mundo, el cliente envía una solicitud para usar la habilidad; el éxito de la ocultación lo determina el servidor. Mismo funcionamiento mediante llamada directa: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

### 2. Pasar la etiqueta de cadena al procedimiento local: función de script

**Parámetros y flujo de ejecución:**

- SelectSavedRoute se define a continuación y registra el nombre de la ruta seleccionada. Las comillas alrededor de 00123 conservan los ceros a la izquierda. Exec ejecuta el delegado registrado de forma asincrónica. El bucle con FunRunning y WaitAsync espera explícitamente a que finalice y luego el script devuelve la cadena 00123. Este es un nombre de entrenamiento guardado, no un comando de movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

### 3. Ejecutar un observador independiente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Ejecute este script C#: RegisterRoutine asocia el nombre WeightWatch con la función declarada de la ejecución actual. exec WeightWatch inicia tres mediciones de peso en intervalos 1000 ms y no espera a que se completen. El script principal permanece activo mientras se ejecuta el asistente local; El asistente no tiene un índice de administrador separado. Si la tarea ya está en pausa, Exec nuevamente no la reanuda.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

### 4. Cargar script desde una carpeta con espacios - script directo

**Parámetros y flujo de ejecución:**

- Reemplace la ruta con el archivo C# existente con su procedimiento principal. startscript carga el archivo y le pide a Main que lo ejecute. Las comillas pertenecen al comando de texto; se conservan las barras invertidas de ruta. Consulte IDE para conocer los errores de inicio, ya que Exec no devuelve una confirmación.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
