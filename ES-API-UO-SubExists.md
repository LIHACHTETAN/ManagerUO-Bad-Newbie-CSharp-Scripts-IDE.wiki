[Українська](API-UO-SubExists) · [Русский](RU-API-UO-SubExists) · [English](EN-API-UO-SubExists) · [Deutsch](DE-API-UO-SubExists) · [Français](FR-API-UO-SubExists) · [Italiano](IT-API-UO-SubExists) · [Español](ES-API-UO-SubExists) · [繁體中文](ZH-TW-API-UO-SubExists) · [日本語](JA-API-UO-SubExists) · [한국어](KO-API-UO-SubExists)

# UO.SubExists

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.SubExists(object? arg0);
```

Comprueba si el delegado C# con el nombre especificado está registrado con la ejecución actual. Este es un registro de funciones de devolución de llamada para una sesión determinada, sin buscar automáticamente métodos arbitrarios mediante la reflexión; Las entradas de archivos cargadas explícitamente también son accesibles mediante clave.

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

### 1. Ejecute el procedimiento opcional disponible: script directo

**Parámetros y flujo de ejecución:**

- El comando devuelve int: en C# comprobar resultado!= 0 o resultado == 1; la comparación directa con true no es aceptable. La definición de WeightWatch se proporciona a continuación y se registra a través de RegisterRoutine antes de llamar al comando.
- Guarde el ejemplo como un archivo separado, cárguelo en IDE/manager y ejecute Main para que el resto de los procedimientos terminen en el directorio. WeightWatch/ManaWatch - procedimientos de entrenamiento completamente definidos aquí: tres mediciones de peso/mana con un intervalo de UO.Wait(1000), es decir, 1000 ms, salida solo al entrar al mundo. Este no es un monitoreo continuo; una pausa puede prolongar el tiempo. Para el ejemplo con dos tareas, se debe permitir el inicio simultáneo de procedimientos.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
if (Truth(Truth(UO.SubExists("WeightWatch")) == true))
{
    UO.CallSub("WeightWatch");
}

while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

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
```

### 2. Seleccionar controlador de reserva - función de script

**Parámetros y flujo de ejecución:**

- WeightWatch se puede cargar desde otro archivo. Si no está presente, se selecciona el ManaWatch aquí declarado. Si se encuentra el primario pero no puede iniciarse, no habrá transición automática al secundario.
- Guarde el ejemplo como un archivo separado, cárguelo en IDE/manager y ejecute Main para que el resto de los procedimientos terminen en el directorio. WeightWatch/ManaWatch - procedimientos de entrenamiento completamente definidos aquí: tres mediciones de peso/mana con un intervalo de UO.Wait(1000), es decir, 1000 ms, salida solo al entrar al mundo. Este no es un monitoreo continuo; una pausa puede prolongar el tiempo. Para el ejemplo con dos tareas, se debe permitir el inicio simultáneo de procedimientos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
    if (Truth(UO.SubExists("WeightWatch") == 1))
    {
        UO.CallSub("WeightWatch");
    }
    else if (Truth(UO.SubExists("ManaWatch")))
    {
        UO.CallSub("ManaWatch");
    }

    while (UO.FunRunning("ManaWatch") != 0)
        await WaitAsync(25);
    return null;
}

void ManaWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Mana: " + Convert.ToString(UO.Mana()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Verifique ambas definiciones antes de ejecutar - clase de script

**Parámetros y flujo de ejecución:**

- HaveMonitors prueba dos nombres usando &&. Si falta al menos uno, Main no llama a ninguna tarea. Se prueba un conjunto de definiciones, no una garantía de ejecución simultánea exitosa.
- Guarde el ejemplo como un archivo separado, cárguelo en IDE/manager y ejecute Main para que el resto de los procedimientos terminen en el directorio. WeightWatch/ManaWatch - procedimientos de entrenamiento completamente definidos aquí: tres mediciones de peso/mana con un intervalo de UO.Wait(1000), es decir, 1000 ms, salida solo al entrar al mundo. Este no es un monitoreo continuo; una pausa puede prolongar el tiempo. Para el ejemplo con dos tareas, se debe permitir el inicio simultáneo de procedimientos.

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
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        if (Truth(HaveMonitors()))
        {
            UO.CallSub("WeightWatch");
            UO.CallSub("ManaWatch");
        }

        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    dynamic HaveMonitors()
    {
        return UO.SubExists("WeightWatch") != 0 && UO.SubExists("ManaWatch") != 0;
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

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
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
