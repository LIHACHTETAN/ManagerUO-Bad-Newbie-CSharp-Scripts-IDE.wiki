[Українська](UO-Topic-movement-Part-2) · [Русский](RU-UO-Topic-movement-Part-2) · [English](EN-UO-Topic-movement-Part-2) · [Deutsch](DE-UO-Topic-movement-Part-2) · [Français](FR-UO-Topic-movement-Part-2) · [Italiano](IT-UO-Topic-movement-Part-2) · [Español](ES-UO-Topic-movement-Part-2) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2) · [日本語](JA-UO-Topic-movement-Part-2) · [한국어](KO-UO-Topic-movement-Part-2)

# Movimiento — 2

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Partes de la referencia

[1](ES-UO-Topic-movement) · [2](ES-UO-Topic-movement-Part-2)

## Referencia completa de comandos

---

<a name="uo-newmovexy"></a>
## UO.NewMoveXY

[Українська](UO-Topic-movement-Part-2#uonewmovexy) · [Русский](RU-UO-Topic-movement-Part-2#uonewmovexy) · [English](EN-UO-Topic-movement-Part-2#uonewmovexy) · [Deutsch](DE-UO-Topic-movement-Part-2#uonewmovexy) · [Français](FR-UO-Topic-movement-Part-2#uonewmovexy) · [Italiano](IT-UO-Topic-movement-Part-2#uonewmovexy) · [Español](ES-UO-Topic-movement-Part-2#uonewmovexy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uonewmovexy) · [日本語](JA-UO-Topic-movement-Part-2#uonewmovexy) · [한국어](KO-UO-Topic-movement-Part-2#uonewmovexy)

<a name="uo-newmovexy-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors, object? stopOnStuck);
```

Mueve el personaje a X/Y, espera el final y comprueba el logro del objetivo; admite restricciones adicionales y devoluciones de llamadas.

<a name="uo-newmovexy-parámetros"></a>
### Parámetros

- `xdst` — Coordenada mundial X del destino, 0...65535. Esto no es serial ni una posición dentro de una encía.
- `ydst` — Coordenada mundial Y de destino, 0...65535.
- `optimized` - true - modo normal de buscar y comprobar el camino a seguir; false: heurística reducida y verificación del paso más cercano. false no desactiva la evitación de obstáculos.
- `accuracy` — Tolerancia para X e Y en las celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y preciso.
- `running` - true/1 - ejecutar solicitud, false/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.
- `timeout` — Límite de espera opcional en milisegundos; un argumento faltante, 0 y un valor negativo indican la ausencia de este límite adicional.
- `maxSteps`: límite opcional de cambios de posición observados, no de paquetes de red. 0/negativo/ausente - sin este límite. Puede haber varios pasos entre encuestas, por lo que este no es un contador de celdas preciso.
- `maxDistance`: límite opcional en la distancia inicial máxima (abs(dx),abs(dy)) al objetivo. 0/ausencia lo desactiva. Esta no es la desviación permitida durante el recorrido ni la longitud del camino encontrado.
- `accuracyZ` — Tolerancia de altura: abs(Z real - Z requerida), limitada por 0...255. El cero requiere una altitud precisa; 255 esencialmente desactiva el límite Z. Para NewMoveXY la Z objetivo es igual a la Z del personaje cuando es convocado; La tolerancia predeterminada es 255.
- `avoidMobiles` — Bandera opcional: true prohíbe pasar por los caracteres que se tienen en cuenta; false permite el intento. Sin argumento, se utiliza moveThroughNPC. El servidor aún puede denegar el acceso.
- `openDoors` — Bandera opcional para abrir puertas en el camino. Sin argumento, se utiliza moveOpenDoor; true no proporciona acceso a puertas cerradas.
- `stopOnStuck` - true completa el movimiento con 0, si después de planificar aproximadamente 1000 ms X/Y/Z no han cambiado. Las partes de búsqueda activa y recálculo reinician este temporizador; el tiempo de espera separado continúa funcionando. El valor predeterminado es false.

<a name="uo-newmovexy-valor-devuelto"></a>
### Valor devuelto

int 1: al final de la verificación, el personaje se encuentra en la tolerancia dada X/Y/Z, incluso cuando ya estaba allí antes del desafío. int 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado o condición de parada activada. No es la cantidad de pasos o serial; En caso de cancelación de emergencia, el procedimiento se cancela en lugar de volver a la normalidad 0.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-newmovexy-comportamiento"></a>
### Comportamiento

- La ruta A* completa se construye antes del primer paso, en porciones cortas entre actualizaciones del cliente. Cuando Optimizado=true se marcan las siguientes celdas 4 de la ruta; cuando false es el paso más cercano. Se trata de una comprobación de la ruta ya calculada, y no de la distancia de toda la ruta ni de los controles deslizantes de desvío al mover el ratón.
- La falla del servidor DenyWalk o un nuevo obstáculo solicita un nuevo cálculo desde la posición actual después de completar la cola de pasos. El número de repeticiones y la frecuencia de recálculo son limitados; ningún camino puede finalizar el movimiento con 0.
- El recorrido pertenece al procedimiento que lo inició: su parada de emergencia anula el recorrido automático restante. Si otra carrera o usuario ya ha reemplazado la ruta, cancelar el propietario anterior no afecta la nueva ruta. Los pasos ya enviados no se recuperan.
- SetBadLocation y SetBadObject se utilizan como una instantánea de las prohibiciones del tiempo de ejecución actual cuando se inicia la ruta. Se guardan durante su recálculo interno. Cambiar o borrar listas afecta a la siguiente ruta, en lugar de sobrescribir una que ya está en progreso.
- UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
- El tiempo de espera se cuenta después de que se acepta la solicitud e incluye partes posteriores de búsqueda y recálculo. stopOnStuck no considera que una búsqueda en ejecución sea un carácter atascado; Una vez finalizada la planificación, no se vuelven a tener en cuenta cambios de posición. El 1/0 final verifica las coordenadas reales, no solo la preparación del camino.
- El resultado tiene en cuenta la posición local del cliente; La corrección posterior del servidor aún es posible. Ejecutar comandos de movimiento competitivos de diferentes rutinas cambia la ruta general del personaje.
- Las configuraciones moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost y moveBetweenTwoCorners afectan el rendimiento. avoidMobiles/openDoors explícito anula los valores correspondientes para esta llamada.
- El resultado 0 no indica la causa exacta. Verifique las coordenadas, la conexión, la resistencia y el registro; No repitas el movimiento infinitamente sin UO.Wait y un límite de intentos.
- El puente principal registra el número de solicitud, las instancias de jugador/Pathfinder/mapa y el índice del mapa. Una nueva solicitud, cambio de contexto o rechazo final da 0; la verificación se repite después de leer las coordenadas y la última devolución de llamada. El tiempo de espera, maxSteps y callback=0 solo detienen la solicitud guardada, no una nueva ruta externa. El Bloqueado Temporal, mientras la recuperación sigue activa, no pierde la posesión: la espera continúa. Para el puente heredado externo sin IApiMovementOwnershipBridge, se conserva el mecanismo compatible anterior.
- El Pathfinder general almacena hasta 8 prohibiciones direccionales X/Y/Z temporales durante 2000 ms, solo en caso de movimiento rechazado de la solicitud activa correspondiente. La rotación, la secuencia desconocida, la resincronización y la solicitud antigua/extraña no crean dicha prohibición. Una nueva solicitud externa y la pérdida del contexto del mapa/jugador los borra. La búsqueda de geometría cargada intenta omitir la transición; es no conocer todos los obstáculos del servidor. Sin cambiar el X/Y/Z del reproductor, se permiten hasta 8 recálculos internos con una pausa de al menos 40 ms. No existe un camino completo o este presupuesto se ha agotado: la ruta termina. Luego, la tarea coordinada se completa después de procesar los pasos enviados; mobile-Follow puede intentarlo nuevamente debido a su retraso.

La devolución de llamada del paso en C# se registra explícitamente a través de RegisterStepCallback(nombre, Func<int,int,int,bool>) o Func<int,int,int,int>. Las coordenadas x/y/z se transmiten como int; false/0 detiene la ruta, true/número distinto de cero continúa. El registro es válido en la ejecución actual y se libera con ella.

<a name="uo-newmovexy-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-newmovexy-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.NewMoveXY((UO.GetX() + 3), UO.GetY(), true, 0, false);
UO.Print("NewMoveXY: " + Convert.ToString(result));
```

<a name="uo-newmovexy-1-llega-al-siguiente-punto-y-comprueba-el-resultado-guión-directo"></a>
#### 1. Llega al siguiente punto y comprueba el resultado: guión directo.

**Parámetros y flujo de ejecución:**

- x/y — objetivo mundial; Optimizado=true, Precisión=0 requiere X/Y preciso, Correr=false especifica caminar.
- ok - int 1 o 0, no la cantidad de celdas pasadas. El objetivo debe estar disponible en el mapa actual.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-newmovexy-2-correr-con-límite-de-tiempo-y-distancia-función-de-secuencia-de-comandos"></a>
#### 2. Correr con límite de tiempo y distancia: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 1445/1690 - ejemplo de objetivo; Accuracy=1 permite aparcar cerca. Corriendo=true. StepCallback=0 desactiva la devolución de llamada.
- tiempo de espera=5000 ms; maxSteps=100 movimientos observados; maxDistance=30 se verifica desde el origen.
- AccuracyZ=255 no requiere piso; avoidMobiles=true, openDoors=true, stopOnStuck=true incluyen estas condiciones.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

<a name="uo-newmovexy-3-prueba-de-resistencia-en-devolución-de-llamada---clase-de-script"></a>
#### 3. Prueba de resistencia en devolución de llamada - clase de script

**Parámetros y flujo de ejecución:**

- StepCallback="AfterStep" recibe tres coordenadas. El registro RegisterStepCallback asocia el nombre con el delegado bool. Cuando Stamina <= 10 regresa false y deja de moverse; true continúa la ruta.
- timeout=5000 ms limita la espera. La devolución de llamada se realiza después de que se detecta un cambio y no se garantiza para cada paso de la red; No hagas una larga espera ni una nueva ruta en él.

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
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

<a name="uo-newmovexy-4-gotopoint-código-de-función-auxiliar-completo-y-principal-script-directo"></a>
#### 4. GoToPoint: código de función auxiliar completo y principal: script directo

**Parámetros y flujo de ejecución:**

- GoToPoint es una función auxiliar solo para este ejemplo. Sus cuatro parámetros x/y/accuracy/running se describen arriba de la declaración de la función; el cuerpo completo de la función está en el mismo bloque copiado.
- Main evalúa el objetivo y llama a GoToPoint. Agrega optimizado=true, devolución de llamada=0, tiempo de espera=8000 y maxSteps=100, llama a NewMoveXY una vez y pasa el int devuelto a Principal.
- NewMoveXY es un comando de cliente integrado. Su búsqueda A*, verificación de permeabilidad y procesamiento de los pasos del servidor se implementan en el cliente y no en procedimientos ocultos adicionales de este script.
- En este ejemplo, la devolución de llamada está deshabilitada. Si otro ejemplo especifica un nombre de devolución de llamada o llama a una función de script adicional, su definición también debe proporcionarse en su totalidad.
- En C# comprobar si (alcanzado!= 0); un resultado numérico de 0 indica falla. Una comparación directa de int con bool no es aceptable. Una cancelación de emergencia interrumpe la ejecución y no es necesario devolver false.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-newmovexy-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running--uonewmovexyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running)` — `UO.NewMoveXY(Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback--uonewmovexyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout--uonewmovexyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps--uonewmovexyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance--uonewmovexyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz--uonewmovexyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles--uonewmovexyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles-opendoors--uonewmovexyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles, openDoors)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles-opendoors-stoponstuck--uonewmovexyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles, openDoors, stopOnStuck)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any), `openDoors` (Any), `stopOnStuck` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-opendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uoopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uoopendoor) · [English](EN-UO-Topic-movement-Part-2#uoopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uoopendoor) · [Français](FR-UO-Topic-movement-Part-2#uoopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uoopendoor) · [Español](ES-UO-Topic-movement-Part-2#uoopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uoopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uoopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uoopendoor)

<a name="uo-opendoor-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.OpenDoor();
```

Solicita que se abra la puerta para el personaje.

<a name="uo-opendoor-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-opendoor-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-opendoor-comportamiento"></a>
### Comportamiento

- OpenDoor llama a GameActions.OpenDoor a través de Invocar. No se acepta puerta serial; las reglas de búsqueda y descubrimiento pertenecen a GameActions/servidor.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

<a name="uo-opendoor-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-opendoor-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="uo-opendoor-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita que se abra la puerta para el personaje.

```csharp
UO.OpenDoor();
```

<a name="uo-opendoor-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- OpenDoor llama a GameActions.OpenDoor a través de Invocar. No se acepta puerta serial; las reglas de búsqueda y descubrimiento pertenecen a GameActions/servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opendoor-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-opendoor-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-opendoor-uoopendoor--uoopendoor"></a>
#### `UO.OpenDoor()` — `UO.OpenDoor()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](ES-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeopendoor): `bridge.OpenDoor()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-pmove"></a>
## UO.PMove

PMove espera la búsqueda de ruta y el final del movimiento. XY exige coordenadas exactas; XYZ también exige la altura indicada. Devuelve void: compara las coordenadas reales. NewMoveXY o MoveXYZ ofrecen un resultado numérico. No hay un plazo implícito de 30 segundos.

[UO.PMove](ES-API-UO-PMove)

<a name="uo-predicteddirection"></a>
## UO.PredictedDirection
[Українська](UO-Topic-movement-Part-2#uopredicteddirection) · [Русский](RU-UO-Topic-movement-Part-2#uopredicteddirection) · [English](EN-UO-Topic-movement-Part-2#uopredicteddirection) · [Deutsch](DE-UO-Topic-movement-Part-2#uopredicteddirection) · [Français](FR-UO-Topic-movement-Part-2#uopredicteddirection) · [Italiano](IT-UO-Topic-movement-Part-2#uopredicteddirection) · [Español](ES-UO-Topic-movement-Part-2#uopredicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uopredicteddirection) · [日本語](JA-UO-Topic-movement-Part-2#uopredicteddirection) · [한국어](KO-UO-Topic-movement-Part-2#uopredicteddirection)

<a name="uo-predicteddirection-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.PredictedDirection();
```

Lee el lado de la dirección prevista después de los pasos ya en cola del personaje.

<a name="uo-predicteddirection-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-predicteddirection-valor-devuelto"></a>
### Valor devuelto

dirección int 0..7, sin bit de ejecución. 0 - norte o ausencia de carácter.

<a name="uo-predicteddirection-comportamiento"></a>
### Comportamiento

- Sólo la función que se muestra en la sintaxis es UO sin argumentos. No hay parámetros de objetivo, serial, type, objetivo, distancia o tiempo de espera. El número que no sea bool, ID o la notación en mosaico: 1 no significa lograr el objetivo.
- GetEndPosition lee la dirección X/Y/Z/del último Mobile.Step ya agregado. Cuando la cola está vacía, lee la posición/dirección actual del personaje. Esta es una lectura O(1): el paso no se recupera, el movimiento y el paquete no se envían, la ruta no se calcula, el comando no espera un logro.
- Direcciones mundiales: 0 norte, 1 noreste, 2 este, 3 sureste, 4 sur, 5 suroeste, 6 oeste, 7 noroeste. La pantalla es isométrica. Direction.Mask elimina la bandera de ejecución; la velocidad no regresa.
- Este es un pronóstico local, no una llegada confirmada. Los pasos nuevos/completados, la falla del servidor, la limpieza de la cola o el teletransporte pueden cambiarlo. Las llamadas a componentes individuales no son atómicas; una coincidencia X no prueba una coincidencia Y/Z ni una confirmación del servidor.
- Invoke realiza una lectura en el hilo del juego; El hilo de trabajo está esperando que el administrador procese la solicitud. La cancelación del guión interrumpe la espera. No se agregan pausas ni solicitudes de red adicionales.
- Las implementaciones externas de IApiBridge sin IPredictedMovementBridge conservan una lectura alternativa de las coordenadas/dirección actuales. Classic UO implementa una interfaz compatible con colas.

<a name="uo-predicteddirection-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-predicteddirection-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="uo-predicteddirection-1-leer-un-componente-guión-directo"></a>
#### 1. Leer un componente: guión directo

**Parámetros y flujo de ejecución:**

- predicho guarda una llamada sin argumentos; Convertir.ToString formatea el número del registro.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predicteddirection-2-observar-el-cambio-de-pronóstico-función-de-script"></a>
#### 2. Observar el cambio de pronóstico: función de script

**Parámetros y flujo de ejecución:**

- UO.Wait(100) pausa el ejemplo durante 100 ms. el antes y el después pueden coincidir incluso con un movimiento intermedio; estas lecturas no inician un movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predicteddirection-3-función-de-comparación-completa-clase-de-script"></a>
#### 3. Función de comparación completa: clase de script

**Parámetros y flujo de ejecución:**

- esperado: un ejemplo de coordenadas/altura/dirección, no un argumento para el comando nativo. PredictionEquals verifica UO.Self(), lee el valor una vez y devuelve 1 (condición cumplida) si es igual; en caso contrario, 0 (condición no cumplida). El código de función completo se muestra debajo de Principal. La coincidencia de un componente no significa llegada.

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
        if (Truth(Truth(PredictionEquals(4)) == true))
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

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predicteddirection-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
#### `UO.PredictedDirection()` — `UO.PredictedDirection()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-18).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(3)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement-Part-2#uopredictedx) · [Русский](RU-UO-Topic-movement-Part-2#uopredictedx) · [English](EN-UO-Topic-movement-Part-2#uopredictedx) · [Deutsch](DE-UO-Topic-movement-Part-2#uopredictedx) · [Français](FR-UO-Topic-movement-Part-2#uopredictedx) · [Italiano](IT-UO-Topic-movement-Part-2#uopredictedx) · [Español](ES-UO-Topic-movement-Part-2#uopredictedx) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uopredictedx) · [日本語](JA-UO-Topic-movement-Part-2#uopredictedx) · [한국어](KO-UO-Topic-movement-Part-2#uopredictedx)

<a name="uo-predictedx-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.PredictedX();
```

Lee la coordenada X prevista después de los pasos ya en cola del personaje.

<a name="uo-predictedx-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-predictedx-valor-devuelto"></a>
### Valor devuelto

int X en las celdas del mapa. 0 - coordenada válida o ausencia de carácter.

<a name="uo-predictedx-comportamiento"></a>
### Comportamiento

- Sólo la función que se muestra en la sintaxis es UO sin argumentos. No hay parámetros de objetivo, serial, type, objetivo, distancia o tiempo de espera. El número que no sea bool, ID o la notación en mosaico: 1 no significa lograr el objetivo.
- GetEndPosition lee la dirección X/Y/Z/del último Mobile.Step ya agregado. Cuando la cola está vacía, lee la posición/dirección actual del personaje. Esta es una lectura O(1): el paso no se recupera, el movimiento y el paquete no se envían, la ruta no se calcula, el comando no espera un logro.
- X e Y son coordenadas mundiales/mapa, no píxeles de contenedor. Z es la altura, no el número del piso. Se devuelve un único componente, no una matriz ni el destino final de toda la ruta.
- Este es un pronóstico local, no una llegada confirmada. Los pasos nuevos/completados, la falla del servidor, la limpieza de la cola o el teletransporte pueden cambiarlo. Las llamadas a componentes individuales no son atómicas; una coincidencia X no prueba una coincidencia Y/Z ni una confirmación del servidor.
- Invoke realiza una lectura en el hilo del juego; El hilo de trabajo está esperando que el administrador procese la solicitud. La cancelación del guión interrumpe la espera. No se agregan pausas ni solicitudes de red adicionales.
- Las implementaciones externas de IApiBridge sin IPredictedMovementBridge conservan una lectura alternativa de las coordenadas/dirección actuales. Classic UO implementa una interfaz compatible con colas.

<a name="uo-predictedx-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-predictedx-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="uo-predictedx-1-leer-un-componente-guión-directo"></a>
#### 1. Leer un componente: guión directo

**Parámetros y flujo de ejecución:**

- predicho guarda una llamada sin argumentos; Convertir.ToString formatea el número del registro.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedx-2-observar-el-cambio-de-pronóstico-función-de-script"></a>
#### 2. Observar el cambio de pronóstico: función de script

**Parámetros y flujo de ejecución:**

- UO.Wait(100) pausa el ejemplo durante 100 ms. el antes y el después pueden coincidir incluso con un movimiento intermedio; estas lecturas no inician un movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedx-3-función-de-comparación-completa-clase-de-script"></a>
#### 3. Función de comparación completa: clase de script

**Parámetros y flujo de ejecución:**

- esperado: un ejemplo de coordenadas/altura/dirección, no un argumento para el comando nativo. PredictionEquals verifica UO.Self(), lee el valor una vez y devuelve 1 (condición cumplida) si es igual; en caso contrario, 0 (condición no cumplida). El código de función completo se muestra debajo de Principal. La coincidencia de un componente no significa llegada.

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
        if (Truth(Truth(PredictionEquals(1445)) == true))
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

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedx-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-predictedx-uopredictedx--uopredictedx"></a>
#### `UO.PredictedX()` — `UO.PredictedX()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-13).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement-Part-2#uopredictedy) · [Русский](RU-UO-Topic-movement-Part-2#uopredictedy) · [English](EN-UO-Topic-movement-Part-2#uopredictedy) · [Deutsch](DE-UO-Topic-movement-Part-2#uopredictedy) · [Français](FR-UO-Topic-movement-Part-2#uopredictedy) · [Italiano](IT-UO-Topic-movement-Part-2#uopredictedy) · [Español](ES-UO-Topic-movement-Part-2#uopredictedy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uopredictedy) · [日本語](JA-UO-Topic-movement-Part-2#uopredictedy) · [한국어](KO-UO-Topic-movement-Part-2#uopredictedy)

<a name="uo-predictedy-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.PredictedY();
```

Lee la coordenada Y prevista después de los pasos ya en cola del personaje.

<a name="uo-predictedy-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-predictedy-valor-devuelto"></a>
### Valor devuelto

int Y en las celdas del mapa. 0 - coordenada válida o ausencia de carácter.

<a name="uo-predictedy-comportamiento"></a>
### Comportamiento

- Sólo la función que se muestra en la sintaxis es UO sin argumentos. No hay parámetros de objetivo, serial, type, objetivo, distancia o tiempo de espera. El número que no sea bool, ID o la notación en mosaico: 1 no significa lograr el objetivo.
- GetEndPosition lee la dirección X/Y/Z/del último Mobile.Step ya agregado. Cuando la cola está vacía, lee la posición/dirección actual del personaje. Esta es una lectura O(1): el paso no se recupera, el movimiento y el paquete no se envían, la ruta no se calcula, el comando no espera un logro.
- X e Y son coordenadas mundiales/mapa, no píxeles de contenedor. Z es la altura, no el número del piso. Se devuelve un único componente, no una matriz ni el destino final de toda la ruta.
- Este es un pronóstico local, no una llegada confirmada. Los pasos nuevos/completados, la falla del servidor, la limpieza de la cola o el teletransporte pueden cambiarlo. Las llamadas a componentes individuales no son atómicas; una coincidencia X no prueba una coincidencia Y/Z ni una confirmación del servidor.
- Invoke realiza una lectura en el hilo del juego; El hilo de trabajo está esperando que el administrador procese la solicitud. La cancelación del guión interrumpe la espera. No se agregan pausas ni solicitudes de red adicionales.
- Las implementaciones externas de IApiBridge sin IPredictedMovementBridge conservan una lectura alternativa de las coordenadas/dirección actuales. Classic UO implementa una interfaz compatible con colas.

<a name="uo-predictedy-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-predictedy-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="uo-predictedy-1-leer-un-componente-guión-directo"></a>
#### 1. Leer un componente: guión directo

**Parámetros y flujo de ejecución:**

- predicho guarda una llamada sin argumentos; Convertir.ToString formatea el número del registro.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedy-2-observar-el-cambio-de-pronóstico-función-de-script"></a>
#### 2. Observar el cambio de pronóstico: función de script

**Parámetros y flujo de ejecución:**

- UO.Wait(100) pausa el ejemplo durante 100 ms. el antes y el después pueden coincidir incluso con un movimiento intermedio; estas lecturas no inician un movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedy-3-función-de-comparación-completa-clase-de-script"></a>
#### 3. Función de comparación completa: clase de script

**Parámetros y flujo de ejecución:**

- esperado: un ejemplo de coordenadas/altura/dirección, no un argumento para el comando nativo. PredictionEquals verifica UO.Self(), lee el valor una vez y devuelve 1 (condición cumplida) si es igual; en caso contrario, 0 (condición no cumplida). El código de función completo se muestra debajo de Principal. La coincidencia de un componente no significa llegada.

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
        if (Truth(Truth(PredictionEquals(1690)) == true))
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

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedy-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-predictedy-uopredictedy--uopredictedy"></a>
#### `UO.PredictedY()` — `UO.PredictedY()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-13).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement-Part-2#uopredictedz) · [Русский](RU-UO-Topic-movement-Part-2#uopredictedz) · [English](EN-UO-Topic-movement-Part-2#uopredictedz) · [Deutsch](DE-UO-Topic-movement-Part-2#uopredictedz) · [Français](FR-UO-Topic-movement-Part-2#uopredictedz) · [Italiano](IT-UO-Topic-movement-Part-2#uopredictedz) · [Español](ES-UO-Topic-movement-Part-2#uopredictedz) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uopredictedz) · [日本語](JA-UO-Topic-movement-Part-2#uopredictedz) · [한국어](KO-UO-Topic-movement-Part-2#uopredictedz)

<a name="uo-predictedz-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.PredictedZ();
```

Lee la altura Z prevista después de los pasos ya en cola del personaje.

<a name="uo-predictedz-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-predictedz-valor-devuelto"></a>
### Valor devuelto

int Z, altura con signo -128..127; se mantiene un valor negativo. 0 - altura aceptable o ausencia del personaje.

<a name="uo-predictedz-comportamiento"></a>
### Comportamiento

- Sólo la función que se muestra en la sintaxis es UO sin argumentos. No hay parámetros de objetivo, serial, type, objetivo, distancia o tiempo de espera. El número que no sea bool, ID o la notación en mosaico: 1 no significa lograr el objetivo.
- GetEndPosition lee la dirección X/Y/Z/del último Mobile.Step ya agregado. Cuando la cola está vacía, lee la posición/dirección actual del personaje. Esta es una lectura O(1): el paso no se recupera, el movimiento y el paquete no se envían, la ruta no se calcula, el comando no espera un logro.
- X e Y son coordenadas mundiales/mapa, no píxeles de contenedor. Z es la altura, no el número del piso. Se devuelve un único componente, no una matriz ni el destino final de toda la ruta.
- Este es un pronóstico local, no una llegada confirmada. Los pasos nuevos/completados, la falla del servidor, la limpieza de la cola o el teletransporte pueden cambiarlo. Las llamadas a componentes individuales no son atómicas; una coincidencia X no prueba una coincidencia Y/Z ni una confirmación del servidor.
- Invoke realiza una lectura en el hilo del juego; El hilo de trabajo está esperando que el administrador procese la solicitud. La cancelación del guión interrumpe la espera. No se agregan pausas ni solicitudes de red adicionales.
- Las implementaciones externas de IApiBridge sin IPredictedMovementBridge conservan una lectura alternativa de las coordenadas/dirección actuales. Classic UO implementa una interfaz compatible con colas.

<a name="uo-predictedz-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-predictedz-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="uo-predictedz-1-leer-un-componente-guión-directo"></a>
#### 1. Leer un componente: guión directo

**Parámetros y flujo de ejecución:**

- predicho guarda una llamada sin argumentos; Convertir.ToString formatea el número del registro.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedz-2-observar-el-cambio-de-pronóstico-función-de-script"></a>
#### 2. Observar el cambio de pronóstico: función de script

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

<a name="uo-predictedz-3-función-de-comparación-completa-clase-de-script"></a>
#### 3. Función de comparación completa: clase de script

**Parámetros y flujo de ejecución:**

- esperado: un ejemplo de coordenadas/altura/dirección, no un argumento para el comando nativo. PredictionEquals verifica UO.Self(), lee el valor una vez y devuelve 1 (condición cumplida) si es igual; en caso contrario, 0 (condición no cumplida). El código de función completo se muestra debajo de Principal. La coincidencia de un componente no significa llegada.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedz-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-predictedz-uopredictedz--uopredictedz"></a>
#### `UO.PredictedZ()` — `UO.PredictedZ()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-22).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(2)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uosetrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uosetrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uosetrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uosetrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uosetrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uosetrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uosetrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uosetrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uosetrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uosetrunmounttimer)

<a name="uo-setrunmounttimer-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SetRunMountTimer(object? value);
```

Establece el intervalo de pasos para correr a caballo. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.

<a name="uo-setrunmounttimer-parámetros"></a>
### Parámetros

- `value`: número entero requerido de milisegundos. Rango 100..2000; los valores más pequeños, incluidos 0 y los negativos, aumentan a 100, los valores más grandes disminuyen a 2000.

<a name="uo-setrunmounttimer-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada. Para leer el espaciado aplicado, use UO.GetRunMountTimer(). Esto no es una confirmación del paso por parte del servidor.

<a name="uo-setrunmounttimer-comportamiento"></a>
### Comportamiento

- El ajuste se aplica al modo de conducción. El valor estándar y mínimo permitido es 100 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-setrunmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-setrunmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
#### 1. Restaurar el tempo estándar - guión directo

**Parámetros y flujo de ejecución:**

- Valor=100 - milisegundos. La llamada establece un movimiento posterior, pero no inicia una ruta.

```csharp
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
#### 2. Reducir temporalmente la velocidad de una solicitud de movimiento: función de script

**Parámetros y flujo de ejecución:**

- Valor=200 agrega 100 ms al intervalo estándar. El cambio sólo se aplica a las carreras a caballo. Por ejemplo, seleccione una dirección libre.
- UO.Step obtiene Direction=2 y Running=true. El código 7 sólo puede significar girar; otros códigos no son true/false. `finally` restaura la configuración anterior en caso de apagado normal o manejo de errores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrunmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
#### 3. Verifique la protección contra valores demasiado bajos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de que el Valor = 1 aplicado sea igual a 100. El ejemplo no mueve el carácter y restaura el espaciado original.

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
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrunmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
#### `UO.SetRunMountTimer(value)` — `UO.SetRunMountTimer(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-17).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ES-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uosetrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uosetrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uosetrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uosetrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uosetrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uosetrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uosetrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uosetrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uosetrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uosetrununmounttimer)

<a name="uo-setrununmounttimer-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SetRunUnmountTimer(object? value);
```

Establece el intervalo de zancada al caminar. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.

<a name="uo-setrununmounttimer-parámetros"></a>
### Parámetros

- `value`: número entero requerido de milisegundos. Rango 200..2000; los valores más pequeños, incluidos 0 y los negativos, aumentan a 200, los valores más grandes disminuyen a 2000.

<a name="uo-setrununmounttimer-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada. Para leer el espaciado aplicado, use UO.GetRunUnmountTimer(). Esto no es una confirmación del paso por parte del servidor.

<a name="uo-setrununmounttimer-comportamiento"></a>
### Comportamiento

- La configuración se aplica al modo caminar. El valor estándar y mínimo permitido es 200 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-setrununmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-setrununmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
#### 1. Restaurar el tempo estándar - guión directo

**Parámetros y flujo de ejecución:**

- Valor=200 - milisegundos. La llamada establece un movimiento posterior, pero no inicia una ruta.

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
#### 2. Reducir temporalmente la velocidad de una solicitud de movimiento: función de script

**Parámetros y flujo de ejecución:**

- Valor=300 agrega 100 ms al intervalo estándar. El cambio sólo se aplica a correr a pie. Por ejemplo, seleccione una dirección libre.
- UO.Step obtiene Direction=2 y Running=true. El código 7 sólo puede significar girar; otros códigos no son true/false. `finally` restaura la configuración anterior en caso de apagado normal o manejo de errores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrununmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
#### 3. Verifique la protección contra valores demasiado bajos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de que el Valor = 1 aplicado sea igual a 200. El ejemplo no mueve el carácter y restaura el espaciado original.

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrununmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
#### `UO.SetRunUnmountTimer(value)` — `UO.SetRunUnmountTimer(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ES-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uosetwalkmounttimer)

<a name="uo-setwalkmounttimer-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SetWalkMountTimer(object? value);
```

Establece el intervalo de pasos para caminar a caballo. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.

<a name="uo-setwalkmounttimer-parámetros"></a>
### Parámetros

- `value`: número entero requerido de milisegundos. Rango 200..2000; los valores más pequeños, incluidos 0 y los negativos, aumentan a 200, los valores más grandes disminuyen a 2000.

<a name="uo-setwalkmounttimer-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada. Para leer el espaciado aplicado, use UO.GetWalkMountTimer(). Esto no es una confirmación del paso por parte del servidor.

<a name="uo-setwalkmounttimer-comportamiento"></a>
### Comportamiento

- El ajuste se aplica al modo de conducción. El valor estándar y mínimo permitido es 200 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-setwalkmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-setwalkmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
#### 1. Restaurar el tempo estándar - guión directo

**Parámetros y flujo de ejecución:**

- Valor=200 - milisegundos. La llamada establece un movimiento posterior, pero no inicia una ruta.

```csharp
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
#### 2. Reducir temporalmente la velocidad de una solicitud de movimiento: función de script

**Parámetros y flujo de ejecución:**

- Valor=300 agrega 100 ms al intervalo estándar. El cambio sólo aplica para paseos a caballo. Por ejemplo, seleccione una dirección libre.
- UO.Step obtiene Direction=2 y Running=false. El código 7 sólo puede significar girar; otros códigos no son true/false. `finally` restaura la configuración anterior en caso de apagado normal o manejo de errores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
#### 3. Verifique la protección contra valores demasiado bajos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de que el Valor = 1 aplicado sea igual a 200. El ejemplo no mueve el carácter y restaura el espaciado original.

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
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-setwalkmounttimer-uosetwalkmounttimervalue--uosetwalkmounttimerany"></a>
#### `UO.SetWalkMountTimer(value)` — `UO.SetWalkMountTimer(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-30).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ES-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setwalkmounttimer":

                    state.WalkMountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uosetwalkunmounttimer)

<a name="uo-setwalkunmounttimer-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SetWalkUnmountTimer(object? value);
```

Establece el intervalo de pasos para caminar. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.

<a name="uo-setwalkunmounttimer-parámetros"></a>
### Parámetros

- `value`: número entero requerido de milisegundos. Rango 400..2000; los valores más pequeños, incluidos 0 y los negativos, aumentan a 400, los valores más grandes disminuyen a 2000.

<a name="uo-setwalkunmounttimer-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada. Para leer el espaciado aplicado, use UO.GetWalkUnmountTimer(). Esto no es una confirmación del paso por parte del servidor.

<a name="uo-setwalkunmounttimer-comportamiento"></a>
### Comportamiento

- La configuración se aplica al modo caminar. El valor estándar y mínimo permitido es 400 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-setwalkunmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-setwalkunmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
#### 1. Restaurar el tempo estándar - guión directo

**Parámetros y flujo de ejecución:**

- Valor=400 - milisegundos. La llamada establece un movimiento posterior, pero no inicia una ruta.

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
#### 2. Reducir temporalmente la velocidad de una solicitud de movimiento: función de script

**Parámetros y flujo de ejecución:**

- Valor=500 agrega 100 ms al intervalo estándar. El cambio sólo aplica para caminar. Por ejemplo, seleccione una dirección libre.
- UO.Step obtiene Direction=2 y Running=false. El código 7 sólo puede significar girar; otros códigos no son true/false. `finally` restaura la configuración anterior en caso de apagado normal o manejo de errores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkunmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
#### 3. Verifique la protección contra valores demasiado bajos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de que el Valor = 1 aplicado sea igual a 400. El ejemplo no mueve el carácter y restaura el espaciado original.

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkunmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-setwalkunmounttimer-uosetwalkunmounttimervalue--uosetwalkunmounttimerany"></a>
#### `UO.SetWalkUnmountTimer(value)` — `UO.SetWalkUnmountTimer(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-14).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ES-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-step"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uostep) · [Русский](RU-UO-Topic-movement-Part-2#uostep) · [English](EN-UO-Topic-movement-Part-2#uostep) · [Deutsch](DE-UO-Topic-movement-Part-2#uostep) · [Français](FR-UO-Topic-movement-Part-2#uostep) · [Italiano](IT-UO-Topic-movement-Part-2#uostep) · [Español](ES-UO-Topic-movement-Part-2#uostep) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uostep) · [日本語](JA-UO-Topic-movement-Part-2#uostep) · [한국어](KO-UO-Topic-movement-Part-2#uostep)

<a name="uo-step-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.Step(object? direction, object? running);
```

Solicita un solo paso/rotación y, si se envió un paso, espera la confirmación del servidor.

<a name="uo-step-parámetros"></a>
### Parámetros

- `direction` — Dirección 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=O, 7=NW. La implementación aplica un bit a bit &7; utilice 0..7 para mayor claridad.
- `running` - true/1 - ejecutar solicitud, false/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.

<a name="uo-step-valor-devuelto"></a>
### Valor devuelto

int: 7 — se confirma el paso o sólo se realiza un giro; 5 — el servidor rechazó el paso; 4 — tiempo de espera agotado (hasta 10000 ms); 3 — paso bloqueado por el cliente; 2 — la cola está llena; 0 - fallo general, parada o resistencia insuficiente. No es true/false: por ejemplo, el código distinto de cero 5 significa falla.

<a name="uo-step-comportamiento"></a>
### Comportamiento

- Un equipo puede rotar al personaje primero; Esto no significa necesariamente pasar al siguiente cuadrado.
- Se tienen en cuenta moveCheckStamina, moveExitOnDisconnect y moveOpenDoor. La prohibición del servidor y la prohibición local son diferentes.
- No repita el comando en bucle sin analizar el resultado y UO.Wait: La cola de movimiento y la velocidad del servidor están limitadas.
- QueueStep en la transmisión del juego verifica el jugador, la conexión, la dirección, la cola, el tempo y el tráfico local. Antes de Player.Walk, cada llamada registra por separado las generaciones Confirmar/Denegar de su secuencia y Walker; luego devuelve el resultado junto con esta instantánea. Step y pendiente StepControlled verifican solo este par almacenado, no los campos comunes de la siguiente solicitud; el jugador sustituto/Walker finaliza la espera con una negativa general. La confirmación de otro comando regular no confirma este paso. La rotación sin movimiento sigue siendo un caso aparte.

<a name="uo-step-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-step-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-step-1-paso-al-este---guión-directo"></a>
#### 1. Paso al este - Guión directo

**Parámetros y flujo de ejecución:**

- Direction=2 — E, Corriendo=false — paso.
- Se verifica el código exacto 7; Para confirmar el movimiento, compare X/Y antes y después.

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-2-distinguir-rotación-de-traducción---función-de-script"></a>
#### 2. Distinguir rotación de traducción - función de script

**Parámetros y flujo de ejecución:**

- Direction=0 - N. Las coordenadas se leen antes y después de la llamada.
- Es posible que se mantenga la posición sin cambios en caso de rotación o falla, por lo que el resultado se necesita por separado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-3-manejar-la-falla-del-servidor-cuando-se-ejecuta-clase-de-script"></a>
#### 3. Manejar la falla del servidor cuando se ejecuta: clase de script

**Parámetros y flujo de ejecución:**

- Direction=4 — S, Running=true.
- Código 5: falla del servidor. UO.Wait=250 ms especifica una pausa para el script y no garantiza que el siguiente intento sea exitoso.

<a name="uo-step-velocidad-de-conducción-estándar"></a>
### Velocidad de conducción estándar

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-step-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-step-uostepdirection-running--uostepanyany"></a>
#### `UO.Step(direction, running)` — `UO.Step(Any,Any)`

**Parámetros:** `direction` (Any), `running` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](ES-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeopendoor): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](ES-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgestep): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ES-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgestamina): `bridge.Stamina`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "step":

                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                        return new InjectionValue(0);

                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                        return new InjectionValue(0);

                    if (state.MoveOpenDoor != 0)

                        bridge.OpenDoor();

                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uostepq) · [Русский](RU-UO-Topic-movement-Part-2#uostepq) · [English](EN-UO-Topic-movement-Part-2#uostepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uostepq) · [Français](FR-UO-Topic-movement-Part-2#uostepq) · [Italiano](IT-UO-Topic-movement-Part-2#uostepq) · [Español](ES-UO-Topic-movement-Part-2#uostepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uostepq) · [日本語](JA-UO-Topic-movement-Part-2#uostepq) · [한국어](KO-UO-Topic-movement-Part-2#uostepq)

<a name="uo-stepq-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.StepQ(object? direction, object? run);
int UO.StepQ(object? direction, object? run, object? timeout);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue, object? waitForAck);
```

Solicita un paso en la cola; el formulario adicional podrá esperar a que la cola quede libre y confirmada.

<a name="uo-stepq-parámetros"></a>
### Parámetros

- `direction` — Dirección 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=O, 7=NW. La implementación aplica un bit a bit &7; utilice 0..7 para mayor claridad.
- `run` - true/1 - ejecutar solicitud, false/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.
- `timeout`: tiempo de espera de cola opcional en ms. 0/negativo no espera su liberación; con waitForAck=true y tiempo de espera=0 se espera confirmación antes de 10000 ms. Si el valor es positivo, la espera de confirmación recibe un período separado de la misma duración.
- `queue`: indicador opcional, predeterminado true. false transmite forcePacket al solicitar un paso; no anula las restricciones del servidor ni borra la cola acumulada.
- `waitForAck` - false/ausente: devuelve el resultado de la declaración inmediatamente. true — para el paso enviado, espere la confirmación/rechazo.

<a name="uo-stepq-valor-devuelto"></a>
### Valor devuelto

int sin waitForAck: 0..255 — secuencia de la solicitud enviada, incluido el 0 válido; 256 - solo girar; -2 — obstáculo para el cliente; -1 - fallo general/cola llena/apagado/resistencia. Con waitForAck=true: 7 - confirmación, 5 - fallo del servidor, 4 - tiempo de espera; -1/-2/256 conserva el significado anterior. El número 7 en el formulario sin esperar es una secuencia, no una confirmación. Verificar códigos numéricos específicos; si (resultado) para int en C# no es válido.

<a name="uo-stepq-comportamiento"></a>
### Comportamiento

- Un equipo puede rotar al personaje primero; Esto no significa necesariamente pasar al siguiente cuadrado.
- Se tienen en cuenta moveCheckStamina, moveExitOnDisconnect y moveOpenDoor. La prohibición del servidor y la prohibición local son diferentes.
- No repita el comando en bucle sin analizar el resultado y UO.Wait: La cola de movimiento y la velocidad del servidor están limitadas.
- Sin esperar, el comando no confirma el cambio de posición. LastStepQUsedDoor indica un intento de abrir la puerta, no el resultado del paso.
- QueueStep en la transmisión del juego verifica el jugador, la conexión, la dirección, la cola, el tempo y el tráfico local. Antes de Player.Walk, cada llamada registra por separado las generaciones Confirmar/Denegar de su secuencia y Walker; luego devuelve el resultado junto con esta instantánea. Step y pendiente StepControlled verifican solo este par almacenado, no los campos comunes de la siguiente solicitud; el jugador sustituto/Walker finaliza la espera con una negativa general. La confirmación de otro comando regular no confirma este paso. La rotación sin movimiento sigue siendo un caso aparte.

<a name="uo-stepq-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-stepq-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="uo-stepq-1-obtener-secuencia-sin-esperar---guión-directo"></a>
#### 1. Obtener secuencia sin esperar - guión directo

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

<a name="uo-stepq-2-espere-confirmación---función-de-script"></a>
#### 2. Espere confirmación - función de script

**Parámetros y flujo de ejecución:**

- direction=4 — S, run=true, timeout=1500 EM. cola =true, waitForAck=true.
- Es posible que se necesiten hasta dos intervalos de 1500 ms para esperar un asiento y luego reconocerlo. 256 requiere una consideración separada de la rotación.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-stepq-3-procese-por-separado-el-muro-local---clase-de-script"></a>
#### 3. Procese por separado el muro local - clase de script

**Parámetros y flujo de ejecución:**

- dirección=6 — W, correr=false; timeout=0 no espera en la fila; cola=false solicita forcePacket, waitForAck=false.
- ForcePacket no da derecho a atravesar el muro. Para -2, calcule una ruta diferente en lugar de enviar a la misma celda nuevamente.

<a name="uo-stepq-velocidad-de-conducción-estándar"></a>
### Velocidad de conducción estándar

Intervalo mínimo de paso: caminar - caminar 400 ms, correr 200 ms; montar a caballo - caminar 200 ms, correr 100 ms.

Estos son límites de cliente estándar, no configuraciones definidas automáticamente para su fragmento. La velocidad del servidor y los modos de vuelo se cuentan por separado. Los temporizadores de guiones pueden ralentizar el movimiento, pero no reducen estos límites.

Los pasos, las rutas, Follow, los controles del mouse/teclas y el mapa utilizan la cola compartida del personaje. Reemplazar la ruta, girar o ajustar la posición por parte del servidor no cancela la pausa restante después de la solicitud del paso. Después del retraso, no hay una ráfaga rápida para compensar los fotogramas perdidos. La espera de confirmación, los obstáculos y la mala comunicación pueden ralentizar el movimiento.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stepq-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-stepq-uostepqdirection-run--uostepqanyany"></a>
#### `UO.StepQ(direction, run)` — `UO.StepQ(Any,Any)`

**Parámetros:** `direction` (Any), `run` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ES-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoregister-stepq).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocompactstepq): `CompactStepQ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
#### `UO.StepQ(direction, run, timeout)` — `UO.StepQ(Any,Any,Any)`

**Parámetros:** `direction` (Any), `run` (Any), `timeout` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ES-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoregister-stepq).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocompactstepq): `CompactStepQ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue)` — `UO.StepQ(Any,Any,Any,Any)`

**Parámetros:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ES-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoregister-stepq).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocompactstepq): `CompactStepQ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue, waitForAck)` — `UO.StepQ(Any,Any,Any,Any,Any)`

**Parámetros:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any), `waitForAck` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ES-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoregister-stepq).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocompactstepq): `CompactStepQ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uomovebetweentwocorners)

<a name="uo-movebetweentwocorners-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? value);
```

Resolución diagonal con dos cuadrados laterales bloqueados.

<a name="uo-movebetweentwocorners-parámetros"></a>
### Parámetros

- `value` — Nuevo valor opcional. 0 prohíbe, un valor distinto de cero se convierte en 1. El servidor puede rechazar dicho pase independientemente de la configuración del cliente.

<a name="uo-movebetweentwocorners-valor-devuelto"></a>
### Valor devuelto

int es el valor almacenado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

<a name="uo-movebetweentwocorners-comportamiento"></a>
### Comportamiento

- La configuración se almacena en el estado de ejecución y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-movebetweentwocorners-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-movebetweentwocorners-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movebetweentwocorners-1-configuración-de-lectura-guión-directo"></a>
#### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos, el estado no cambia.
- value es el valor numérico de esta configuración.

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="uo-movebetweentwocorners-2-establecer-valor-explícito-función-de-secuencia-de-comandos"></a>
#### 2. Establecer valor explícito: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- valor=0. 0 prohíbe, un valor distinto de cero se convierte en 1. El servidor puede rechazar dicho pase independientemente de la configuración del cliente.
- aplicado muestra el valor guardado, no el logro exitoso del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movebetweentwocorners-3-aplicar-a-una-sección-del-script-clase-de-script"></a>
#### 3. Aplicar a una sección del script: clase de script

**Parámetros y flujo de ejecución:**

- anterior almacena la configuración inicial; NewMoveXY está limitado a 3000 ms.
- El último comando restaura la configuración después del regreso del movimiento normal.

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
        var previous = UO.moveBetweenTwoCorners();
        UO.moveBetweenTwoCorners(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveBetweenTwoCorners(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movebetweentwocorners-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-movebetweentwocorners-uomovebetweentwocorners--uomovebetweentwocorners"></a>
#### `UO.moveBetweenTwoCorners()` — `UO.moveBetweenTwoCorners()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-24).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a name="uo-movebetweentwocorners-uomovebetweentwocornersvalue--uomovebetweentwocornersany"></a>
#### `UO.moveBetweenTwoCorners(value)` — `UO.moveBetweenTwoCorners(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-24).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movecheckstamina"></a>
## UO.moveCheckStamina

[Українська](UO-Topic-movement-Part-2#uomovecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uomovecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uomovecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uomovecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uomovecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uomovecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uomovecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomovecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uomovecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uomovecheckstamina)

### Firmas de C#

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? value);
```

### Finalidad

resistencia mínima para moverse en esta ejecución.

### Parámetros

`value` — resistencia mínima para moverse en esta ejecución. `0…int.MaxValue`.

### Valor devuelto

`dynamic` → CLR `int`: `UO.moveCheckStamina()` / `UO.moveCheckStamina(value)`.

Valor inicial: `0`.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

`InjectionRuntimeState.MoveCheckStamina → Pathfinder / PlayerMobile.Walk`.

En esta ejecución true fija `moveCheckStamina=0`, false fija 1. El paso entre personajes usa el umbral separado `moveThroughNPC`, que GUI IgnoreStamina no sustituye. El servidor puede rechazar el movimiento.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int threshold = Convert.ToInt32(UO.moveCheckStamina());
UO.Print("Local minimum stamina: " + threshold);
```

```csharp
UO.moveCheckStamina(25);
UO.Print("Explicit minimum: " + UO.moveCheckStamina());
UO.IgnoreStaminaCheck(true);
UO.Print("Ignore maps to zero: " + UO.moveCheckStamina());
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,moveCheckStamina 0
```

---

<a name="uo-moveexitondisconnect"></a>
## UO.moveExitOnDisconnect

[Українська](UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Русский](RU-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [English](EN-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Deutsch](DE-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Français](FR-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Italiano](IT-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Español](ES-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [日本語](JA-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [한국어](KO-UO-Topic-movement-Part-2#uomoveexitondisconnect)

<a name="uo-moveexitondisconnect-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? value);
```

Detener/rechazar el movimiento cuando se desconecta la conexión.

<a name="uo-moveexitondisconnect-parámetros"></a>
### Parámetros

- `value` — Nuevo valor opcional. 0 se apaga, un valor distinto de cero se convierte en 1. Deshabilitar la verificación le impide moverse en el servidor sin una conexión.

<a name="uo-moveexitondisconnect-valor-devuelto"></a>
### Valor devuelto

int es el valor almacenado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

<a name="uo-moveexitondisconnect-comportamiento"></a>
### Comportamiento

- La configuración se almacena en el estado de ejecución y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-moveexitondisconnect-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-moveexitondisconnect-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.moveExitOnDisconnect();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveexitondisconnect-1-configuración-de-lectura-guión-directo"></a>
#### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos, el estado no cambia.
- value es el valor numérico de esta configuración.

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveexitondisconnect-2-establecer-valor-explícito-función-de-secuencia-de-comandos"></a>
#### 2. Establecer valor explícito: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- valor=1. 0 se apaga, un valor distinto de cero se convierte en 1. Deshabilitar la verificación le impide moverse en el servidor sin una conexión.
- aplicado muestra el valor guardado, no el logro exitoso del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveexitondisconnect-3-aplicar-a-una-sección-del-script-clase-de-script"></a>
#### 3. Aplicar a una sección del script: clase de script

**Parámetros y flujo de ejecución:**

- anterior almacena la configuración inicial; NewMoveXY está limitado a 3000 ms.
- El último comando restaura la configuración después del regreso del movimiento normal.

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
        var previous = UO.moveExitOnDisconnect();
        UO.moveExitOnDisconnect(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveExitOnDisconnect(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveexitondisconnect-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-moveexitondisconnect-uomoveexitondisconnect--uomoveexitondisconnect"></a>
#### `UO.moveExitOnDisconnect()` — `UO.moveExitOnDisconnect()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a name="uo-moveexitondisconnect-uomoveexitondisconnectvalue--uomoveexitondisconnectany"></a>
#### `UO.moveExitOnDisconnect(value)` — `UO.moveExitOnDisconnect(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveheuristicmult"></a>
## UO.moveHeuristicMult


<!-- PATHFINDING-INITIAL-SETTINGS -->
### Ajustes iniciales de búsqueda de ruta

En un contexto de script nuevo, `UO.moveHeuristicMult()` vale `120` y `UO.moveTurnCost()` vale `14`. El valor establecido explícitamente por el script se conserva para sus siguientes órdenes de movimiento. El multiplicador `100` utiliza la estimación habitual con diagonales; uno mayor suele acelerar la búsqueda, pero no garantiza la ruta más corta. Un valor menor puede aumentar mucho el tiempo de cálculo. El coste de giro `0` elimina la penalización adicional por cambiar de dirección. Estos ajustes afectan a la búsqueda de ruta, no a la velocidad del personaje ni al límite `UO.LimitMove`.

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->


[Українська](UO-Topic-movement-Part-2#uomoveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uomoveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uomoveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uomoveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uomoveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uomoveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uomoveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomoveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uomoveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uomoveheuristicmult)

<a name="uo-moveheuristicmult-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? value);
```

Multiplicador heurístico de Pathfinder como porcentaje.

<a name="uo-moveheuristicmult-parámetros"></a>
### Parámetros

- `value` — Nuevo valor opcional. Se conserva el número entero >=0; antes de buscar al menos 1. El valor 100 corresponde a la estimación habitual; >100 puede preferir una búsqueda más rápida sin garantía de coste mínimo. Cuando Optimizado=false, se utiliza 1.

<a name="uo-moveheuristicmult-valor-devuelto"></a>
### Valor devuelto

int es el valor almacenado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

<a name="uo-moveheuristicmult-comportamiento"></a>
### Comportamiento

- La configuración se almacena en el estado de ejecución y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-moveheuristicmult-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-moveheuristicmult-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveheuristicmult-1-configuración-de-lectura-guión-directo"></a>
#### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos, el estado no cambia.
- value es el valor numérico de esta configuración.

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveheuristicmult-2-establecer-valor-explícito-función-de-secuencia-de-comandos"></a>
#### 2. Establecer valor explícito: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- valor=100. Se conserva el número entero >=0; antes de buscar al menos 1. El valor 100 corresponde a la estimación habitual; >100 puede preferir una búsqueda más rápida sin garantía de coste mínimo. Cuando Optimizado=false, se utiliza 1.
- aplicado muestra el valor guardado, no el logro exitoso del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveheuristicmult-3-aplicar-a-una-sección-del-script-clase-de-script"></a>
#### 3. Aplicar a una sección del script: clase de script

**Parámetros y flujo de ejecución:**

- anterior almacena la configuración inicial; NewMoveXY está limitado a 3000 ms.
- El último comando restaura la configuración después del regreso del movimiento normal.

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
        var previous = UO.moveHeuristicMult();
        UO.moveHeuristicMult(100);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveHeuristicMult(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveheuristicmult-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-moveheuristicmult-uomoveheuristicmult--uomoveheuristicmult"></a>
#### `UO.moveHeuristicMult()` — `UO.moveHeuristicMult()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a name="uo-moveheuristicmult-uomoveheuristicmultvalue--uomoveheuristicmultany"></a>
#### `UO.moveHeuristicMult(value)` — `UO.moveHeuristicMult(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uomoveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uomoveopendoor) · [English](EN-UO-Topic-movement-Part-2#uomoveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uomoveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uomoveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uomoveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uomoveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomoveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uomoveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uomoveopendoor)

<a name="uo-moveopendoor-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? value);
```

Intenta abrir puertas en el sentido de la marcha.

<a name="uo-moveopendoor-parámetros"></a>
### Parámetros

- `value` — Nuevo valor opcional. 0 se apaga, un valor distinto de cero se convierte en 1. Un openDoors explícito en NewMoveXY/MoveXYZ reemplaza este indicador durante la duración de la llamada.

<a name="uo-moveopendoor-valor-devuelto"></a>
### Valor devuelto

int es el valor almacenado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

<a name="uo-moveopendoor-comportamiento"></a>
### Comportamiento

- La configuración se almacena en el estado de ejecución y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- El valor predeterminado es 0. En 1 las celdas de la puerta se consideran transitables durante A*; se intenta abrir una puerta adyacente específica antes del paso. Si no hay ningún objeto de puerta conocido, se utiliza la consulta OpenDoor.
- Esta opción no cierra las puertas por sí sola. `UO.AutoCloseDoors(true)` activa el cierre automático durante el movimiento de esta ejecución; `UO.AutoCloseDoorDelayMs(...)` establece el retraso. Estas opciones del script son independientes de la interfaz gráfica. Una puerta bloqueada o una denegación del servidor puede impedir la ruta.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-moveopendoor-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-moveopendoor-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveopendoor-1-configuración-de-lectura-guión-directo"></a>
#### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos, el estado no cambia.
- value es el valor numérico de esta configuración.

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveopendoor-2-establecer-valor-explícito-función-de-secuencia-de-comandos"></a>
#### 2. Establecer valor explícito: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- valor=1. 0 se apaga, un valor distinto de cero se convierte en 1. Un openDoors explícito en NewMoveXY/MoveXYZ reemplaza este indicador durante la duración de la llamada.
- aplicado muestra el valor guardado, no el logro exitoso del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveopendoor-3-aplicar-a-una-sección-del-script-clase-de-script"></a>
#### 3. Aplicar a una sección del script: clase de script

**Parámetros y flujo de ejecución:**

- anterior almacena la configuración inicial; NewMoveXY está limitado a 3000 ms.
- El último comando restaura la configuración después del regreso del movimiento normal.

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
        var previous = UO.moveOpenDoor();
        UO.moveOpenDoor(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveOpenDoor(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-moveopendoor-autoclose-example"></a>
### Ejemplo: apertura y cierre automático

```csharp
UO.moveOpenDoor(1);
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
var moved = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, true, 0, 3000);
UO.Wait(500);
UO.Print("Movement result: " + Convert.ToString(moved));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveopendoor-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-moveopendoor-uomoveopendoor--uomoveopendoor"></a>
#### `UO.moveOpenDoor()` — `UO.moveOpenDoor()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a name="uo-moveopendoor-uomoveopendoorvalue--uomoveopendoorany"></a>
#### `UO.moveOpenDoor(value)` — `UO.moveOpenDoor(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughcorner"></a>
## UO.moveThroughCorner

[Українська](UO-Topic-movement-Part-2#uomovethroughcorner) · [Русский](RU-UO-Topic-movement-Part-2#uomovethroughcorner) · [English](EN-UO-Topic-movement-Part-2#uomovethroughcorner) · [Deutsch](DE-UO-Topic-movement-Part-2#uomovethroughcorner) · [Français](FR-UO-Topic-movement-Part-2#uomovethroughcorner) · [Italiano](IT-UO-Topic-movement-Part-2#uomovethroughcorner) · [Español](ES-UO-Topic-movement-Part-2#uomovethroughcorner) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomovethroughcorner) · [日本語](JA-UO-Topic-movement-Part-2#uomovethroughcorner) · [한국어](KO-UO-Topic-movement-Part-2#uomovethroughcorner)

<a name="uo-movethroughcorner-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.moveThroughCorner();
dynamic UO.moveThroughCorner(object? value);
```

Resolución de la diagonal entre celdas con una celda lateral bloqueada.

<a name="uo-movethroughcorner-parámetros"></a>
### Parámetros

- `value` — Nuevo valor opcional. 0 prohíbe, un valor distinto de cero se convierte en 1. Si ambos cuadrados laterales están bloqueados, se aplica moveBetweenTwoCorners.

<a name="uo-movethroughcorner-valor-devuelto"></a>
### Valor devuelto

int es el valor almacenado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

<a name="uo-movethroughcorner-comportamiento"></a>
### Comportamiento

- La configuración se almacena en el estado de ejecución y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-movethroughcorner-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-movethroughcorner-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.moveThroughCorner();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughcorner-1-configuración-de-lectura-guión-directo"></a>
#### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos, el estado no cambia.
- value es el valor numérico de esta configuración.

```csharp
var value = UO.moveThroughCorner();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughcorner-2-establecer-valor-explícito-función-de-secuencia-de-comandos"></a>
#### 2. Establecer valor explícito: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- valor=0. 0 prohíbe, un valor distinto de cero se convierte en 1. Si ambos cuadrados laterales están bloqueados, se aplica moveBetweenTwoCorners.
- aplicado muestra el valor guardado, no el logro exitoso del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughCorner(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughcorner-3-aplicar-a-una-sección-del-script-clase-de-script"></a>
#### 3. Aplicar a una sección del script: clase de script

**Parámetros y flujo de ejecución:**

- anterior almacena la configuración inicial; NewMoveXY está limitado a 3000 ms.
- El último comando restaura la configuración después del regreso del movimiento normal.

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
        var previous = UO.moveThroughCorner();
        UO.moveThroughCorner(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughCorner(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movethroughcorner-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-movethroughcorner-uomovethroughcorner--uomovethroughcorner"></a>
#### `UO.moveThroughCorner()` — `UO.moveThroughCorner()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<a name="uo-movethroughcorner-uomovethroughcornervalue--uomovethroughcornerany"></a>
#### `UO.moveThroughCorner(value)` — `UO.moveThroughCorner(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughnpc"></a>
## UO.moveThroughNPC

[Українська](UO-Topic-movement-Part-2#uomovethroughnpc) · [Русский](RU-UO-Topic-movement-Part-2#uomovethroughnpc) · [English](EN-UO-Topic-movement-Part-2#uomovethroughnpc) · [Deutsch](DE-UO-Topic-movement-Part-2#uomovethroughnpc) · [Français](FR-UO-Topic-movement-Part-2#uomovethroughnpc) · [Italiano](IT-UO-Topic-movement-Part-2#uomovethroughnpc) · [Español](ES-UO-Topic-movement-Part-2#uomovethroughnpc) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomovethroughnpc) · [日本語](JA-UO-Topic-movement-Part-2#uomovethroughnpc) · [한국어](KO-UO-Topic-movement-Part-2#uomovethroughnpc)

<a name="uo-movethroughnpc-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? value);
```

Permitir intentos de atravesar personajes.

<a name="uo-movethroughnpc-parámetros"></a>
### Parámetros

- Umbral numérico de resistencia: se permite intentar pasar por un personaje cuando Stamina actual >= umbral. Valor inicial 1000; 0 permite intentarlo con cualquier resistencia. El servidor puede rechazar el movimiento.

<a name="uo-movethroughnpc-valor-devuelto"></a>
### Valor devuelto

int es el valor almacenado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

<a name="uo-movethroughnpc-comportamiento"></a>
### Comportamiento

- La configuración se almacena en el estado de ejecución y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- Umbral numérico de resistencia: se permite intentar pasar por un personaje cuando Stamina actual >= umbral. Valor inicial 1000; 0 permite intentarlo con cualquier resistencia. El servidor puede rechazar el movimiento.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-movethroughnpc-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-movethroughnpc-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.moveThroughNPC();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughnpc-1-configuración-de-lectura-guión-directo"></a>
#### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos, el estado no cambia.
- value es el valor numérico de esta configuración.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughnpc-2-establecer-valor-explícito-función-de-secuencia-de-comandos"></a>
#### 2. Establecer valor explícito: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- valor=0. Entero >=0, negativo se convierte en 0; positivo permite el intento. Un avoidMobiles explícito especifica la restricción inversa para una sola llamada.
- aplicado muestra el valor guardado, no el logro exitoso del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughnpc-3-aplicar-a-una-sección-del-script-clase-de-script"></a>
#### 3. Aplicar a una sección del script: clase de script

**Parámetros y flujo de ejecución:**

- anterior almacena la configuración inicial; NewMoveXY está limitado a 3000 ms.
- El último comando restaura la configuración después del regreso del movimiento normal.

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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movethroughnpc-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-movethroughnpc-uomovethroughnpc--uomovethroughnpc"></a>
#### `UO.moveThroughNPC()` — `UO.moveThroughNPC()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-28).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<a name="uo-movethroughnpc-uomovethroughnpcvalue--uomovethroughnpcany"></a>
#### `UO.moveThroughNPC(value)` — `UO.moveThroughNPC(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-28).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveturncost"></a>
## UO.moveTurnCost

[Українська](UO-Topic-movement-Part-2#uomoveturncost) · [Русский](RU-UO-Topic-movement-Part-2#uomoveturncost) · [English](EN-UO-Topic-movement-Part-2#uomoveturncost) · [Deutsch](DE-UO-Topic-movement-Part-2#uomoveturncost) · [Français](FR-UO-Topic-movement-Part-2#uomoveturncost) · [Italiano](IT-UO-Topic-movement-Part-2#uomoveturncost) · [Español](ES-UO-Topic-movement-Part-2#uomoveturncost) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomoveturncost) · [日本語](JA-UO-Topic-movement-Part-2#uomoveturncost) · [한국어](KO-UO-Topic-movement-Part-2#uomoveturncost)

<a name="uo-moveturncost-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? value);
```

Costo adicional de cambiar de dirección al encontrar un camino.

<a name="uo-moveturncost-parámetros"></a>
### Parámetros

- `value` — Nuevo valor opcional. Entero >=0, el negativo se convierte en 0. Este es el peso de la ruta, no milisegundos: un paso recto cuesta 10, uno diagonal 14, y esto es una suma por turno.

<a name="uo-moveturncost-valor-devuelto"></a>
### Valor devuelto

int es el valor almacenado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

<a name="uo-moveturncost-comportamiento"></a>
### Comportamiento

- La configuración se almacena en el estado de ejecución y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="uo-moveturncost-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-moveturncost-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.moveTurnCost();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveturncost-1-configuración-de-lectura-guión-directo"></a>
#### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos, el estado no cambia.
- value es el valor numérico de esta configuración.

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveturncost-2-establecer-valor-explícito-función-de-secuencia-de-comandos"></a>
#### 2. Establecer valor explícito: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- valor=14. Entero >=0, el negativo se convierte en 0. Este es el peso de la ruta, no milisegundos: un paso recto cuesta 10, uno diagonal 14, y esto es una suma por turno.
- aplicado muestra el valor guardado, no el logro exitoso del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveturncost-3-aplicar-a-una-sección-del-script-clase-de-script"></a>
#### 3. Aplicar a una sección del script: clase de script

**Parámetros y flujo de ejecución:**

- anterior almacena la configuración inicial; NewMoveXY está limitado a 3000 ms.
- El último comando restaura la configuración después del regreso del movimiento normal.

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
        var previous = UO.moveTurnCost();
        UO.moveTurnCost(14);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveTurnCost(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveturncost-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-moveturncost-uomoveturncost--uomoveturncost"></a>
#### `UO.moveTurnCost()` — `UO.moveTurnCost()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-27).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a name="uo-moveturncost-uomoveturncostvalue--uomoveturncostany"></a>
#### `UO.moveTurnCost(value)` — `UO.moveTurnCost(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-27).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](ES-API-UO-LimitMove) — Límite de distancia de movimiento. UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
