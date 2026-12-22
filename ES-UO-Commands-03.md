# Comandos UO 3

<a name="entry-api-uo-callsub"></a>

[Українська](UO-Commands-03#entry-api-uo-callsub) · [Русский](RU-UO-Commands-03#entry-api-uo-callsub) · [English](EN-UO-Commands-02#entry-api-uo-callsub) · [Deutsch](DE-UO-Commands-03#entry-api-uo-callsub) · [Français](FR-UO-Commands-03#entry-api-uo-callsub) · [Italiano](IT-UO-Commands-03#entry-api-uo-callsub) · [Español](ES-UO-Commands-03#entry-api-uo-callsub) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-callsub) · [日本語](JA-UO-Commands-03#entry-api-uo-callsub) · [한국어](KO-UO-Commands-03#entry-api-uo-callsub)

<a name="entry-api-uo-callsub-uocallsub"></a>
## UO.CallSub

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-callsub-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CallSub(object? subrutineName);
```

Lanza el delegado C# previamente registrado en la ejecución actual mediante RegisterRoutine(nombre, controlador). La llamada devuelve el control antes de que complete el ayudante; Una tarea registrada no se puede imponer a sí misma.

<a name="entry-api-uo-callsub-parámetros"></a>
### Parámetros

- `subrutineName` es el nombre de cadena dado por RegisterRoutine. Se eliminan los espacios en blanco alrededor de los bordes; Las búsquedas de nombres registrados no distinguen entre mayúsculas y minúsculas.

<a name="entry-api-uo-callsub-valor-devuelto"></a>
### Valor devuelto

void - sin resultado; un nombre desconocido CallSub provoca un error y se omite volver a ejecutar un nombre ya activo.

<a name="entry-api-uo-callsub-comportamiento"></a>
### Comportamiento

`UO.FunRunning(name) == 0` también puede ocurrir inmediatamente después de solicitar la cancelación. No significa que el callback anterior haya terminado su bloque `finally`. Otro `CallSub` o `Exec` para el mismo nombre local se omite hasta que el trabajador anterior termina realmente.

- El registro y las tareas pertenecen a la misma ejecución. Otro personaje, perfil o ejecución posterior tiene su propio registro.
- RegisterRoutine acepta `Action`, `Func<Task>` o un delegado con una serie de argumentos de cadena para Exec. Eliminar el registro no ejecuta el código e impide realizar más búsquedas del nombre.
- El script principal debe permanecer activo mientras se necesitan sus ayudantes: una vez finalizado, las tareas se cancelan y se liberan los registros y suscripciones.
- FunRunning no es un índice de administrador. GetScriptsList y GetScriptState describen lanzamientos de archivos independientes; la devolución de llamada local no recibe un índice separado.
- El error de devolución de llamada se pasa al script principal en la siguiente verificación. Los bucles WaitAsync, UO.Wait y C# instrumentados admiten pausa, cancelación y procesamiento de cola de eventos.

<a name="entry-api-uo-callsub-archivos-c-cargados"></a>
### Archivos C# cargados

Además de los delegados locales, el administrador actual admite entradas C# cargadas explícitamente con una clave como Child.csx::Main. SubExists y FunRunning aceptan dicha clave; CallSub ejecuta el archivo sin Args y Exec("exec Child.csx::Main 'north gate' 42") pasa Args. La clave con espacios está entre comillas dentro de Exec. Se acepta un nombre corto único, un nombre ambiguo no selecciona un archivo aleatorio. El registro local tiene prioridad. El lanzamiento de un archivo obtiene su propio contexto y duración en el mundo/administrador actual; Los delegados locales pertenecen a la ejecución que los registró.

<a name="entry-api-uo-callsub-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-callsub-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.CallSub("Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-callsub-1-iniciar-observador-y-continuar-principal---guión-directo"></a>
#### 1. Iniciar observador y continuar Principal - guión directo

**Parámetros y flujo de ejecución:**

- WeightWatch es el nombre del procedimiento siguiente. Main regresa 77 sin esperar tres muestras; 77 es el resultado de Main, no CallSub.
- Guarde el ejemplo como un archivo separado, cárguelo en IDE/manager y ejecute Main para que el resto de los procedimientos terminen en el directorio. WeightWatch/ManaWatch - procedimientos de entrenamiento completamente definidos aquí: tres mediciones de peso/mana con un intervalo de UO.Wait(1000), es decir, 1000 ms, salida solo al entrar al mundo. Este no es un monitoreo continuo; una pausa puede prolongar el tiempo. Para el ejemplo con dos tareas, se debe permitir el inicio simultáneo de procedimientos.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);
return 77;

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

<a name="entry-api-uo-callsub-2-no-reiniciar-una-tarea-activa-o-suspendida---función-de-script"></a>
#### 2. No reiniciar una tarea activa o suspendida - función de script

**Parámetros y flujo de ejecución:**

- StartIfIdle verifica primero la definición y luego la actividad. false significa que la solicitud no fue enviada. true significa que solo se envió la solicitud CallSub, no la confirmación de inicio o finalización.
- Guarde el ejemplo como un archivo separado, cárguelo en IDE/manager y ejecute Main para que el resto de los procedimientos terminen en el directorio. WeightWatch/ManaWatch - procedimientos de entrenamiento completamente definidos aquí: tres mediciones de peso/mana con un intervalo de UO.Wait(1000), es decir, 1000 ms, salida solo al entrar al mundo. Este no es un monitoreo continuo; una pausa puede prolongar el tiempo. Para el ejemplo con dos tareas, se debe permitir el inicio simultáneo de procedimientos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
    var launched = StartIfIdle("WeightWatch");
    while (UO.FunRunning("WeightWatch") != 0)
        await WaitAsync(25);
    return launched;
    return null;
}

dynamic StartIfIdle(dynamic name)
{
    if (!(Truth(UO.SubExists(name))))
    {
        return false;
    }

    if (Truth(UO.FunRunning(name)))
    {
        return false;
    }

    UO.CallSub(name);
    return true;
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
```

<a name="entry-api-uo-callsub-3-dos-observadores-independientes-clase-de-escenario"></a>
#### 3. Dos observadores independientes: clase de escenario

**Parámetros y flujo de ejecución:**

- El primer CallSub comienza con WeightWatch, el segundo - ManaWatch. Las ejecuciones son independientes y no intercambian variables locales; el orden de su salida no está garantizado.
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
        UO.CallSub("WeightWatch");
        UO.CallSub("ManaWatch");
        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-callsub-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-callsub-uocallsubsubrutinename--uocallsubstring"></a>
#### `UO.CallSub(subrutineName)` — `UO.CallSub(String)`

**Parámetros:** `subrutineName` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ES-Runtime-Helpers-C#helper-caa7d4eeab0ee40d).
- [`InjectionScript.Runtime.InjectionApiUO.CallSub`](ES-Runtime-Helpers-B#helper-b956df90f4c1f5ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](ES-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(subrutineName)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "CallSub":
                string called = Convert.ToString(arguments[0]) ?? "";
                if (Exists(called)) Start(called);
                else if (events is ICSharpScriptHost host && host.HasCSharpScript(called)) host.ExecuteCSharpScript("exec \"" + called + "\"");
                else throw new ArgumentException($"Register the C# routine or load a C# script entry named '{called}' before calling it.");
                return true;
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CallSub(string subrutineName) => bridge.Exec(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-canchangename"></a>

[Українська](UO-Commands-03#entry-api-uo-canchangename) · [Русский](RU-UO-Commands-03#entry-api-uo-canchangename) · [English](EN-UO-Commands-02#entry-api-uo-canchangename) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canchangename) · [Français](FR-UO-Commands-03#entry-api-uo-canchangename) · [Italiano](IT-UO-Commands-03#entry-api-uo-canchangename) · [Español](ES-UO-Commands-03#entry-api-uo-canchangename) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canchangename) · [日本語](JA-UO-Commands-03#entry-api-uo-canchangename) · [한국어](KO-UO-Commands-03#entry-api-uo-canchangename)

<a name="entry-api-uo-canchangename-uocanchangename"></a>
## UO.CanChangeName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-canchangename-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.CanChangeName(object? id);
```

Comprueba el signo conocido del cliente sobre la capacidad de cambiar el nombre de mobile.

<a name="entry-api-uo-canchangename-parámetros"></a>
### Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.

<a name="entry-api-uo-canchangename-valor-devuelto"></a>
### Valor devuelto

int 1 - cargado mobile tiene el atributo IsRenamable. int 0: falta el atributo, el objeto no es mobile, desconocido o eliminado. Este es el último permiso del servidor, por ejemplo para una mascota. El comando no cambia el nombre del objeto y no garantiza que el servidor acepte una solicitud posterior.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-canchangename-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- Este es el último permiso del servidor, por ejemplo para una mascota. El comando no cambia el nombre del objeto y no garantiza que el servidor acepte una solicitud posterior.

<a name="entry-api-uo-canchangename-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-canchangename-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CanChangeName("self");
UO.Print("CanChangeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-canchangename-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- El argumento self selecciona explícitamente su carácter. estado: 1/0 únicamente.
- Este es el último permiso del servidor, por ejemplo para una mascota. El comando no cambia el nombre del objeto y no garantiza que el servidor acepte una solicitud posterior.

```csharp
var state = UO.CanChangeName("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canchangename-2-marque-seleccionado-mobile---función-de-script"></a>
#### 2. Marque seleccionado mobile - función de script

**Parámetros y flujo de ejecución:**

- IsNpc excluye sujeto y objeto desconocido. El objetivo almacena un único serial en lugar de una referencia activa a un lasttarget cambiante.
- El resultado se refiere al campo IsRenamable. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.CanChangeName(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canchangename-3-comparar-el-estado-antes-y-después-de-la-pausa---clase-de-script"></a>
#### 3. Comparar el estado antes y después de la pausa - clase de script

**Parámetros y flujo de ejecución:**

- UO.Wait(500): pausa en milisegundos. Después, se comprueba por separado que mobile todavía existe.
- Se comparan dos fotografías. Es posible que se pierdan los cambios intermedios y esta no es una suscripción continua a los eventos del servidor.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.CanChangeName(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.CanChangeName(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-canchangename-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-canchangename-uocanchangenameid--uocanchangenameany"></a>
#### `UO.CanChangeName(id)` — `UO.CanChangeName(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CanChangeName`](ES-Runtime-Helpers-E#helper-ef0b888b7853bffc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](ES-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelallmenuhooks"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [English](EN-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Français](FR-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Español](ES-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelallmenuhooks)

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-cancelallmenuhooks-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CancelAllMenuHooks();
```

Elimina todos los enlaces automáticos registrados de los menús antiguos del servidor cliente.

<a name="entry-api-uo-cancelallmenuhooks-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-cancelallmenuhooks-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-cancelallmenuhooks-comportamiento"></a>
### Comportamiento

- Llama al administrador ClearMenuHooks. Se eliminan las reglas de selección únicas y persistentes, incluidas AutoMenu y WaitMenu. Este comando no cierra los menús ya abiertos; CloseMenu se utiliza para esto.

<a name="entry-api-uo-cancelallmenuhooks-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-cancelallmenuhooks-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-1-eliminar-todos-los-ganchos-script-directo"></a>
#### 1. Eliminar todos los ganchos: script directo

**Parámetros y flujo de ejecución:**

- La eliminación se aplica a todo el conjunto de enlaces del menú del cliente.

```csharp
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-2-restringir-acción-automenu---función-de-script"></a>
#### 2. Restringir acción AutoMenu - función de script

**Parámetros y flujo de ejecución:**

- El anzuelo se retira inmediatamente; Los menús futuros coincidentes ya no se seleccionan automáticamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="entry-api-uo-cancelallmenuhooks-3-detener-la-selección-automática-y-cerrar-el-menú---clase-de-script"></a>
#### 3. Detener la selección automática y cerrar el menú - clase de script

**Parámetros y flujo de ejecución:**

- El primer comando elimina los ganchos; el segundo cancela por separado los menús antiguos abiertos.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelallmenuhooks-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks--uocancelallmenuhooks"></a>
#### `UO.CancelAllMenuHooks()` — `UO.CancelAllMenuHooks()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-5d0fb477b04eb64e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](ES-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelmove"></a>

<a name="entry-api-uo-cancelmove-uocancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="entry-api-uo-cancelmove-uo-cancelmove-firmas-de-c"></a>
<a name="entry-api-uo-cancelmove-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CancelMove();
```

Llama a `UO.MoveOff()` para establecer el indicador heredado `MoveEnabled` en `false` en la ejecución actual.

<a name="entry-api-uo-cancelmove-uo-cancelmove-parámetros"></a>
<a name="entry-api-uo-cancelmove-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-cancelmove-uo-cancelmove-valor-devuelto"></a>
<a name="entry-api-uo-cancelmove-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-cancelmove-uo-cancelmove-comportamiento"></a>
<a name="entry-api-uo-cancelmove-comportamiento"></a>
### Comportamiento

- Llama a `UO.MoveOff()` para establecer el indicador heredado `MoveEnabled` en `false` en la ejecución actual. `UO.MoveOn()` vuelve a establecer el indicador en `true`. Para detener un `Follow` o una ruta activa, llama a `UO.MoverStop()`.

<a name="entry-api-uo-cancelmove-uo-cancelmove-scripts-independientes-de-c"></a>
<a name="entry-api-uo-cancelmove-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-cancelmove-uo-cancelmove-ejemplo-sencillo"></a>
<a name="entry-api-uo-cancelmove-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-1-denegar-movimiento---guión-directo"></a>
<a name="entry-api-uo-cancelmove-1-establecer-moveenabled-en-false--script-directo"></a>
#### 1. Establecer MoveEnabled en false — script directo

**Parámetros y flujo de ejecución:**

- `UO.CancelMove()` → `MoveEnabled=false`.

```csharp
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-2-permitir-movimiento-nuevamente---función-de-script"></a>
<a name="entry-api-uo-cancelmove-2-restaurar-moveenabled--función-de-script"></a>
#### 2. Restaurar MoveEnabled — función de script

**Parámetros y flujo de ejecución:**

- `UO.MoveOn()` vuelve a establecer el indicador en `true`.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-3-parada-de-protección-si-no-hay-conexión-clase-de-script"></a>
<a name="entry-api-uo-cancelmove-3-parada-de-protección-si-no-hay-conexión-clase-de-script"></a>
#### 3. Parada de protección si no hay conexión: clase de script

**Parámetros y flujo de ejecución:**

- Para detener un `Follow` o una ruta activa, llama a `UO.MoverStop()`.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelmove-uo-cancelmove-implementación-del-comando"></a>
<a name="entry-api-uo-cancelmove-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-cancelmove-uo-cancelmove-uocancelmove--uocancelmove"></a>
<a name="entry-api-uo-cancelmove-uocancelmove--uocancelmove"></a>
#### `UO.CancelMove()` — `UO.CancelMove()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-0b81f3e8d845601e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](ES-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-cancelmove-uo-dir"></a>


<a name="entry-api-uo-canceltrade"></a>

[Українська](UO-Commands-03#entry-api-uo-canceltrade) · [Русский](RU-UO-Commands-03#entry-api-uo-canceltrade) · [English](EN-UO-Commands-02#entry-api-uo-canceltrade) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canceltrade) · [Français](FR-UO-Commands-03#entry-api-uo-canceltrade) · [Italiano](IT-UO-Commands-03#entry-api-uo-canceltrade) · [Español](ES-UO-Commands-03#entry-api-uo-canceltrade) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canceltrade) · [日本語](JA-UO-Commands-03#entry-api-uo-canceltrade) · [한국어](KO-UO-Commands-03#entry-api-uo-canceltrade)

<a name="entry-api-uo-canceltrade-uocanceltrade"></a>
## UO.CancelTrade

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-canceltrade-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.CancelTrade(object? tradeNum);
```

Cancela el intercambio seleccionado y cierra su ventana.

<a name="entry-api-uo-canceltrade-parámetros"></a>
### Parámetros

- `tradeNum` — Entero: número de ventana actual de 1 a TradeCount(). 0 y valores negativos no están permitidos. Esto no es serial.

<a name="entry-api-uo-canceltrade-valor-devuelto"></a>
### Valor devuelto

int: 1 (condición cumplida): la ventana se encuentra, se cierra y se envía una solicitud de cancelación mediante cierre; 0 (condición no cumplida): sin ventana. Esto no es esperar una respuesta del servidor. Cancelar nuevamente la ventana cerrada no envía el segundo paquete.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-canceltrade-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-canceltrade-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-canceltrade-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.CancelTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-canceltrade-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- La llamada se realiza una vez, el resultado se almacena en valor/resultado. 0 es el primer índice, 1 es el primer número (consulte la sintaxis de este comando). HEX muestra el serial numérico; Convertir.ToString: número o cadena.

```csharp
var result = UO.CancelTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-2-otros-scripts-y-opciones-función-de-script"></a>
#### 2. Otros scripts y opciones: función de script

**Parámetros y flujo de ejecución:**

- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.CancelTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
#### 3. Ayudante completo con todas las funciones: clase de script

**Parámetros y flujo de ejecución:**

- El ayudante se proporciona en su totalidad y, de hecho, se llama desde Main. Las comprobaciones de rango/ID reducen el riesgo de error, pero las llamadas múltiples no son atómicas: la ventana puede cambiar entre ellas. Para la acción expectedPartner — carácter serial guardado; Esta no es una revisión del precio o contenido del intercambio.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.CancelTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-canceltrade-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-canceltrade-uocanceltradetradenum--uocanceltradeany"></a>
#### `UO.CancelTrade(tradeNum)` — `UO.CancelTrade(Any)`

**Parámetros:** `tradeNum` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-6adf0f3d34b02c99).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`](ES-Runtime-Helpers-4#helper-475068583e9a6c9f): `bridge.CancelTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "canceltrade": return new InjectionValue(bridge.CancelTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelwaittarget"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelwaittarget) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelwaittarget) · [English](EN-UO-Commands-02#entry-api-uo-cancelwaittarget) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Français](FR-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Español](ES-UO-Commands-03#entry-api-uo-cancelwaittarget) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelwaittarget) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelwaittarget) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelwaittarget)

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget"></a>
## UO.CancelWaitTarget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-cancelwaittarget-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CancelWaitTarget();
```

Borra las respuestas en forma de cruz preparadas.

<a name="entry-api-uo-cancelwaittarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-cancelwaittarget-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="entry-api-uo-cancelwaittarget-comportamiento"></a>
### Comportamiento

- Las respuestas ya enviadas al servidor no se recuperan.
- El cursor abierto permanece activo; se puede procesar manualmente más tarde.
- La cola es común al cliente: su limpieza se aplica a las respuestas preparadas de todos los procedimientos.

<a name="entry-api-uo-cancelwaittarget-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-cancelwaittarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CancelWaitTarget");
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-1-no-estar-preparado---guión-directo"></a>
#### 1. No estar preparado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Se elimina la respuesta pendiente a self.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-2-reemplazar-un-punto-previamente-preparado---función-de-script"></a>
#### 2. Reemplazar un punto previamente preparado - función de script

**Parámetros y flujo de ejecución:**

- 1445/1690/0 es un ejemplo de un nuevo punto en el mundo.
- Las respuestas antiguas se eliminan antes de establecer una nueva meta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="entry-api-uo-cancelwaittarget-3-rechazar-después-del-tiempo-de-espera---clase-de-script"></a>
#### 3. Rechazar después del tiempo de espera - clase de script

**Parámetros y flujo de ejecución:**

- UO.Wait=1000 ms es una limitación de este ejemplo.
- Se comprueba la cola restante, no el éxito de la habilidad. Si no hay un punto de mira del servidor, el siguiente comando externo no recibirá la respuesta anterior.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelwaittarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget--uocancelwaittarget"></a>
#### `UO.CancelWaitTarget()` — `UO.CancelWaitTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-8a41c22f02754ec9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](ES-Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cast"></a>

[Українська](UO-Commands-03#entry-api-uo-cast) · [Русский](RU-UO-Commands-03#entry-api-uo-cast) · [English](EN-UO-Commands-03#entry-api-uo-cast) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cast) · [Français](FR-UO-Commands-03#entry-api-uo-cast) · [Italiano](IT-UO-Commands-03#entry-api-uo-cast) · [Español](ES-UO-Commands-03#entry-api-uo-cast) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cast) · [日本語](JA-UO-Commands-03#entry-api-uo-cast) · [한국어](KO-UO-Commands-03#entry-api-uo-cast)

<a name="entry-api-uo-cast-uocast"></a>
## UO.Cast

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-cast-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Cast(object? spellName);
```

Solicita el uso de un hechizo por su nombre. Exactamente un parámetro: spellName, por ejemplo UO.Cast("Heal"). El objetivo se selecciona por separado: con el mouse usando la mira que aparece o mediante WaitTargetObject antes de Cast. Aceptar una solicitud no confirma un efecto exitoso.

<a name="entry-api-uo-cast-parámetros"></a>
### Parámetros

- `spellName` - Línea obligatoria: el nombre en inglés del hechizo entre comillas: "Heal", "Cure", "Greater Heal". Los nombres no se traducen junto con la interfaz. El diccionario también reconoce alias integrados y deletrea palabras. El número ID, incluida la cadena "29", el objetivo, la distancia, la notoriedad, maxZ y la espera no son parámetros de Cast. [Todos los nombres y escuelas](ES-Spell-Catalog).

<a name="entry-api-uo-cast-valor-devuelto"></a>
### Valor devuelto

int: 1/true—el cliente aceptó la solicitud; 0/false: el nombre no se reconoce o la solicitud se rechaza localmente. Puedes escribir if UO.Cast("Heal") {... } o comparar con 1/true. Estos no son hechizos ID ni pruebas de curación/daño. Un argumento faltante o adicional provoca un error. El comando no espera apuntar y completar el hechizo.

<a name="entry-api-uo-cast-comportamiento"></a>
### Comportamiento

- Forma única: UO.Cast(spellName). No hay argumentos segundos ni posteriores. La búsqueda de un objetivo, la preparación de una respuesta, la espera y la limpieza se realizan mediante comandos separados.
- Para seleccionar manualmente, borre su cola anterior CancelWaitTarget, llame a Cast y haga clic en el objeto deseado con la mira. Cast por sí solo no borra la cola: el script podría haberlo preparado con antelación.
- Para un objetivo automático, primero llame a WaitTargetObject(serial/alias), luego a Cast(nombre). Esta orden le permite responder al objetivo rápido del servidor. Para hechizos sin alcance, no prepares una respuesta.
- El servidor determina la disponibilidad, los recursos, el objetivo válido, el alcance y el efecto del hechizo. Un resultado positivo sólo confirma la aceptación local de la solicitud.
- La cola preparada puede permanecer desatendida si falla el servidor. Elimínelo CancelWaitTarget después de una espera limitada o una falla local. No ejecute otros scripts en paralelo con el objetivo.
- Una solicitud aceptada actualiza TicksSpell. Cast no espera a que HP sea animado, curado o cambiado. El catálogo ID explica el protocolo interno, pero no reemplaza el nombre en el argumento.

<a name="entry-api-uo-cast-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-cast-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Cast("Cure");
UO.Print("Cast: " + Convert.ToString(result));
```

<a name="entry-api-uo-cast-1-cura-seleccione-el-objetivo-con-el-mouse---script-directo"></a>
#### 1. Cura: seleccione el objetivo con el mouse - script directo

**Parámetros y flujo de ejecución:**

- La cura es el único argumento para Cast. Después del lanzamiento, selecciona el personaje con la vista del juego. Comprueba el fallo del servidor y el resultado del juego.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-cast-2-curar-objetivo-separado-para-usted---función-de-script"></a>
#### 2. Curar: objetivo separado para usted - función de script

**Parámetros y flujo de ejecución:**

- self — argumento WaitTargetObject; Sanar es el único argumento de Cast. 3000: tres segundos para apuntar en este ejemplo, no es garantía de que se complete la curación. Finalmente elimina la respuesta restante y en caso de error.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-cast-3-función-completa-para-el-aliado-seleccionado---clase-de-escenario"></a>
#### 3. Función completa para el aliado seleccionado - clase de escenario

**Parámetros y flujo de ejecución:**

- spellName, objetivo, cleanupDelayMs: parámetros de su función CastAtObject, no sobrecargar UO.Cast. Internamente, Cast solo acepta spellName. ASC convierte la cadena ID en un número; 4000 — retraso en el borrado de la cola. true significa aceptación de la solicitud, no éxito del tratamiento.

<a name="entry-api-uo-cast-hechizos--hechizos"></a>
### Hechizos / Hechizos

[Hechizos/Hechizos](ES-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cast-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-cast-uocastspellname--uocaststring"></a>
#### `UO.Cast(spellName)` — `UO.Cast(String)`

**Parámetros:** `spellName` (String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Cast`](ES-Runtime-Helpers-F#helper-fc74e9e407031700).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").")`.
- [`InjectionScript.Runtime.InjectionApiUO.CastCore`](ES-Runtime-Helpers-0#helper-03658929093ca8af): `CastCore(spellName)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Cast(string spellName)

        {

            if (NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _))

            {

                SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").");

                return 0;

            }

            return CastCore(spellName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-castability"></a>

[Українська](UO-Commands-03#entry-api-uo-castability) · [Русский](RU-UO-Commands-03#entry-api-uo-castability) · [English](EN-UO-Commands-03#entry-api-uo-castability) · [Deutsch](DE-UO-Commands-03#entry-api-uo-castability) · [Français](FR-UO-Commands-03#entry-api-uo-castability) · [Italiano](IT-UO-Commands-03#entry-api-uo-castability) · [Español](ES-UO-Commands-03#entry-api-uo-castability) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-castability) · [日本語](JA-UO-Commands-03#entry-api-uo-castability) · [한국어](KO-UO-Commands-03#entry-api-uo-castability)

<a name="entry-api-uo-castability-uocastability"></a>
## UO.CastAbility

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-castability-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.CastAbility(object? abilityId);
```

Alterna la habilidad actualmente seleccionada del arma actual a través de UseAbility: al llamar nuevamente a una habilidad ya seleccionada se anula su selección.

<a name="entry-api-uo-castability-parámetros"></a>
### Parámetros

- `abilityId` — Nombre de habilidad o cadena numérica resuelta por ResolveClassicUOAbilityId; el valor desconocido da 0.

<a name="entry-api-uo-castability-valor-devuelto"></a>
### Valor devuelto

int 1 — el cliente llamó a la habilidad primaria/secundaria actual; 0: sin personaje, ID desconocido o la habilidad no coincide con el arma actual.

<a name="entry-api-uo-castability-comportamiento"></a>
### Comportamiento

- 1 describe la aceptación de una solicitud de cliente, en lugar de un éxito o cancelación de recursos por parte del servidor. ID, que no es la habilidad primaria/secundaria actual, devuelve 0 incluso si está en el directorio.
- GameActions.UsePrimaryAbility/UseSecondaryAbility verifique el bit 0x80. Cuando el bit esté apagado, deselecciona la otra opción y envía la habilidad seleccionada; cuando ya esté habilitado, envíe ID 0 para deshabilitarlo. Luego se cambia el bit. Al devolver 1 se confirma la llamada a esta rama del cliente, incluido el cierre.

<a name="entry-api-uo-castability-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-castability-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CastAbility(UO.GetAbilityID("Armor Ignore"));
UO.Print("CastAbility: " + Convert.ToString(result));
```

<a name="entry-api-uo-castability-1-resolver-nombre-de-habilidad-secuencia-de-comandos-directa"></a>
#### 1. Resolver nombre de habilidad: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- La disponibilidad en el catálogo es independiente de la combinación de armas.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-castability-2-llamar-por-nombre---función-de-script"></a>
#### 2. Llamar por nombre - función de script

**Parámetros y flujo de ejecución:**

- El nombre se resuelve en ID y se compara con el arma actual.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="entry-api-uo-castability-3-id-no-válido---clase-de-script"></a>
#### 3. ID no válido - clase de script

**Parámetros y flujo de ejecución:**

- Zero está fuera del directorio y devuelve 0 sin activación.

<a name="entry-api-uo-castability-hechizos--hechizos"></a>
### Hechizos / Hechizos

[Hechizos/Hechizos](ES-Spell-Catalog)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-castability-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-castability-uocastabilityabilityid--uocastabilityinteger"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(Integer)`

**Parámetros:** `abilityId` (Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](ES-Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](ES-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="entry-api-uo-castability-uocastabilityabilityid--uocastabilitystring"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(String)`

**Parámetros:** `abilityId` (Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](ES-Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](ES-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](ES-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-casttoobject"></a>

[Українська](UO-Commands-03#entry-api-uo-casttoobject) · [Русский](RU-UO-Commands-03#entry-api-uo-casttoobject) · [English](EN-UO-Commands-03#entry-api-uo-casttoobject) · [Deutsch](DE-UO-Commands-03#entry-api-uo-casttoobject) · [Français](FR-UO-Commands-03#entry-api-uo-casttoobject) · [Italiano](IT-UO-Commands-03#entry-api-uo-casttoobject) · [Español](ES-UO-Commands-03#entry-api-uo-casttoobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-casttoobject) · [日本語](JA-UO-Commands-03#entry-api-uo-casttoobject) · [한국어](KO-UO-Commands-03#entry-api-uo-casttoobject)

<a name="entry-api-uo-casttoobject-uocasttoobject"></a>
## UO.CastToObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-casttoobject-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.CastToObject(object? spellName, object? objID);
```

Coloca un objetivo de objeto en espera y envía un hechizo por nombre o numérico ID.

<a name="entry-api-uo-casttoobject-parámetros"></a>
### Parámetros

- `spellName` - string con el nombre del hechizo, incluyendo un guión bajo en lugar de un espacio, o un ID numérico para puente.Cast.
- `objID` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

<a name="entry-api-uo-casttoobject-valor-devuelto"></a>
### Valor devuelto

int/boolean result 1: el cliente aceptó la solicitud Cast; 0 — solicitud rechazada. El servidor no confirma el éxito del hechizo.

<a name="entry-api-uo-casttoobject-comportamiento"></a>
### Comportamiento

- La forma de cadena pasa por CastAtTarget; la forma numérica pone WaitTargetObject, luego puente.Cast. Si Cast falla, el objetivo pendiente se cancela. Tras la aceptación, ticksSpell se actualiza.
- El puente rechaza spellId no positivo, sin conexión y con carácter inactivo. El cronómetro marca el envío, no el final del reparto; el resultado del impacto sobre el objeto depende del servidor.

<a name="entry-api-uo-casttoobject-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-casttoobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.CastToObject("Heal", "self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-casttoobject-1-date-un-capricho---guión-directo"></a>
#### 1. Date un capricho - guión directo

**Parámetros y flujo de ejecución:**

- Heal convierte a self en el objetivo del siguiente cursor del servidor.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

<a name="entry-api-uo-casttoobject-2-numérico-id---función-de-script"></a>
#### 2. Numérico ID - función de script

**Parámetros y flujo de ejecución:**

- La forma numérica pasa ID 4 al cliente; 1 significa enviar una solicitud.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="entry-api-uo-casttoobject-3-comprobar-objeto-seleccionado-clase-de-secuencia-de-comandos"></a>
#### 3. Comprobar objeto seleccionado: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Una verificación de existencia local ayuda a evitar el uso del lasttarget que falta.

<a name="entry-api-uo-casttoobject-hechizos--hechizos"></a>
### Hechizos / Hechizos

[Hechizos/Hechizos](ES-Spell-Catalog)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-casttoobject-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-casttoobject-uocasttoobjectspellname-objid--uocasttoobjectanyany"></a>
#### `UO.CastToObject(spellName, objID)` — `UO.CastToObject(Any,Any)`

**Parámetros:** `spellName` (Any), `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-dead15661a0b61b8).
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](ES-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](ES-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](ES-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "casttoobject":

                    if (arguments[0].Kind == InjectionValueKind.String)

                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;



                    WaitTargetObject(Arg(1));

                    int castAccepted = bridge.Cast(Arg(0));

                    if (castAccepted != 0)

                    {

                        ticksSpell = Timer();

                        return InjectionValue.True;

                    }



                    bridge.CancelTarget();

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changejournallength"></a>

[Українська](UO-Commands-03#entry-api-uo-changejournallength) · [Русский](RU-UO-Commands-03#entry-api-uo-changejournallength) · [English](EN-UO-Commands-03#entry-api-uo-changejournallength) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changejournallength) · [Français](FR-UO-Commands-03#entry-api-uo-changejournallength) · [Italiano](IT-UO-Commands-03#entry-api-uo-changejournallength) · [Español](ES-UO-Commands-03#entry-api-uo-changejournallength) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changejournallength) · [日本語](JA-UO-Commands-03#entry-api-uo-changejournallength) · [한국어](KO-UO-Commands-03#entry-api-uo-changejournallength)

<a name="entry-api-uo-changejournallength-uochangejournallength"></a>
## UO.ChangeJournalLength

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-changejournallength-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ChangeJournalLength(object? newLength);
```

Cambia el límite del historial de registro del cliente que se conserva.

<a name="entry-api-uo-changejournallength-parámetros"></a>
### Parámetros

- `newLength` — Número de registros para convertir a int. Límites de tiempo de ejecución a continuación a 1; JournalManager límites desde arriba Constantes.MAX_JOURNAL_HISTORY_COUNT.

<a name="entry-api-uo-changejournallength-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-changejournallength-comportamiento"></a>
### Comportamiento

- Guarda el estado.JournalLength, luego llama a SetJournalLength. JournalManager reduce el historial existente eliminando las entradas más antiguas hasta un nuevo límite. Las entradas filtradas y la visualización de registros son mecanismos separados.

<a name="entry-api-uo-changejournallength-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-changejournallength-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ChangeJournalLength");
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-1-historial-en-registros-100---guión-directo"></a>
#### 1. Historial en registros 100 - guión directo

**Parámetros y flujo de ejecución:**

- El nuevo límite limita la cantidad de registros guardados.

```csharp
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-2-historial-mínimo-función-de-secuencia-de-comandos"></a>
#### 2. Historial mínimo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Cuando se reduce el límite, se eliminan las entradas antiguas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

<a name="entry-api-uo-changejournallength-3-entrada-nula-clase-de-secuencia-de-comandos"></a>
#### 3. Entrada nula: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El cero se normaliza a 1 en lugar de borrar el registro.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ChangeJournalLength(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-changejournallength-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-changejournallength-uochangejournallengthnewlength--uochangejournallengthany"></a>
#### `UO.ChangeJournalLength(newLength)` — `UO.ChangeJournalLength(Any)`

**Parámetros:** `newLength` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-F#helper-fe4fd1249a6c11f9).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](ES-Runtime-Helpers-3#helper-3faa5230498c7973): `bridge.SetJournalLength(state.JournalLength)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changeprofile"></a>

[Українська](UO-Commands-03#entry-api-uo-changeprofile) · [Русский](RU-UO-Commands-03#entry-api-uo-changeprofile) · [English](EN-UO-Commands-03#entry-api-uo-changeprofile) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changeprofile) · [Français](FR-UO-Commands-03#entry-api-uo-changeprofile) · [Italiano](IT-UO-Commands-03#entry-api-uo-changeprofile) · [Español](ES-UO-Commands-03#entry-api-uo-changeprofile) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changeprofile) · [日本語](JA-UO-Commands-03#entry-api-uo-changeprofile) · [한국어](KO-UO-Commands-03#entry-api-uo-changeprofile)

<a name="entry-api-uo-changeprofile-uochangeprofile"></a>
## UO.ChangeProfile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-changeprofile-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.ChangeProfile(object? name);
```

Cambia el perfil seleccionado para la siguiente conexión de autocliente cuando se desconecta la sesión.

<a name="entry-api-uo-changeprofile-parámetros"></a>
### Parámetros

- `name`: nombre de perfil/personaje guardado resuelto por TryResolveProfileCharacter para el fragmento seleccionado. Un nombre vacío/desconocido da -4.

<a name="entry-api-uo-changeprofile-valor-devuelto"></a>
### Valor devuelto

int: 0 — la selección está preparada; -2 — la sesión del administrador o la conexión/mundo del juego está activa; -3 — se ejecuta más de un script; -4: el nombre/fragmento del perfil no está permitido.

<a name="entry-api-uo-changeprofile-comportamiento"></a>
### Comportamiento

- ChangeProfile pasa fragmento/carácter vacío; ExtChangeProfile permite fragmentos y caracteres explícitos. En la sesión del administrador, debe seleccionar otra sesión en ClassicUO Manager; la sesión en ejecución guarda su perfil.
- Si tiene éxito, guarda y descarga el perfil actual, cambia LastServerName, guarda la configuración y asigna el siguiente carácter. La conexión en sí no se inicia; Connect se llama por separado.

<a name="entry-api-uo-changeprofile-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-changeprofile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-changeprofile-1-verificar-código-de-falla---script-directo"></a>
#### 1. Verificar código de falla - script directo

**Parámetros y flujo de ejecución:**

- Utilice el nombre del perfil guardado real; un código negativo describe una falla.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-changeprofile-2-nombre-vacío---función-de-script"></a>
#### 2. Nombre vacío - función de script

**Parámetros y flujo de ejecución:**

- Un cliente independiente deshabilitado sin ninguna otra infracción devuelve -4 para un nombre vacío.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-changeprofile-3-conexión-después-de-una-selección-exitosa---clase-de-script"></a>
#### 3. Conexión después de una selección exitosa - clase de script

**Parámetros y flujo de ejecución:**

- Connect se llama solo después del código 0; La respuesta del servidor aún no ha sido confirmada.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-changeprofile-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**Parámetros:** `name` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-4#helper-48e2e9ffdaced83c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](ES-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charname"></a>

[Українська](UO-Commands-03#entry-api-uo-charname) · [Русский](RU-UO-Commands-03#entry-api-uo-charname) · [English](EN-UO-Commands-03#entry-api-uo-charname) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charname) · [Français](FR-UO-Commands-03#entry-api-uo-charname) · [Italiano](IT-UO-Commands-03#entry-api-uo-charname) · [Español](ES-UO-Commands-03#entry-api-uo-charname) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charname) · [日本語](JA-UO-Commands-03#entry-api-uo-charname) · [한국어](KO-UO-Commands-03#entry-api-uo-charname)

<a name="entry-api-uo-charname-uocharname"></a>
## UO.CharName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-charname-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.CharName();
```

Lee el nombre del personaje.

<a name="entry-api-uo-charname-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-charname-valor-devuelto"></a>
### Valor devuelto

string es un nombre conocido por el cliente. Una cadena vacía significa un valor vacío/desconocido o ningún objeto. Esto no es serial ni una ruta de perfil. El nombre/título del juego no está traducido al idioma IDE.

<a name="entry-api-uo-charname-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-charname-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-charname-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.CharName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-charname-1-mostrar-texto-después-de-iniciar-sesión-script-directo"></a>
#### 1. Mostrar texto después de iniciar sesión: script directo

**Parámetros y flujo de ejecución:**

- No hay parámetros: se lee self.
- La cadena vacía se maneja explícitamente; este no es el texto "0".

```csharp
var text = UO.CharName();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charname-2-agregar-texto-al-mensaje-de-registro-función-de-secuencia-de-comandos"></a>
#### 2. Agregar texto al mensaje de registro: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se lee su carácter, el valor se almacena como una línea.
- El operador + une cadenas; Convert.ToString no es necesario para este resultado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharName();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-charname-3-comparar-dos-instantáneas---clase-de-escenario"></a>
#### 3. Comparar dos instantáneas - clase de escenario

**Parámetros y flujo de ejecución:**

- Ambas llamadas se refieren a self; UO.Wait establece la pausa 1000 ms.
- La diferencia puede significar actualizar datos o abandonar el mundo. El ejemplo no cambia el nombre ni el título.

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
        var previous = UO.CharName();
        await Delay(1000);
        var current = UO.CharName();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charname-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-charname-uocharname--uocharname"></a>
#### `UO.CharName()` — `UO.CharName()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b325dfd5b1521cd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charprint"></a>

[Українська](UO-Commands-03#entry-api-uo-charprint) · [Русский](RU-UO-Commands-03#entry-api-uo-charprint) · [English](EN-UO-Commands-03#entry-api-uo-charprint) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charprint) · [Français](FR-UO-Commands-03#entry-api-uo-charprint) · [Italiano](IT-UO-Commands-03#entry-api-uo-charprint) · [Español](ES-UO-Commands-03#entry-api-uo-charprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [日本語](JA-UO-Commands-03#entry-api-uo-charprint) · [한국어](KO-UO-Commands-03#entry-api-uo-charprint)

<a name="entry-api-uo-charprint-uocharprint"></a>
## UO.CharPrint

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-charprint-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

Crea una inscripción visible solo para usted sobre el objeto cargado: por ejemplo, una marca del objetivo seleccionado o una advertencia sobre su personaje. Este no es el discurso del personaje ni el mensaje en la parte inferior de la ventana del juego.

<a name="entry-api-uo-charprint-parámetros"></a>
### Parámetros

- `id` es la serie del objeto, no graphic/type o una coordenada. UO.CharPrint en forma de tres argumentos también comprende self, lasttarget y los nombres de objetos almacenados. Para SenderID en UO.ClientPrintEx use un número, como UO.Hex2Int(UO.GetSerial("self")); Los alias de cadena no se resuelven como objetos allí.
- `color` es UO hue, no RGB. Se toman los bits 16 menos significativos del número; 0x0044 es un ejemplo. -1 se convierte en 0xFFFF en lugar de significar "cualquier color". El color ConColor no se utiliza aquí.

<a name="entry-api-uo-charprint-valor-devuelto"></a>
### Valor devuelto

Una llamada a un método con un tipo de retorno `void` se escribe como una declaración independiente C#; el resultado no se puede asignar ni comprobar. Completar la declaración no constituye una confirmación por parte del servidor del juego.

<a name="entry-api-uo-charprint-comportamiento"></a>
### Comportamiento

- El objeto debe existir en el mundo cargado y no debe eliminarse; El texto vacío o el objetivo faltante no se dibujan. El comando no descarga el objeto del servidor. El servidor y otros jugadores no reciben este mensaje. Sin la ventana del juego, la inscripción no se puede ver en el mundo; no reemplaza el syslog del administrador.
- UO.CharPrint(color, msg) selecciona su personaje. UO.CharPrint(id, color, msg) selecciona el objeto especificado. Ambos formularios utilizan la fuente 3. UO.ClientPrintEx requiere los cuatro argumentos en el orden ID del remitente, Color, Fuente, Texto.
- El número de fuente es UO, no el tamaño en puntos ni el nombre de fuente de Windows. El número está limitado al rango 0..255; La disponibilidad de una fuente específica depende de los archivos del juego. En el ejemplo, 3 es el número de fuente normal.
- GetSerial devuelve una cadena hexadecimal. Hex2Int lo convierte en un int antes de compararlo con el número 0; la cadena "0x00000000" no se puede marcar como el número 0.
- [UO.Print](ES-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](ES-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](ES-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](ES-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-charprint-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-charprint-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-1-uocharprint---1---guión-directo"></a>
#### 1. UO.CharPrint - 1 - guión directo

**Parámetros y flujo de ejecución:**

- La primera forma CharPrint coloca Listo encima de su carácter. ClientPrintEx lo recibe serial a través de UO.Hex2Int(UO.GetSerial("self")) y pasa explícitamente la fuente a 3. La inscripción no incluye ningún modo de juego.
- GetSerial devuelve una cadena hexadecimal. Hex2Int lo convierte en un int antes de compararlo con el número 0; la cadena "0x00000000" no se puede marcar como el número 0.

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-2-uocharprint--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.CharPrint — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- objetivo: serial del último objetivo. Cero significa que no hay nadie a quien etiquetar en este ejemplo. Objetivo seleccionado: solo firma local: el objetivo no es atacado y el objetivo del servidor activo no se completa.
- GetSerial devuelve una cadena hexadecimal. Hex2Int lo convierte en un int antes de compararlo con el número 0; la cadena "0x00000000" no se puede marcar como el número 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charprint-3-uocharprint---3---clase-de-escenario"></a>
#### 3. UO.CharPrint - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- ShowWeightWarning se declara en su totalidad a continuación. Compara el peso con un límite positivo conocido y escribe sobre su personaje sólo cuando está sobrecargada; no tira nada. Convertir.ToString convierte el peso en texto.
- GetSerial devuelve una cadena hexadecimal. Hex2Int lo convierte en un int antes de compararlo con el número 0; la cadena "0x00000000" no se puede marcar como el número 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charprint-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**Parámetros:** `color` (Integer/String), `msg` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ES-Runtime-Helpers-4#helper-4166d51365284e2d).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ES-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**Parámetros:** `color` (Integer/String), `msg` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ES-Runtime-Helpers-E#helper-e6466a2cd818449b).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ES-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**Parámetros:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ES-Runtime-Helpers-2#helper-23b284b581d4eff4).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ES-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**Parámetros:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ES-Runtime-Helpers-C#helper-c6b2d2eeab816add).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](ES-Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-chartitle"></a>

[Українська](UO-Commands-03#entry-api-uo-chartitle) · [Русский](RU-UO-Commands-03#entry-api-uo-chartitle) · [English](EN-UO-Commands-03#entry-api-uo-chartitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-chartitle) · [Français](FR-UO-Commands-03#entry-api-uo-chartitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-chartitle) · [Español](ES-UO-Commands-03#entry-api-uo-chartitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-chartitle) · [日本語](JA-UO-Commands-03#entry-api-uo-chartitle) · [한국어](KO-UO-Commands-03#entry-api-uo-chartitle)

<a name="entry-api-uo-chartitle-uochartitle"></a>
## UO.CharTitle

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-chartitle-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.CharTitle();
```

Lee el título del personaje.

<a name="entry-api-uo-chartitle-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-chartitle-valor-devuelto"></a>
### Valor devuelto

string es un título conocido por el cliente. Una cadena vacía significa un valor vacío/desconocido o ningún objeto. Esto no es serial ni una ruta de perfil. El nombre/título del juego no está traducido al idioma IDE.

<a name="entry-api-uo-chartitle-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-chartitle-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-chartitle-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.CharTitle();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-chartitle-1-mostrar-texto-después-de-iniciar-sesión-script-directo"></a>
#### 1. Mostrar texto después de iniciar sesión: script directo

**Parámetros y flujo de ejecución:**

- No hay parámetros: se lee self.
- La cadena vacía se maneja explícitamente; este no es el texto "0".

```csharp
var text = UO.CharTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-chartitle-2-agregar-texto-al-mensaje-de-registro-función-de-secuencia-de-comandos"></a>
#### 2. Agregar texto al mensaje de registro: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se lee su carácter, el valor se almacena como una línea.
- El operador + une cadenas; Convert.ToString no es necesario para este resultado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-chartitle-3-comparar-dos-instantáneas---clase-de-escenario"></a>
#### 3. Comparar dos instantáneas - clase de escenario

**Parámetros y flujo de ejecución:**

- Ambas llamadas se refieren a self; UO.Wait establece la pausa 1000 ms.
- La diferencia puede significar actualizar datos o abandonar el mundo. El ejemplo no cambia el nombre ni el título.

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
        var previous = UO.CharTitle();
        await Delay(1000);
        var current = UO.CharTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-chartitle-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-chartitle-uochartitle--uochartitle"></a>
#### `UO.CharTitle()` — `UO.CharTitle()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-abdb35ebecf059ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](ES-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charactertitle"></a>

[Українська](UO-Commands-03#entry-api-uo-charactertitle) · [Русский](RU-UO-Commands-04#entry-api-uo-charactertitle) · [English](EN-UO-Commands-03#entry-api-uo-charactertitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charactertitle) · [Français](FR-UO-Commands-03#entry-api-uo-charactertitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-charactertitle) · [Español](ES-UO-Commands-03#entry-api-uo-charactertitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charactertitle) · [日本語](JA-UO-Commands-03#entry-api-uo-charactertitle) · [한국어](KO-UO-Commands-03#entry-api-uo-charactertitle)

<a name="entry-api-uo-charactertitle-uocharactertitle"></a>
## UO.CharacterTitle

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-charactertitle-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.CharacterTitle();
```

Lee el título del personaje.

<a name="entry-api-uo-charactertitle-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-charactertitle-valor-devuelto"></a>
### Valor devuelto

string es un título conocido por el cliente. Una cadena vacía significa un valor vacío/desconocido o ningún objeto. Esto no es serial ni una ruta de perfil. El nombre/título del juego no está traducido al idioma IDE.

<a name="entry-api-uo-charactertitle-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-charactertitle-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-charactertitle-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CharacterTitle();
UO.Print("CharacterTitle: " + Convert.ToString(result));
```

<a name="entry-api-uo-charactertitle-1-mostrar-texto-después-de-iniciar-sesión-script-directo"></a>
#### 1. Mostrar texto después de iniciar sesión: script directo

**Parámetros y flujo de ejecución:**

- No hay parámetros: se lee self.
- La cadena vacía se maneja explícitamente; este no es el texto "0".

```csharp
var text = UO.CharacterTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charactertitle-2-agregar-texto-al-mensaje-de-registro-función-de-secuencia-de-comandos"></a>
#### 2. Agregar texto al mensaje de registro: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se lee su carácter, el valor se almacena como una línea.
- El operador + une cadenas; Convert.ToString no es necesario para este resultado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-charactertitle-3-comparar-dos-instantáneas---clase-de-escenario"></a>
#### 3. Comparar dos instantáneas - clase de escenario

**Parámetros y flujo de ejecución:**

- Ambas llamadas se refieren a self; UO.Wait establece la pausa 1000 ms.
- La diferencia puede significar actualizar datos o abandonar el mundo. El ejemplo no cambia el nombre ni el título.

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
        var previous = UO.CharacterTitle();
        await Delay(1000);
        var current = UO.CharacterTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charactertitle-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-charactertitle-uocharactertitle--uocharactertitle"></a>
#### `UO.CharacterTitle()` — `UO.CharacterTitle()`

**Parámetros:** Sin parámetros.

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`](ES-Runtime-Helpers-2#helper-25f1a82d3cec42ab).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](ES-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](ES-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklos"></a>

[Українська](UO-Commands-04#entry-api-uo-checklos) · [Русский](RU-UO-Commands-04#entry-api-uo-checklos) · [English](EN-UO-Commands-03#entry-api-uo-checklos) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklos) · [Français](FR-UO-Commands-03#entry-api-uo-checklos) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklos) · [Español](ES-UO-Commands-03#entry-api-uo-checklos) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklos) · [日本語](JA-UO-Commands-03#entry-api-uo-checklos) · [한국어](KO-UO-Commands-03#entry-api-uo-checklos)

<a name="entry-api-uo-checklos-uochecklos"></a>
## UO.CheckLOS

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-checklos-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.CheckLOS(object? xfrom, object? yfrom, object? zfrom, object? xto, object? yto, object? zto, object? worldNum);
```

Comprueba la transitabilidad local de una línea entre dos puntos del mapa mediante CheckPortableLineOfSight.

<a name="entry-api-uo-checklos-parámetros"></a>
### Parámetros

- `xfrom` — Fuente X: 0...65535.
- `yfrom` — Fuente Y: 0...65535.
- `zfrom` — Z inicial, int.
- `xto` - Final X: 0..65535.
- `yto` - Final Y: 0..65535.
- `zto` — Z final, int.
- `worldNum` - 0..255. Un haz de longitud distinta de cero lee solo el _world.Map/World.Map actualmente cargado: a través de CheckWorldStep necesitas WorldNum == _world.MapIndex y un Player.Pathfinder en vivo. Otra faceta no se carga ni se solicita; no hay mapa/personaje/buscatrazos o el paso no está disponible - 0. Excluir X/Y idéntico omite todo el ciclo de celdas: con X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 devuelve 1 incluso sin una tarjeta cargada o con un número de tarjeta diferente. Esta no es una prueba de geometría o accesibilidad. El resultado es una solución de servidor local, no LOS.

<a name="entry-api-uo-checklos-valor-devuelto"></a>
### Valor devuelto

int 1 — el rayo local ha alcanzado X/Y y la altura final difiere de Zto en no más de 20; 0: coordenadas, obstáculo o límite de verificación no válidos.

<a name="entry-api-uo-checklos-comportamiento"></a>
### Comportamiento

- El haz viaja mediante el algoritmo de Bresenham, con un máximo de pasos 4096. En cada celda, se tienen en cuenta BadLocations, CheckWorldStep y la altura devuelta.
- Cuando LosOptions != 0 adicionalmente se usa CheckLosCell; El bit 0x100 comprueba ambos cuadrados laterales de la diagonal. La verificación de geometría local no valida las reglas LOS específicas del servidor y no mueve nada.
- Menor byte (valor & 0xFF) selecciona el algoritmo 1..4; otros valores del menor byte en CheckLosCell usan el algoritmo 3. Los algoritmos 1/2 bloquean Muro e Intransitable, 3 además NoShoot y 4 habilita NoShoot solo con 0x200 y permite obstáculos de ventana solo con 0x400. El bit 0x100 además verifica ambas celdas laterales de cada paso de haz diagonal para cualquier algoritmo seleccionado. value=0 desactiva las comprobaciones adicionales CheckLosCell/diagonal, pero BadLocations y CheckWorldStep permanecen. Por ejemplo, 4+0x100+0x200+0x400 selecciona personalizado con tres indicadores; setter conserva el algoritmo int original, no normalizado.
- Un haz de longitud distinta de cero lee solo el _world.Map/World.Map actualmente cargado: a través de CheckWorldStep necesitas WorldNum == _world.MapIndex y un Player.Pathfinder en vivo. Otra faceta no se carga ni se solicita; no hay mapa/personaje/buscatrazos o el paso no está disponible - 0. Excluir X/Y idéntico omite todo el ciclo de celdas: con X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 devuelve 1 incluso sin una tarjeta cargada o con un número de tarjeta diferente. Esta no es una prueba de geometría o accesibilidad. El resultado es una solución de servidor local, no LOS.
- CheckLosCell omite el Land/Static/Multi/Item cargado de una celda. Bloques de tierra intransitables con abs(rayZ-land.Z)<=20. Los indicadores Estático/Multi/Elemento solo son válidos en el rango mosaico.Z-2 .. mosaico.Z+max(1,Height)+2; La ventana personalizada permitida se omite hasta que se marca Muro/Intransitable/NoShoot. El haz X/Y utiliza Bresenham, pasos máximos de 4096; Z se toma de las superficies CheckWorldStep, no se interpola a Zto, la tolerancia de altura final es 20.

<a name="entry-api-uo-checklos-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-checklos-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.CheckLOS(UO.X(), UO.Y(), UO.Z(), UO.X() + 1, UO.Y(), UO.Z(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-checklos-1-línea-en-la-celda-actual---guión-directo"></a>
#### 1. Línea en la celda actual - guión directo

**Parámetros y flujo de ejecución:**

- Puntos idénticos pasan dentro de X/Y/mapa aceptable.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

<a name="entry-api-uo-checklos-2-comprobando-celda-adyacente---función-de-script"></a>
#### 2. Comprobando celda adyacente - función de script

**Parámetros y flujo de ejecución:**

- La altura y la permeabilidad de la celda vecina se leen en el mapa local.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

<a name="entry-api-uo-checklos-3-coordenada-no-válida-clase-de-script"></a>
#### 3. Coordenada no válida: clase de script

**Parámetros y flujo de ejecución:**

- Se rechaza una X negativa con un resultado de 0 sin pasar por el mapa.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklos-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-checklos-uochecklosxfrom-yfrom-zfrom-xto-yto-zto-worldnum--uochecklosanyanyanyanyanyanyany"></a>
#### `UO.CheckLOS(xfrom, yfrom, zfrom, xto, yto, zto, worldNum)` — `UO.CheckLOS(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xfrom` (Any), `yfrom` (Any), `zfrom` (Any), `xto` (Any), `yto` (Any), `zto` (Any), `worldNum` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-3cd9c5950d82e4d6).
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](ES-Runtime-Helpers-3#helper-37be45f6071c39dd): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklag"></a>

[Українська](UO-Commands-04#entry-api-uo-checklag) · [Русский](RU-UO-Commands-04#entry-api-uo-checklag) · [English](EN-UO-Commands-03#entry-api-uo-checklag) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklag) · [Français](FR-UO-Commands-03#entry-api-uo-checklag) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklag) · [Español](ES-UO-Commands-03#entry-api-uo-checklag) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklag) · [日本語](JA-UO-Commands-03#entry-api-uo-checklag) · [한국어](KO-UO-Commands-03#entry-api-uo-checklag)

<a name="entry-api-uo-checklag-uochecklag"></a>
## UO.CheckLag

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-checklag-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

Comprueba si se ha recibido una nueva respuesta del servidor del juego dentro del tiempo asignado. Conveniente antes de continuar con el script después de un retraso en la red.

<a name="entry-api-uo-checklag-parámetros"></a>
### Parámetros

- `timeout` — tiempo de espera / timeoutMS — tiempo de espera para un intento en milisegundos, convertido a int. Un valor negativo está limitado a cero. Con 0 se puede enviar la solicitud, pero no hay expectativa de respuesta; No es un tiempo de espera infinito.
- `timeoutMS` — tiempo de espera / timeoutMS — tiempo de espera para un intento en milisegundos, convertido a int. Un valor negativo está limitado a cero. Con 0 se puede enviar la solicitud, pero no hay expectativa de respuesta; No es un tiempo de espera infinito.
- `retries` - reintentos: número TOTAL de intentos, no el número de repeticiones adicionales. Se convierte a int y está limitado desde abajo a uno. Por ejemplo, (250, 3): hasta tres intentos en 250 ms; una respuesta exitosa completa la verificación temprano.

<a name="entry-api-uo-checklag-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 (condición cumplida): nueva respuesta recibida; 0 (condición no cumplida): la solicitud es imposible o el plazo ha expirado. ¿Registro de parámetro único object? en realidad devuelve esto int. Este no es el valor de ping ni el número de intentos.

<a name="entry-api-uo-checklag-comportamiento"></a>
### Comportamiento

- CheckLag() hace un intento, esperando hasta 10000 ms. CheckLag(timeoutMS): un intento con la expectativa especificada. CheckLag(tiempo de espera, reintentos) repite la verificación hasta que se logra o se agota el número total de intentos.
- La espera retrasa el script de llamada en lugar de confirmar la acción del juego. El comando no se vuelve a conectar y no cambia la configuración de la red. Es posible que el servidor no responda al eco: el fallo en sí mismo no prueba que la conexión se haya interrumpido. El momento también depende de la programación del flujo; No llame a la verificación activa en cada cuadro. Detener el guión interrumpe la espera.
- [UO.GetPing](ES-UO-Commands-12#entry-api-uo-getping) · [UO.CheckLag](ES-UO-Commands-03#entry-api-uo-checklag) · [UO.IsOnline](ES-UO-Commands-17#entry-api-uo-isonline)

<a name="entry-api-uo-checklag-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-checklag-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="entry-api-uo-checklag-1-checklag---1---guión-directo"></a>
#### 1. CheckLag - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Un formulario sin parámetros puede esperar hasta 10 segundos. true significa respuesta de eco reciente. La ocultación se activa mediante un comando separado y la mecánica del juego puede anularla.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-2-checklag--2--función-de-secuencia-de-comandos"></a>
#### 2. CheckLag — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 250 — esperando un intento, 3 — intentos totales. Si tiene éxito, no se realizan más intentos; con 0 el guión no continúa. Esta no es una medición de ping de 250 ms ni tres repeticiones adicionales.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-3-checklag---3---clase-de-escenario"></a>
#### 3. CheckLag - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- CanContinue(timeoutMs, intentos) primero verifica UO.IsOnline, luego la última respuesta. false y 0 son equivalentes para este predicado. Los intentos 500 ms y 2 se especifican por separado; La función no activa la reconexión automática.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklag-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](ES-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](ES-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="entry-api-uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**Parámetros:** `timeoutMS` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](ES-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="entry-api-uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**Parámetros:** `timeout` (Any), `retries` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](ES-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](ES-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-circletrans"></a>

[Українська](UO-Commands-04#entry-api-uo-circletrans) · [Русский](RU-UO-Commands-04#entry-api-uo-circletrans) · [English](EN-UO-Commands-03#entry-api-uo-circletrans) · [Deutsch](DE-UO-Commands-03#entry-api-uo-circletrans) · [Français](FR-UO-Commands-03#entry-api-uo-circletrans) · [Italiano](IT-UO-Commands-03#entry-api-uo-circletrans) · [Español](ES-UO-Commands-03#entry-api-uo-circletrans) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-circletrans) · [日本語](JA-UO-Commands-03#entry-api-uo-circletrans) · [한국어](KO-UO-Commands-03#entry-api-uo-circletrans)

<a name="entry-api-uo-circletrans-uocircletrans"></a>
## UO.CircleTrans

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-circletrans-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

Lee o cambia la configuración del círculo de transparencia del perfil activo.

<a name="entry-api-uo-circletrans-parámetros"></a>
### Parámetros

- `enabled` - int: 0 lo deshabilita, cualquier valor distinto de cero lo habilita. Sin argumento, la configuración es de sólo lectura.

<a name="entry-api-uo-circletrans-valor-devuelto"></a>
### Valor devuelto

Sin argumento int 1/0; el formulario con un argumento devuelve null.

<a name="entry-api-uo-circletrans-comportamiento"></a>
### Comportamiento

- Leer en ausencia de un perfil da 0. Una entrada sin perfil imprime un error; si hay un perfil, cambia UseCircleOfTransparency y guarda el perfil. Esta es una personalización visual del cliente.

<a name="entry-api-uo-circletrans-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-circletrans-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="entry-api-uo-circletrans-1-configuración-de-lectura-guión-directo"></a>
#### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- La lectura no cambia el perfil.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-circletrans-2-habilitar-transparencia-función-de-secuencia-de-comandos"></a>
#### 2. Habilitar transparencia: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La grabación mantiene activado el círculo de transparencia.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="entry-api-uo-circletrans-3-restaurar-valor-anterior-clase-de-secuencia-de-comandos"></a>
#### 3. Restaurar valor anterior: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La bandera guardada se restaura después de un cambio temporal de configuración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-circletrans-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](ES-Runtime-Helpers-E#helper-e00f11bc787f52de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](ES-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="entry-api-uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**Parámetros:** `enabled` (Integer)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](ES-Runtime-Helpers-D#helper-d60653e1e790917d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](ES-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadlocationlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadlocationlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadlocationlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadlocationlist)

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist"></a>
## UO.ClearBadLocationList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearbadlocationlist-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearBadLocationList();
```

Elimina todos los pares guardados por SetBadLocation.

<a name="entry-api-uo-clearbadlocationlist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearbadlocationlist-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="entry-api-uo-clearbadlocationlist-comportamiento"></a>
### Comportamiento

- No cambia el mapa, los personajes ni los obstáculos en el servidor. Sólo se borra la lista de tiempo de ejecución de la aplicación.
- La matriz de ruta ya recibida y la instantánea de las prohibiciones de la ruta en ejecución no se modifican. Para obtener un nuevo resultado, repita la solicitud de trayectoria o inicie el movimiento nuevamente. La lista SetBadObject se borra por separado.

<a name="entry-api-uo-clearbadlocationlist-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearbadlocationlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-1-lista-clara---guión-directo"></a>
#### 1. Lista clara - guión directo

**Parámetros y flujo de ejecución:**

- No hay parámetros.
- No hay valor de retorno.

```csharp
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-2-iniciar-un-nuevo-conjunto-de-prohibiciones-función-de-script"></a>
#### 2. Iniciar un nuevo conjunto de prohibiciones: función de script

**Parámetros y flujo de ejecución:**

- Primero se eliminan los pares anteriores y luego se agrega uno nuevo.
- No se trata de un obstáculo físico ni de un cambio en la tarjeta de cliente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="entry-api-uo-clearbadlocationlist-3-repetir-el-cálculo-después-de-la-limpieza---clase-de-escenario"></a>
#### 3. Repetir el cálculo después de la limpieza - clase de escenario

**Parámetros y flujo de ejecución:**

- El objetivo está cuatro celdas al este, Optimizado=true, Precisión=0.
- Una matriz vacía después de la limpieza puede deberse a una obstrucción común o a un límite de búsqueda.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadlocationlist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist--uoclearbadlocationlist"></a>
#### `UO.ClearBadLocationList()` — `UO.ClearBadLocationList()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-14ef9787c740ea3e).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadobjectlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadobjectlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadobjectlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadobjectlist)

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist"></a>
## UO.ClearBadObjectList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearbadobjectlist-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearBadObjectList();
```

Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el tiempo de ejecución actual.

<a name="entry-api-uo-clearbadobjectlist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearbadobjectlist-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="entry-api-uo-clearbadobjectlist-comportamiento"></a>
### Comportamiento

- No hay parámetros. Llamar nuevamente cuando la lista está vacía es seguro.
- No limpia SetBadLocation ni elimina obstrucciones naturales. Una nueva solicitud de movimiento o ruta utiliza la lista borrada; la ruta iniciada anteriormente guarda su propia instantánea.

<a name="entry-api-uo-clearbadobjectlist-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearbadobjectlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-1-restablecer-reglas-de-elementos-secuencia-de-comandos-directa"></a>
#### 1. Restablecer reglas de elementos: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- No hay argumentos; la llamada se graba en una línea separada.
- No hay ningún resultado true/false y no hay ningún número de reglas eliminadas.

```csharp
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-2-reemplazar-conjunto-de-reglas-función-de-secuencia-de-comandos"></a>
#### 2. Reemplazar conjunto de reglas: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de borrar, solo se agrega type=0x398C de cualquier color.
- Radio=2 excluye un cuadrado 5×5 alrededor de elementos adecuados en la siguiente ruta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="entry-api-uo-clearbadobjectlist-3-volver-a-calcular-la-ruta-después-del-restablecimiento-completo-de-las-prohibiciones-de-la-aplicación-clase-de-script"></a>
#### 3. Volver a calcular la ruta después del restablecimiento completo de las prohibiciones de la aplicación: clase de script

**Parámetros y flujo de ejecución:**

- Las dos listas son independientes: ambos comandos se llaman para restablecer ambos.
- Los tres cuadrados al este son un ejemplo de objetivo. Se conservan la transitabilidad, la altitud y el límite de búsqueda del mapa; una matriz vacía sigue siendo un resultado válido.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadobjectlist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist--uoclearbadobjectlist"></a>
#### `UO.ClearBadObjectList()` — `UO.ClearBadObjectList()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-8c66bd14721298cc).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearchatuserignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearchatuserignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearchatuserignore) · [English](EN-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearchatuserignore) · [日本語](JA-UO-Commands-03#entry-api-uo-clearchatuserignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearchatuserignore)

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore"></a>
## UO.ClearChatUserIgnore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearchatuserignore-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearChatUserIgnore();
```

Elimina todos los filtros de nombre del remitente que no distinguen entre mayúsculas y minúsculas JournalManager.

<a name="entry-api-uo-clearchatuserignore-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearchatuserignore-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-clearchatuserignore-comportamiento"></a>
### Comportamiento

- La eliminación de filtros no elimina las entradas del historial ni cancela los filtros de texto AddJournalIgnore.

<a name="entry-api-uo-clearchatuserignore-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearchatuserignore-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina todos los filtros de nombre del remitente que no distinguen entre mayúsculas y minúsculas JournalManager.

```csharp
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Vuelva a habilitar la visualización de mensajes en nombre del Proveedor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="entry-api-uo-clearchatuserignore-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearchatuserignore-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore--uoclearchatuserignore"></a>
#### `UO.ClearChatUserIgnore()` — `UO.ClearChatUserIgnore()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-55c3395fc29a09fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](ES-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearclassmask"></a>

[Українська](UO-Commands-04#entry-api-uo-clearclassmask) · [Русский](RU-UO-Commands-04#entry-api-uo-clearclassmask) · [English](EN-UO-Commands-03#entry-api-uo-clearclassmask) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearclassmask) · [Français](FR-UO-Commands-03#entry-api-uo-clearclassmask) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearclassmask) · [Español](ES-UO-Commands-03#entry-api-uo-clearclassmask) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearclassmask) · [日本語](JA-UO-Commands-03#entry-api-uo-clearclassmask) · [한국어](KO-UO-Commands-03#entry-api-uo-clearclassmask)

<a name="entry-api-uo-clearclassmask-uoclearclassmask"></a>
## UO.ClearClassMask

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearclassmask-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? name);
```

Elimina una regla de equipo personalizada o todas las reglas del tiempo de ejecución del script actual. Útil antes de reconfigurar conjuntos o deshabilitar la prioridad temporal.

<a name="entry-api-uo-clearclassmask-parámetros"></a>
### Parámetros

- `name`: nombre opcional pasado a SetClassMask. El caso no es importante. Sin argumentos, se eliminan todas las reglas para este tiempo de ejecución. Esta no es una cadena de prioridad: "mago|tanque" no está permitido aquí; eliminar uno a la vez o llamar sin argumentos.

<a name="entry-api-uo-clearclassmask-valor-devuelto"></a>
### Valor devuelto

int: número de reglas eliminadas. Con el nombre 1 significa eliminado, 0 - no existía tal regla. Sin argumentos, se devuelve 0..N, no un indicador booleano. Por lo tanto, compare el resultado general con > 0 y no con true.

<a name="entry-api-uo-clearclassmask-comportamiento"></a>
### Comportamiento

- No cancela un ataque que ya ha sido enviado y no detiene el script. No cambia el equipo del personaje.
- Una vez eliminado, el nombre permanece desconocido para el siguiente AttackNearest. Elimínelo también de classMask o regístrelo nuevamente; un nombre desconocido bloquea toda selección.
- Los tiempos de ejecución de otras personas y sus reglas no se ven afectados. Para una búsqueda normal sin clases, utilice classMask=-1 en lugar del conjunto de ropa obligatorio vacío.

<a name="entry-api-uo-clearclassmask-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearclassmask-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.ClearClassMask();
UO.Print("ClearClassMask: " + Convert.ToString(result));
```

<a name="entry-api-uo-clearclassmask-1-elimine-la-clase-temporal-y-use-la-restante-script-directo"></a>
#### 1. Elimine la clase temporal y use la restante: script directo

**Parámetros y flujo de ejecución:**

- La eliminación no cambia de arma ni finaliza la pelea. Sólo cambia la clasificación adicional.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearclassmask-2-recrea-todas-las-reglas-para-otra-tarea-función-de-script"></a>
#### 2. Recrea todas las reglas para otra tarea: función de script

**Parámetros y flujo de ejecución:**

- eliminado: número de reglas eliminadas. Se crea un nuevo conjunto en el mismo tiempo de ejecución, sin reiniciar el cliente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearclassmask-3-restablecer-las-reglas-y-pasar-al-objetivo-inmediato-normal-clase-de-escenario"></a>
#### 3. Restablecer las reglas y pasar al objetivo inmediato normal: clase de escenario

**Parámetros y flujo de ejecución:**

- No pase el nombre del control remoto: el resultado sería 0. -1 desactiva solo la ropa; Otros filtros siguen funcionando.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearclassmask-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearclassmask-uoclearclassmask--uoclearclassmask"></a>
#### `UO.ClearClassMask()` — `UO.ClearClassMask()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](ES-Runtime-Helpers-B#helper-b0630efda832f0ad).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](ES-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(null)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a name="entry-api-uo-clearclassmask-uoclearclassmaskname--uoclearclassmaskany"></a>
#### `UO.ClearClassMask(name)` — `UO.ClearClassMask(Any)`

**Parámetros:** `name` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](ES-Runtime-Helpers-4#helper-40c20bfd791b7655).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](ES-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](ES-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearcontextmenu"></a>

[Українська](UO-Commands-04#entry-api-uo-clearcontextmenu) · [Русский](RU-UO-Commands-04#entry-api-uo-clearcontextmenu) · [English](EN-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Français](FR-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Español](ES-UO-Commands-03#entry-api-uo-clearcontextmenu) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearcontextmenu) · [日本語](JA-UO-Commands-03#entry-api-uo-clearcontextmenu) · [한국어](KO-UO-Commands-03#entry-api-uo-clearcontextmenu)

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu"></a>
## UO.ClearContextMenu

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearcontextmenu-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearContextMenu();
```

Elimina el modelo de menú contextual local actual.

<a name="entry-api-uo-clearcontextmenu-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearcontextmenu-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-clearcontextmenu-comportamiento"></a>
### Comportamiento

- Llama a Dispose en ServerMenus.Context si hay un modelo; Es posible que aparezca un nuevo menú del servidor después de la siguiente solicitud. Este no es CloseMenu.

<a name="entry-api-uo-clearcontextmenu-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearcontextmenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina el modelo de menú contextual local actual.

```csharp
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Elimine el menú contextual local después de leer la instantánea.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="entry-api-uo-clearcontextmenu-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearcontextmenu-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu--uoclearcontextmenu"></a>
#### `UO.ClearContextMenu()` — `UO.ClearContextMenu()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-fcfa5ca733504de5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](ES-Runtime-Helpers-1#helper-1fe5ea627519f4a1): `bridge.ClearContextMenu()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearfigures"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfigures) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfigures) · [English](EN-UO-Commands-03#entry-api-uo-clearfigures) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfigures) · [Français](FR-UO-Commands-03#entry-api-uo-clearfigures) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfigures) · [Español](ES-UO-Commands-03#entry-api-uo-clearfigures) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfigures) · [日本語](JA-UO-Commands-03#entry-api-uo-clearfigures) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfigures)

<a name="entry-api-uo-clearfigures-uoclearfigures"></a>
## UO.ClearFigures

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearfigures-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearFigures();
```

Elimina todas las formas de mapas personalizados y sus entradas de tiempo de ejecución.

<a name="entry-api-uo-clearfigures-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearfigures-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-clearfigures-comportamiento"></a>
### Comportamiento

- Borra WorldMapGump.ClearBadNewbieMapFigures y estado.MapFigures. El mapa base y UserStatics no se modifican.
- ClearBadNewbieMapFigures borra la colección estática en progreso de WorldMapGump, luego el comando borra MapFigures de su estado de tiempo de ejecución. Este alcance de limpieza está determinado por la colección general de clientes, no solo por el nombre del script de llamada.
- Se conservan las etiquetas de mapas personalizadas habituales (userMarkers.usr).

<a name="entry-api-uo-clearfigures-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearfigures-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina todas las formas de mapas personalizados y sus entradas de tiempo de ejecución.

```csharp
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Cree una forma local para el mapa actual y luego elimine todas las formas personalizadas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="entry-api-uo-clearfigures-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfigures-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c03cec55412ccfa2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](ES-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearfindlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfindlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfindlist) · [English](EN-UO-Commands-03#entry-api-uo-clearfindlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfindlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearfindlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfindlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearfindlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfindlist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearfindlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfindlist)

<a name="entry-api-uo-clearfindlist-uoclearfindlist"></a>
## UO.ClearFindList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearfindlist-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? list);
```

Elimina las definiciones de un conjunto de búsqueda con nombre o de todos los conjuntos AddFindList del tiempo de ejecución actual. Se utiliza antes de reconfigurar los filtros para evitar que se acumulen reglas.

<a name="entry-api-uo-clearfindlist-parámetros"></a>
### Parámetros

- `list`: el nombre del conjunto de reglas, por ejemplo, "botín". Pase la cadena sin |: este carácter se utiliza como separador dentro del registro. El nombre no distingue entre mayúsculas y minúsculas. Este no es un contenedor serial ni una serie de elementos encontrados. Si falta el argumento, se eliminan TODAS las definiciones de AddFindList en este tiempo de ejecución.

<a name="entry-api-uo-clearfindlist-valor-devuelto"></a>
### Valor devuelto

void: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe en true/1. Se puede inferir el estado de las definiciones UO.InfoFindList(); la búsqueda en sí se inicia por separado a través de UO.FindList().

<a name="entry-api-uo-clearfindlist-comportamiento"></a>
### Comportamiento

- Las definiciones están en el estado del tiempo de ejecución del script dado. Un otro tiempo de ejecución independiente tiene su propio conjunto; cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList agrega la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su kit, primero llame a ClearFindList("nombre"). Cambiar las definiciones no borra FindItem/FindCount/GetFoundItems que ya se han recibido.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara el texto almacenado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- Un nombre inexistente es seguro: no se elimina nada. El comando no elimina elementos del juego, no borra Ignore ni cancela el movimiento.

<a name="entry-api-uo-clearfindlist-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearfindlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="entry-api-uo-clearfindlist-1-reconfigurar-un-conjunto---script-directo"></a>
#### 1. Reconfigurar un conjunto - script directo

**Parámetros y flujo de ejecución:**

- Dentro de BuildLoot solo se elimina el botín. Se conservan otros conjuntos con nombre de esta escritura.

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="entry-api-uo-clearfindlist-2-reemplace-el-conjunto-estacional-conserve-repuesto-función-de-secuencia-de-comandos"></a>
#### 2. Reemplace el conjunto estacional, conserve repuesto: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El registro SEASON no es importante. restos de reserva; En temporada ahora solo hay el nuevo type/hue. Después de la limpieza, primero se agrega el registro y luego se permite la búsqueda por nombre.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-clearfindlist-3-restablecimiento-completo-antes-del-nuevo-modo-de-script-clase-de-script"></a>
#### 3. Restablecimiento completo antes del nuevo modo de script: clase de script

**Parámetros y flujo de ejecución:**

- ClearFindList() afecta todas las definiciones del tiempo de ejecución actual, por lo que un formulario con nombre propio suele ser mejor para un procedimiento de biblioteca.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfindlist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearfindlist-uoclearfindlist--uoclearfindlist"></a>
#### `UO.ClearFindList()` — `UO.ClearFindList()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<a name="entry-api-uo-clearfindlist-uoclearfindlistlist--uoclearfindlistany"></a>
#### `UO.ClearFindList(list)` — `UO.ClearFindList(Any)`

**Parámetros:** `list` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cleargumpsignore"></a>

[Українська](UO-Commands-04#entry-api-uo-cleargumpsignore) · [Русский](RU-UO-Commands-04#entry-api-uo-cleargumpsignore) · [English](EN-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Français](FR-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Español](ES-UO-Commands-03#entry-api-uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-cleargumpsignore) · [日本語](JA-UO-Commands-04#entry-api-uo-cleargumpsignore) · [한국어](KO-UO-Commands-03#entry-api-uo-cleargumpsignore)

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore"></a>
## UO.ClearGumpsIgnore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-cleargumpsignore-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearGumpsIgnore();
```

Borra ambos conjuntos de tiempo de ejecución ignorados de gump ID y gump serial.

<a name="entry-api-uo-cleargumpsignore-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-cleargumpsignore-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-cleargumpsignore-comportamiento"></a>
### Comportamiento

- No cierra las ventanas. Después de borrar, GetGumpInfo puede volver a devolver una instantánea del gump previamente ignorado.

<a name="entry-api-uo-cleargumpsignore-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-cleargumpsignore-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Borra ambos conjuntos de tiempo de ejecución ignorados de gump ID y gump serial.

```csharp
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Elimine la regla de ignorar agregada.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="entry-api-uo-cleargumpsignore-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cleargumpsignore-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore--uocleargumpsignore"></a>
#### `UO.ClearGumpsIgnore()` — `UO.ClearGumpsIgnore()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-cf53488cc8e74306).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearignorelist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearignorelist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearignorelist) · [English](EN-UO-Commands-03#entry-api-uo-clearignorelist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearignorelist) · [Français](FR-UO-Commands-03#entry-api-uo-clearignorelist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearignorelist) · [Español](ES-UO-Commands-03#entry-api-uo-clearignorelist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearignorelist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearignorelist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearignorelist)

<a name="entry-api-uo-clearignorelist-uoclearignorelist"></a>
## UO.ClearIgnoreList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearignorelist-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? list);
```

Restablece las excepciones de búsqueda. Con un nombre, solo un conjunto type/hue. Sin argumentos: todos los conjuntos con nombre y todos los serial agregados hasta Ignore. Es útil empezar una nueva clasificación con reglas claras.

<a name="entry-api-uo-clearignorelist-parámetros"></a>
### Parámetros

- `list` — Nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni el contenedor serial, ni el nombre de FindList. Opcional. Su ausencia supone un reseteo general, no sólo de la lista de activos.

<a name="entry-api-uo-clearignorelist-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Úselo en una línea separada sin var resultado = y sin marcar =true. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

<a name="entry-api-uo-clearignorelist-comportamiento"></a>
### Comportamiento

- ClearIgnoreList("nombre") es equivalente en resultado a DeleteIgnoreList("nombre"). Aquí no se permite una cadena vacía; para deshabilitar sin eliminar use SelectIgnoreList("").
- La lista nombrada contiene las reglas graphic/type + hue, y la Ignore normal contiene la serial específica. Son filtros diferentes: se combinan cuando la búsqueda los admite. Los objetos permanecen visibles y accesibles para dirigir UseObject/MoveItem; esto no es Hide ni prohibición de acciones.
- El nombre de la lista no distingue entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes. Una lista con nombre está activa, inicialmente predeterminada. AddIgnoreList no lo selecciona automáticamente. SelectIgnoreList("") deshabilita solo el filtro con nombre.
- Las reglas se aplican a nuevas búsquedas, incluidos los elementos cargados DESPUÉS de haber sido agregados. La matriz ya recibida y el resultado anterior FindCount no se recalculan hasta una nueva búsqueda. No seleccione una lista con la regla -1,-1 a menos que desee excluir todo.
- El filtro tiene en cuenta FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx y selecciones extendidas GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, cuando esté incluido, omite tanto serial como type/hue. La enumeración completa GetContent/GetEquipment, GetWorldItems() sin argumentos, y la verbal FindMobile(humano,cerca,...) no utilizan estas reglas.
- GetIgnoreList devuelve solo serial agregado explícitamente; las filas de la lista nombrada no están incluidas en esta matriz. IgnoreReset borra todo el filtro serial, IgnoreOff(serial) elimina una excepción serial; las reglas nombradas se conservan. ClearIgnoreList() sin argumentos borra ambas vistas.
- El estado pertenece al estado general de los scripts del perfil del cliente; el cambio afecta a otros scripts con este estado. La configuración se incluye en la instantánea guardada. Después de cambiar las reglas, otro script ya puede realizar una búsqueda con la instantánea tomada anteriormente; la próxima búsqueda verá la actualización.

<a name="entry-api-uo-clearignorelist-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearignorelist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="entry-api-uo-clearignorelist-1-borrar-conjunto-temporal-y-conservar-el-resto-guión-directo"></a>
#### 1. Borrar conjunto temporal y conservar el resto: guión directo

**Parámetros y flujo de ejecución:**

- Eliminado temporalmente, la conservación continúa excluyendo las batas. La lista normal serial no se borra.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="entry-api-uo-clearignorelist-2-iniciar-búsqueda-sin-excepciones-previas---función-script"></a>
#### 2. Iniciar búsqueda sin excepciones previas - función script

**Parámetros y flujo de ejecución:**

- Sin argumentos, se lanzan ambos tipos de excepciones. Las variables/matrices antiguas no se borran. El nuevo FindType regenera el resultado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearignorelist-3-reemplazar-el-contenido-del-conjunto-clase-de-secuencia-de-comandos"></a>
#### 3. Reemplazar el contenido del conjunto: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se eliminaron las antiguas reglas de clasificación antes de agregar otras nuevas: todo dorado y solo el color 0x0044 en la túnica. Entre comandos separados, otro script puede ver un estado intermedio.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearignorelist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearignorelist-uoclearignorelist--uoclearignorelist"></a>
#### `UO.ClearIgnoreList()` — `UO.ClearIgnoreList()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](ES-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](ES-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](ES-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<a name="entry-api-uo-clearignorelist-uoclearignorelistlist--uoclearignorelistany"></a>
#### `UO.ClearIgnoreList(list)` — `UO.ClearIgnoreList(Any)`

**Parámetros:** `list` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](ES-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](ES-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](ES-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearinfowindow"></a>

[Українська](UO-Commands-04#entry-api-uo-clearinfowindow) · [Русский](RU-UO-Commands-04#entry-api-uo-clearinfowindow) · [English](EN-UO-Commands-03#entry-api-uo-clearinfowindow) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearinfowindow) · [Français](FR-UO-Commands-03#entry-api-uo-clearinfowindow) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearinfowindow) · [Español](ES-UO-Commands-03#entry-api-uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearinfowindow) · [日本語](JA-UO-Commands-04#entry-api-uo-clearinfowindow) · [한국어](KO-UO-Commands-03#entry-api-uo-clearinfowindow)

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow"></a>
## UO.ClearInfoWindow

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearinfowindow-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearInfoWindow();
```

Borra las líneas de la ventana de texto del cliente.

<a name="entry-api-uo-clearinfowindow-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearinfowindow-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-clearinfowindow-comportamiento"></a>
### Comportamiento

- TextClear borra el búfer; si la ventana estaba abierta, la actualiza con contenido vacío. La ventana no necesariamente se cierra.

<a name="entry-api-uo-clearinfowindow-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearinfowindow-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Borra las líneas de la ventana de texto del cliente.

```csharp
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Borre una línea de ventana de texto agregada anteriormente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="entry-api-uo-clearinfowindow-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearinfowindow-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-7b60ca5d159440b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](ES-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournal"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournal) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournal) · [English](EN-UO-Commands-03#entry-api-uo-clearjournal) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournal) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournal) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournal) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournal) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournal) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournal) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournal)

<a name="entry-api-uo-clearjournal-uoclearjournal"></a>
## UO.ClearJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearjournal-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearJournal();
```

Elimina líneas del registro local compartido.

<a name="entry-api-uo-clearjournal-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearjournal-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el contador de visitas y la selección de script actual.

<a name="entry-api-uo-clearjournal-comportamiento"></a>
### Comportamiento

- El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice pasará a ser -1.
- Sin un filtro de texto, se borra todo el búfer Classic UO, incluido System. El archivo de registro local y los mensajes del servidor no se eliminan.

<a name="entry-api-uo-clearjournal-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearjournal-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearJournal");
UO.ClearJournal();
```

<a name="entry-api-uo-clearjournal-1-borrar-área-de-registro-seleccionada---script-directo"></a>
#### 1. Borrar área de registro seleccionada - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. Se eliminan todas las líneas del búfer compartido.
- El último contador de búsqueda pasa a ser 0; Print puede agregar una nueva fila después de borrarla.

```csharp
UO.ClearJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-clearjournal-2-borrar-antes-de-esperar-función-de-secuencia-de-comandos"></a>
#### 2. Borrar antes de esperar: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La eliminación se produce antes de que se guarde la marca de tiempo. 1000: espera limitada en milisegundos.
- Una marca de tiempo suele ser suficiente para excluir mensajes antiguos; La limpieza también afecta a otros scripts.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-clearjournal-3-verificar-restablecer-entrada-seleccionada---clase-de-script"></a>
#### 3. Verificar Restablecer entrada seleccionada - Clase de script

**Parámetros y flujo de ejecución:**

- Después de limpiar el script actual index=-1, incluso si solo se eliminó parte del búfer.
- La variable de texto almacena la copia leída anteriormente y GetFoundedText ya se ha borrado.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var text = UO.Journal(0);
        UO.ClearJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournal-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearjournal-uoclearjournal--uoclearjournal"></a>
#### `UO.ClearJournal()` — `UO.ClearJournal()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-062ccd5908b91ff8).
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](ES-Runtime-Helpers-9#helper-9e196c36580c027b): `DeleteJournal()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournalignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournalignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournalignore) · [English](EN-UO-Commands-03#entry-api-uo-clearjournalignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournalignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournalignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournalignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournalignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournalignore) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournalignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournalignore)

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore"></a>
## UO.ClearJournalIgnore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearjournalignore-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearJournalIgnore();
```

Elimina todos los filtros de texto JournalManager.

<a name="entry-api-uo-clearjournalignore-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearjournalignore-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-clearjournalignore-comportamiento"></a>
### Comportamiento

- La eliminación de filtros no elimina el historial ni cancela los filtros de nombre AddChatUserIgnore.

<a name="entry-api-uo-clearjournalignore-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearjournalignore-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearJournalIgnore");
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina todos los filtros de texto JournalManager.

```csharp
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Permita que el texto "Ves" se muestre nuevamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

<a name="entry-api-uo-clearjournalignore-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearJournalIgnore();
        UO.ClearJournalIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournalignore-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore--uoclearjournalignore"></a>
#### `UO.ClearJournalIgnore()` — `UO.ClearJournalIgnore()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-10fd624dfcfa2ea5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore`](ES-Runtime-Helpers-5#helper-51362c06d1211035): `bridge.ClearJournalIgnore()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearshoplist"></a>

<a name="entry-api-uo-clearshoplist-uo-clearshoplist"></a>
<a name="entry-api-uo-clearshoplist-uoclearshoplist"></a>
## UO.ClearShopList

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-clearshoplist)

[Українська](UO-Topic-shops-vendors#uo-clearshoplist) · [English](EN-UO-Topic-shops-vendors#uo-clearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-clearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-clearshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-clearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-clearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-clearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-clearshoplist)

<a name="entry-api-uo-clearshoplist-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearShopList();
```

<a name="entry-api-uo-clearshoplist-finalidad"></a>
### Finalidad

Vacía las reglas de compra/venta de este propietario y desactiva ambas automatizaciones. Mantiene las definiciones de listas y reglas de botín. No cancela solicitudes ya enviadas al servidor.

<a name="entry-api-uo-clearshoplist-parámetros"></a>
### Parámetros

Sin parámetros.

<a name="entry-api-uo-clearshoplist-valor-devuelto"></a>
### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

<a name="entry-api-uo-clearshoplist-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-clearshoplist-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-clearshoplist-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.AutoBuyEnabled());
UO.Print("Sell enabled: " + UO.AutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

<a name="entry-api-uo-clearshoplist-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,ClearShopList
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)


<a name="entry-api-uo-clearsystemjournal"></a>

[Українська](UO-Commands-04#entry-api-uo-clearsystemjournal) · [Русский](RU-UO-Commands-04#entry-api-uo-clearsystemjournal) · [English](EN-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Français](FR-UO-Commands-04#entry-api-uo-clearsystemjournal) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Español](ES-UO-Commands-03#entry-api-uo-clearsystemjournal) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearsystemjournal) · [日本語](JA-UO-Commands-04#entry-api-uo-clearsystemjournal) · [한국어](KO-UO-Commands-04#entry-api-uo-clearsystemjournal)

<a name="entry-api-uo-clearsystemjournal-uoclearsystemjournal"></a>
## UO.ClearSystemJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearsystemjournal-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearSystemJournal();
```

Elimina líneas con el nombre del autor System.

<a name="entry-api-uo-clearsystemjournal-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearsystemjournal-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el contador de visitas y la selección de script actual.

<a name="entry-api-uo-clearsystemjournal-comportamiento"></a>
### Comportamiento

- El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice pasará a ser -1.
- El sistema se reconoce por el nombre del autor, sin distinguir entre mayúsculas y minúsculas; This is the ClassicUO general journal filter.

<a name="entry-api-uo-clearsystemjournal-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearsystemjournal-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearSystemJournal");
UO.ClearSystemJournal();
```

<a name="entry-api-uo-clearsystemjournal-1-borrar-área-de-registro-seleccionada---script-directo"></a>
#### 1. Borrar área de registro seleccionada - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. Sólo se eliminan las líneas del sistema.
- El último contador de búsqueda pasa a ser 0; Print puede agregar una nueva fila después de borrarla.

```csharp
UO.ClearSystemJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-clearsystemjournal-2-borrar-antes-de-esperar-función-de-secuencia-de-comandos"></a>
#### 2. Borrar antes de esperar: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La eliminación se produce antes de que se guarde la marca de tiempo. 1000: espera limitada en milisegundos.
- Una marca de tiempo suele ser suficiente para excluir mensajes antiguos; La limpieza también afecta a otros scripts.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearSystemJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-clearsystemjournal-3-verificar-restablecer-entrada-seleccionada---clase-de-script"></a>
#### 3. Verificar Restablecer entrada seleccionada - Clase de script

**Parámetros y flujo de ejecución:**

- Después de limpiar el script actual index=-1, incluso si solo se eliminó parte del búfer.
- La variable de texto almacena la copia leída anteriormente y GetFoundedText ya se ha borrado.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var text = UO.Journal(0);
        UO.ClearSystemJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearsystemjournal-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearsystemjournal-uoclearsystemjournal--uoclearsystemjournal"></a>
#### `UO.ClearSystemJournal()` — `UO.ClearSystemJournal()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-edcc14212f74c013).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`](ES-Runtime-Helpers-A#helper-a39e54070f27000e): `bridge.DeleteSystemJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](ES-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearuserstatics"></a>

[Українська](UO-Commands-04#entry-api-uo-clearuserstatics) · [Русский](RU-UO-Commands-04#entry-api-uo-clearuserstatics) · [English](EN-UO-Commands-03#entry-api-uo-clearuserstatics) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearuserstatics) · [Français](FR-UO-Commands-04#entry-api-uo-clearuserstatics) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearuserstatics) · [Español](ES-UO-Commands-03#entry-api-uo-clearuserstatics) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearuserstatics) · [日本語](JA-UO-Commands-04#entry-api-uo-clearuserstatics) · [한국어](KO-UO-Commands-04#entry-api-uo-clearuserstatics)

<a name="entry-api-uo-clearuserstatics-uoclearuserstatics"></a>
## UO.ClearUserStatics

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clearuserstatics-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClearUserStatics();
```

Elimina todas las entradas de tiempo de ejecución estáticas del usuario y los objetos del administrador estático local.

<a name="entry-api-uo-clearuserstatics-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clearuserstatics-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-clearuserstatics-comportamiento"></a>
### Comportamiento

- Los objetos State.UserStatics y Manager se borran. Los archivos de mapas cargados y los elementos reales del servidor no se eliminan.

<a name="entry-api-uo-clearuserstatics-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clearuserstatics-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearUserStatics");
UO.ClearUserStatics();
```

<a name="entry-api-uo-clearuserstatics-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina todas las entradas de tiempo de ejecución estáticas del usuario y los objetos del administrador estático local.

```csharp
UO.ClearUserStatics();
```

<a name="entry-api-uo-clearuserstatics-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Agregue una estática local en la celda actual y luego elimine todas las estáticas personalizadas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

<a name="entry-api-uo-clearuserstatics-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearuserstatics-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clearuserstatics-uoclearuserstatics--uoclearuserstatics"></a>
#### `UO.ClearUserStatics()` — `UO.ClearUserStatics()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-5cd902a7b12af474).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics`](ES-Runtime-Helpers-2#helper-2d31e6881aa2ee90): `bridge.ClearUserStatics()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


