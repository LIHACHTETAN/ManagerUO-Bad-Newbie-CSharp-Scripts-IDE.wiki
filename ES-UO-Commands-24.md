# Comandos UO 24

<a name="entry-api-uo-stepq"></a>

<a name="entry-api-uo-stepq-uostepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="entry-api-uo-stepq-uo-stepq-firmas-de-c"></a>
<a name="entry-api-uo-stepq-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.StepQ(object? direction, object? run);
int UO.StepQ(object? direction, object? run, object? timeout);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue, object? waitForAck);
```

Solicita un paso en la cola; el formulario adicional podrá esperar a que la cola quede libre y confirmada.

<a name="entry-api-uo-stepq-uo-stepq-parámetros"></a>
<a name="entry-api-uo-stepq-parámetros"></a>
### Parámetros

- `direction` — Dirección 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=O, 7=NW. La implementación aplica un bit a bit &7; utilice 0..7 para mayor claridad.
- `run` - true/1 - ejecutar solicitud, false/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.
- `timeout`: tiempo de espera de cola opcional en ms. 0/negativo no espera su liberación; con waitForAck=true y tiempo de espera=0 se espera confirmación antes de 10000 ms. Si el valor es positivo, la espera de confirmación recibe un período separado de la misma duración.
- `queue`: indicador opcional, predeterminado true. false transmite forcePacket al solicitar un paso; no anula las restricciones del servidor ni borra la cola acumulada.
- `waitForAck` - false/ausente: devuelve el resultado de la declaración inmediatamente. true — para el paso enviado, espere la confirmación/rechazo.

<a name="entry-api-uo-stepq-uo-stepq-valor-devuelto"></a>
<a name="entry-api-uo-stepq-valor-devuelto"></a>
### Valor devuelto

int sin waitForAck: 0..255 — secuencia de la solicitud enviada, incluido el 0 válido; 256 - solo girar; -2 — obstáculo para el cliente; -1 - fallo general/cola llena/apagado/resistencia. Con waitForAck=true: 7 - confirmación, 5 - fallo del servidor, 4 - tiempo de espera; -1/-2/256 conserva el significado anterior. El número 7 en el formulario sin esperar es una secuencia, no una confirmación. Verificar códigos numéricos específicos; si (resultado) para int en C# no es válido.

<a name="entry-api-uo-stepq-uo-stepq-comportamiento"></a>
<a name="entry-api-uo-stepq-comportamiento"></a>
### Comportamiento

- Un equipo puede rotar al personaje primero; Esto no significa necesariamente pasar al siguiente cuadrado.
- Se tienen en cuenta moveCheckStamina, moveExitOnDisconnect y moveOpenDoor. La prohibición del servidor y la prohibición local son diferentes.
- No repita el comando en bucle sin analizar el resultado y UO.Wait: La cola de movimiento y la velocidad del servidor están limitadas.
- Sin esperar, el comando no confirma el cambio de posición. LastStepQUsedDoor indica un intento de abrir la puerta, no el resultado del paso.
- QueueStep en la transmisión del juego verifica el jugador, la conexión, la dirección, la cola, el tempo y el tráfico local. Antes de Player.Walk, cada llamada registra por separado las generaciones Confirmar/Denegar de su secuencia y Walker; luego devuelve el resultado junto con esta instantánea. Step y pendiente StepControlled verifican solo este par almacenado, no los campos comunes de la siguiente solicitud; el jugador sustituto/Walker finaliza la espera con una negativa general. La confirmación de otro comando regular no confirma este paso. La rotación sin movimiento sigue siendo un caso aparte.

<a name="entry-api-uo-stepq-uo-stepq-scripts-independientes-de-c"></a>
<a name="entry-api-uo-stepq-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-stepq-uo-stepq-ejemplo-sencillo"></a>
<a name="entry-api-uo-stepq-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="entry-api-uo-stepq-uo-stepq-1-obtener-secuencia-sin-esperar---guión-directo"></a>
<a name="entry-api-uo-stepq-1-obtener-secuencia-sin-esperar---guión-directo"></a>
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

<a name="entry-api-uo-stepq-uo-stepq-2-espere-confirmación---función-de-script"></a>
<a name="entry-api-uo-stepq-2-espere-confirmación---función-de-script"></a>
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

<a name="entry-api-uo-stepq-uo-stepq-3-procese-por-separado-el-muro-local---clase-de-script"></a>
<a name="entry-api-uo-stepq-3-procese-por-separado-el-muro-local---clase-de-script"></a>
#### 3. Procese por separado el muro local - clase de script

**Parámetros y flujo de ejecución:**

- dirección=6 — W, correr=false; timeout=0 no espera en la fila; cola=false solicita forcePacket, waitForAck=false.
- ForcePacket no da derecho a atravesar el muro. Para -2, calcule una ruta diferente en lugar de enviar a la misma celda nuevamente.

<a name="entry-api-uo-stepq-uo-stepq-velocidad-de-conducción-estándar"></a>
<a name="entry-api-uo-stepq-velocidad-de-conducción-estándar"></a>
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
<a name="entry-api-uo-stepq-uo-stepq-implementación-del-comando"></a>
<a name="entry-api-uo-stepq-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run--uostepqanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run--uostepqanyany"></a>
#### `UO.StepQ(direction, run)` — `UO.StepQ(Any,Any)`

**Parámetros:** `direction` (Any), `run` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ES-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ES-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
#### `UO.StepQ(direction, run, timeout)` — `UO.StepQ(Any,Any,Any)`

**Parámetros:** `direction` (Any), `run` (Any), `timeout` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ES-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ES-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue)` — `UO.StepQ(Any,Any,Any,Any)`

**Parámetros:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ES-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ES-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue, waitForAck)` — `UO.StepQ(Any,Any,Any,Any,Any)`

**Parámetros:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any), `waitForAck` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ES-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ES-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-stepq-uo-movebetweentwocorners"></a>


<a name="entry-api-uo-stopallscripts"></a>

[Українська](UO-Commands-29#entry-api-uo-stopallscripts) · [Русский](RU-UO-Commands-29#entry-api-uo-stopallscripts) · [English](EN-UO-Commands-22#entry-api-uo-stopallscripts) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopallscripts) · [Français](FR-UO-Commands-24#entry-api-uo-stopallscripts) · [Italiano](IT-UO-Commands-23#entry-api-uo-stopallscripts) · [Español](ES-UO-Commands-24#entry-api-uo-stopallscripts) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopallscripts) · [日本語](JA-UO-Commands-26#entry-api-uo-stopallscripts) · [한국어](KO-UO-Commands-24#entry-api-uo-stopallscripts)

<a name="entry-api-uo-stopallscripts-uostopallscripts"></a>
## UO.StopAllScripts

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-stopallscripts-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-stopallscripts-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. No compares la llamada con true/1. Verifique la condición leyendo por separado GetScriptState; el resultado de dicha lectura es 0 (sin inicio), 1 (en funcionamiento), 2 (pausa).

<a name="entry-api-uo-stopallscripts-comportamiento"></a>
### Comportamiento

- Funciona sólo con ejecuciones de la sesión actual. Una pestaña abierta sin ejecución no es un inicio activo. La detención no elimina el archivo original ni desconecta la conexión al servidor.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.
- No hay argumentos. Se cancelan los procedimientos en ejecución y suspendidos, las consultas pendientes y la cola de repetición. El script de llamada también recibe una cancelación: no coloque el guardado/informe requerido después de este comando. Otros perfiles y procesos no se ven afectados.

<a name="entry-api-uo-stopallscripts-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-stopallscripts-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.StopAllScripts");
UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-1-parada-general-incondicional---guión-directo"></a>
#### 1. Parada general incondicional - guión directo

**Parámetros y flujo de ejecución:**

- El comando tiene paréntesis vacíos. Realice el guardado deseado antes de llamar. El propio controlador también se detendrá.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

```csharp
UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-2-detenerse-al-morir-el-personaje---función-de-script"></a>
#### 2. Detenerse al morir el personaje - función de script

**Parámetros y flujo de ejecución:**

- Connected controla la entrada al mundo, Dead controla la muerte. StopAllScripts se llama solo cuando se cumplen ambas condiciones; el ejemplo los comprueba una vez.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        if (Truth(UO.Dead()))
        {
            UO.StopAllScripts();
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopallscripts-3-parada-general-después-de-cinco-segundos---clase-de-guión"></a>
#### 3. Parada general después de cinco segundos - clase de guión

**Parámetros y flujo de ejecución:**

- 5000 son los milisegundos en UO.Wait, no el parámetro StopAllScripts. La pausa manual o automática del controlador puede retrasar la ejecución; Este no es un cronómetro independiente.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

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
        var delayMs = 5000;
        UO.Wait(delayMs);
        UO.StopAllScripts();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopallscripts-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-stopallscripts-uostopallscripts--uostopallscripts"></a>
#### `UO.StopAllScripts()` — `UO.StopAllScripts()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-80a311c6a670e078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`](ES-Runtime-Helpers-2#helper-26c16927859ea765): `bridge.StopAllScripts()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "stopallscripts": bridge.StopAllScripts(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stopboat"></a>

[Українська](UO-Commands-29#entry-api-uo-stopboat) · [Русский](RU-UO-Commands-29#entry-api-uo-stopboat) · [English](EN-UO-Commands-22#entry-api-uo-stopboat) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopboat) · [Français](FR-UO-Commands-24#entry-api-uo-stopboat) · [Italiano](IT-UO-Commands-23#entry-api-uo-stopboat) · [Español](ES-UO-Commands-24#entry-api-uo-stopboat) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopboat) · [日本語](JA-UO-Commands-26#entry-api-uo-stopboat) · [한국어](KO-UO-Commands-24#entry-api-uo-stopboat)

<a name="entry-api-uo-stopboat-uostopboat"></a>
## UO.StopBoat

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-stopboat-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.StopBoat();
```

Solicita al barco que deje de moverse.

<a name="entry-api-uo-stopboat-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-stopboat-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-stopboat-comportamiento"></a>
### Comportamiento

- StopBoat llama a BoatMovingManager.MoveRequest con Player.Direction (o Norte sin Player) y velocidad=0. La solicitud no devuelve la posición del servidor del barco.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

<a name="entry-api-uo-stopboat-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-stopboat-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="entry-api-uo-stopboat-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita al barco que deje de moverse.

```csharp
UO.StopBoat();
```

<a name="entry-api-uo-stopboat-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- StopBoat llama a BoatMovingManager.MoveRequest con Player.Direction (o Norte sin Player) y velocidad=0. La solicitud no devuelve la posición del servidor del barco.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopboat-3-función-auxiliar-completa-clase-de-script"></a>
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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopboat-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-stopboat-uostopboat--uostopboat"></a>
#### `UO.StopBoat()` — `UO.StopBoat()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-e460f47bf939d01c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](ES-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stopscript"></a>

[Українська](UO-Commands-29#entry-api-uo-stopscript) · [Русский](RU-UO-Commands-29#entry-api-uo-stopscript) · [English](EN-UO-Commands-22#entry-api-uo-stopscript) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopscript) · [Français](FR-UO-Commands-24#entry-api-uo-stopscript) · [Italiano](IT-UO-Commands-24#entry-api-uo-stopscript) · [Español](ES-UO-Commands-24#entry-api-uo-stopscript) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopscript) · [日本語](JA-UO-Commands-26#entry-api-uo-stopscript) · [한국어](KO-UO-Commands-24#entry-api-uo-stopscript)

<a name="entry-api-uo-stopscript-uostopscript"></a>
## UO.StopScript

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-stopscript-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.StopScript(object? scriptIndex);
```

Solicita la cancelación de un lanzamiento activo, incluido uno que está en pausa. Utilícelo cuando sea necesario completar esta ejecución en lugar de continuar más tarde.

<a name="entry-api-uo-stopscript-parámetros"></a>
### Parámetros

- `scriptIndex` - Obligatorio ScriptIndex - índice de lanzamiento actual: 0 significa el primero, luego 1, 2... Consíguelo a través de GetScriptsList; no es serial, el nombre del archivo y no el resultado StartScript. Un índice negativo/faltante no cambia nada.

<a name="entry-api-uo-stopscript-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. No compares la llamada con true/1. Verifique la condición leyendo por separado GetScriptState; el resultado de dicha lectura es 0 (sin inicio), 1 (en funcionamiento), 2 (pausa).

<a name="entry-api-uo-stopscript-comportamiento"></a>
### Comportamiento

- Funciona sólo con ejecuciones de la sesión actual. Una pestaña abierta sin ejecución no es un inicio activo. La detención no elimina el archivo original ni desconecta la conexión al servidor.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.
- La cancelación es cooperativa: espera una pausa y el motor la controla; Las acciones ya enviadas al servidor no se cancelan. Un lanzamiento cancelado se elimina inmediatamente de la lista activa, aunque es posible que la liberación de recursos continúe. No verifique la finalización con el índice anterior: es posible que ya haya otra ejecución debajo de él.

<a name="entry-api-uo-stopscript-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-stopscript-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.StopScript(index); break; }
```

<a name="entry-api-uo-stopscript-1-detener-un-procedimiento---guión-directo"></a>
#### 1. Detener un procedimiento - guión directo

**Parámetros y flujo de ejecución:**

- MineOre — nombre de lanzamiento. -1 no se transfiere a StopScript. Después de detenerse, el índice guardado ya no se utiliza.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.StopScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-2-detener-un-inicio-en-pausa-función-de-script"></a>
#### 2. Detener un inicio en pausa: función de script

**Parámetros y flujo de ejecución:**

- El código 2 selecciona una ejecución en pausa. StopScript lo finaliza en lugar de reanudarlo; otras tareas continúan.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            UO.StopScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-3-dejar-de-ejecutar-desde-un-archivo-específico---clase-de-script"></a>
#### 3. Dejar de ejecutar desde un archivo específico - clase de script

**Parámetros y flujo de ejecución:**

- La ruta absoluta selecciona la primera ejecución activa del archivo. Esto no es eliminar un archivo ni detener todos los procedimientos de ese archivo.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.StopScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopscript-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-stopscript-uostopscriptscriptindex--uostopscriptany"></a>
#### `UO.StopScript(scriptIndex)` — `UO.StopScript(Any)`

**Parámetros:** `scriptIndex` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-dda0275558da7740).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](ES-Runtime-Helpers-0#helper-0f2495420db3eec3): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-strength"></a>

[Українська](UO-Commands-29#entry-api-uo-strength) · [Русский](RU-UO-Commands-29#entry-api-uo-strength) · [English](EN-UO-Commands-22#entry-api-uo-strength) · [Deutsch](DE-UO-Commands-24#entry-api-uo-strength) · [Français](FR-UO-Commands-24#entry-api-uo-strength) · [Italiano](IT-UO-Commands-24#entry-api-uo-strength) · [Español](ES-UO-Commands-24#entry-api-uo-strength) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-strength) · [日本語](JA-UO-Commands-26#entry-api-uo-strength) · [한국어](KO-UO-Commands-24#entry-api-uo-strength)

<a name="entry-api-uo-strength-uostrength"></a>
## UO.Strength

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-strength-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Strength();
```

Lee la potencia actual (Strength, Str) del personaje.

<a name="entry-api-uo-strength-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-strength-valor-devuelto"></a>
### Valor devuelto

int — puntos de estadísticas actuales, 0...65535 en el modelo del cliente; no porcentaje, ID, habilidad, modo de bloqueo o bool. 0 también significa carácter faltante/eliminado u objeto inaccesible. Compare con el requisito numérico, no == true. Este no es un límite de estadísticas ni un valor base garantizado sin modificadores.

<a name="entry-api-uo-strength-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- Lee Player.Strength si Player existe y no ha sido destruido; en caso contrario 0. Un personaje muerto presente no es un objeto eliminado. La estadística no se calcula a partir de HP, maná o resistencia.
- GetStr/GetInt/GetDex acepta ObjID. Los datos de PlayerMobile solo están disponibles para self; para otro serial - 0, incluso para mobile cargado. Las características de otra persona no se sustituyen ni se adivinan.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-strength-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-strength-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Strength();
UO.Print("Strength: " + Convert.ToString(result));
```

<a name="entry-api-uo-strength-1-leer-y-mostrar-puntos-guión-directo"></a>
#### 1. Leer y mostrar puntos: guión directo

**Parámetros y flujo de ejecución:**

- el valor almacena el resultado numérico; Convertir.ToString simplemente lo formatea para la revista. No hay argumentos ni acciones de personajes.

```csharp
var value = UO.Strength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-strength-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- antes y después separados 1000 ms; UO.Wait agregado al ejemplo. cambio=después-antes puede ser positivo, cero o negativo. Por sí solo, no distingue entre todas las actualizaciones intermedias y la salida del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Strength();
    await Delay(1000);
    var after = UO.Strength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-strength-3-función-de-validación-de-requisitos-completa-clase-de-secuencia-de-comandos"></a>
#### 3. Función de validación de requisitos completa: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- mínimo=80 es un ejemplo de requisito, no de límite de clientes. AttributeAtLeast(mínimo) rechaza el carácter faltante, lee la característica una vez y devuelve bool: true o false si >= mínimo. El significado lógico lo da la comparación, no la característica en sí.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Strength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-strength-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-strength-uostrength--uostrength"></a>
#### `UO.Strength()` — `UO.Strength()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Strength]`](ES-Runtime-Helpers-6#helper-6d2d251fa027ae36).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-subexists"></a>

[Українська](UO-Commands-29#entry-api-uo-subexists) · [Русский](RU-UO-Commands-29#entry-api-uo-subexists) · [English](EN-UO-Commands-22#entry-api-uo-subexists) · [Deutsch](DE-UO-Commands-24#entry-api-uo-subexists) · [Français](FR-UO-Commands-24#entry-api-uo-subexists) · [Italiano](IT-UO-Commands-24#entry-api-uo-subexists) · [Español](ES-UO-Commands-24#entry-api-uo-subexists) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-subexists) · [日本語](JA-UO-Commands-26#entry-api-uo-subexists) · [한국어](KO-UO-Commands-25#entry-api-uo-subexists)

<a name="entry-api-uo-subexists-uosubexists"></a>
## UO.SubExists

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-subexists-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.SubExists(object? subrutineName);
```

Comprueba si el delegado C# con el nombre especificado está registrado con la ejecución actual. Este es un registro de funciones de devolución de llamada para una sesión determinada, sin buscar automáticamente métodos arbitrarios mediante la reflexión; Las entradas de archivos cargadas explícitamente también son accesibles mediante clave.

<a name="entry-api-uo-subexists-parámetros"></a>
### Parámetros

- `subrutineName` es el nombre de cadena dado por RegisterRoutine. Se eliminan los espacios en blanco alrededor de los bordes; Las búsquedas de nombres registrados no distinguen entre mayúsculas y minúsculas.

<a name="entry-api-uo-subexists-valor-devuelto"></a>
### Valor devuelto

int: 1 - se cumple la condición, 0 - no se cumple. Guarde el resultado de una llamada si varias comprobaciones lo necesitan.

<a name="entry-api-uo-subexists-comportamiento"></a>
### Comportamiento

- El registro y las tareas pertenecen a la misma ejecución. Otro personaje, perfil o ejecución posterior tiene su propio registro.
- RegisterRoutine acepta `Action`, `Func<Task>` o un delegado con una serie de argumentos de cadena para Exec. Eliminar el registro no ejecuta el código e impide realizar más búsquedas del nombre.
- El script principal debe permanecer activo mientras se necesitan sus ayudantes: una vez finalizado, las tareas se cancelan y se liberan los registros y suscripciones.
- FunRunning no es un índice de administrador. GetScriptsList y GetScriptState describen lanzamientos de archivos independientes; la devolución de llamada local no recibe un índice separado.
- El error de devolución de llamada se pasa al script principal en la siguiente verificación. Los bucles WaitAsync, UO.Wait y C# instrumentados admiten pausa, cancelación y procesamiento de cola de eventos.

<a name="entry-api-uo-subexists-archivos-c-cargados"></a>
### Archivos C# cargados

Además de los delegados locales, el administrador actual admite entradas C# cargadas explícitamente con una clave como Child.csx::Main. SubExists y FunRunning aceptan dicha clave; CallSub ejecuta el archivo sin Args y Exec("exec Child.csx::Main 'north gate' 42") pasa Args. La clave con espacios está entre comillas dentro de Exec. Se acepta un nombre corto único, un nombre ambiguo no selecciona un archivo aleatorio. El registro local tiene prioridad. El lanzamiento de un archivo obtiene su propio contexto y duración en el mundo/administrador actual; Los delegados locales pertenecen a la ejecución que los registró.

<a name="entry-api-uo-subexists-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-subexists-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello"));
UO.Print("Registered flag: " + UO.SubExists("Hello"));
```

<a name="entry-api-uo-subexists-1-ejecute-el-procedimiento-opcional-disponible-script-directo"></a>
#### 1. Ejecute el procedimiento opcional disponible: script directo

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

<a name="entry-api-uo-subexists-2-seleccionar-controlador-de-reserva---función-de-script"></a>
#### 2. Seleccionar controlador de reserva - función de script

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

<a name="entry-api-uo-subexists-3-verifique-ambas-definiciones-antes-de-ejecutar---clase-de-script"></a>
#### 3. Verifique ambas definiciones antes de ejecutar - clase de script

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-subexists-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-subexists-uosubexistssubrutinename--uosubexistsstring"></a>
#### `UO.SubExists(subrutineName)` — `UO.SubExists(String)`

**Parámetros:** `subrutineName` (String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ES-Runtime-Helpers-A#helper-ab1077c24570fa16).
- [`InjectionScript.Runtime.InjectionApiUO.SubExists`](ES-Runtime-Helpers-9#helper-9b79b7dc9c0bb1f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`](ES-Runtime-Helpers-2#helper-2b08de49206f3314): `bridge.SubExists(subrutineName)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "SubExists":
                string requested = Convert.ToString(arguments[0]) ?? "";
                result = Exists(requested) || events is ICSharpScriptHost known && known.HasCSharpScript(requested) ? 1 : 0;
                return true;
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SubExists(string subrutineName) => bridge.SubExists(subrutineName) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-target"></a>

[Українська](UO-Commands-29#entry-api-uo-target) · [Русский](RU-UO-Commands-29#entry-api-uo-target) · [English](EN-UO-Commands-22#entry-api-uo-target) · [Deutsch](DE-UO-Commands-24#entry-api-uo-target) · [Français](FR-UO-Commands-24#entry-api-uo-target) · [Italiano](IT-UO-Commands-24#entry-api-uo-target) · [Español](ES-UO-Commands-24#entry-api-uo-target) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-target) · [日本語](JA-UO-Commands-26#entry-api-uo-target) · [한국어](KO-UO-Commands-25#entry-api-uo-target)

<a name="entry-api-uo-target-uotarget"></a>
## UO.Target

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-target-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Target();
void UO.Target(object? @object);
void UO.Target(object? targetKey, object? target);
void UO.Target(object? targetKey, object? target, object? targetType, object? @type, object? x, object? y, object? z);
```

Cancela/establece el objetivo esperado o envía un paquete de destino explícito.

<a name="entry-api-uo-target-parámetros"></a>
### Parámetros

- `object`: un argumento: serial/alias se coloca a través de WaitTargetObject. Sin argumentos - CancelTarget.
- `targetKey`: en las formas 2/7 de los argumentos int de la consulta de destino ID, generalmente UO.TargetID(). Se pasa directamente al paquete y no es una pulsación de tecla.
- `target` — Formulario 2: serial/alias o "lasttile". Forma 7: objeto serial; "ground" deja serial=0.
- `targetType` - 7 solo formulario: destino de tipo de protocolo, generalmente objeto 0, mosaico 1. Reducible a byte.
- `type` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.
- `x` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.
- `y` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.
- `z` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.

<a name="entry-api-uo-target-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-target-comportamiento"></a>
### Comportamiento

- Los formularios sin ningún argumento van junto con ExecuteLegacyManualAlias y controlan la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.
- En la forma 2, "lasttile" toma el graphic/X/Y/Z del mosaico de destino almacenado; su ausencia muestra un mensaje. Un alias de objeto desconocido también muestra un mensaje. El formulario 7 con targetType=0 intenta resolver serial; otros tipos dejan serial=0.
- Bridge.Target no comprueba el cursor activo/coincidencia targetKey; pase el ID actual. No utilice la llave antigua de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.
- Las formas explícitas de los argumentos 2/7 envían el paquete directamente: el serial negativo se convierte en 0, targetKey se convierte en uint; esta rama no borra el cursor/cola local ni actualiza TicksTarget. TargetToObject/TargetToTile utilizan una ruta diferente para la vista activa del cliente.

<a name="entry-api-uo-target-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-target-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Target");
UO.Target();
```

<a name="entry-api-uo-target-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cancela/establece el objetivo esperado o envía un paquete de destino explícito.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

<a name="entry-api-uo-target-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Los formularios sin ningún argumento van junto con ExecuteLegacyManualAlias y controlan la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-target-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge.Target no comprueba el cursor activo/coincidencia targetKey; pase el ID actual. No utilice la llave antigua de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-target-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-target-uotarget--uotarget"></a>
#### `UO.Target()` — `UO.Target()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](ES-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="entry-api-uo-target-uotargetobject--uotargetany"></a>
#### `UO.Target(object)` — `UO.Target(Any)`

**Parámetros:** `object` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](ES-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="entry-api-uo-target-uotargettargetkey-target--uotargetanyany"></a>
#### `UO.Target(targetKey, target)` — `UO.Target(Any,Any)`

**Parámetros:** `targetKey` (Any), `target` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](ES-Runtime-Helpers-B#helper-b83d8e306a5bf074).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](ES-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](ES-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Target: lasttile is unavailable")`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out int serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Target(InjectionValue targetKey, InjectionValue target)

        {

            int key = NumberConversions.ToInt(targetKey);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;



            if (selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

            {

                int[] tile = bridge.LastTile() ?? Array.Empty<int>();

                if (tile.Length >= 4)

                    bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3]);

                else

                    SystemMessage("UO.Target: lasttile is unavailable");

                return;

            }



            if (TryGetObject(target, out int serial))

                bridge.Target(key, serial, 0, 0, 0, 0, 0);

            else

                SystemMessage($"UO.Target: invalid target '{selector}'");

        }
```

<a name="entry-api-uo-target-uotargettargetkey-target-targettype-type-x-y-z--uotargetanyanyanyanyanyanyany"></a>
#### `UO.Target(targetKey, target, targetType, type, x, y, z)` — `UO.Target(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `targetKey` (Any), `target` (Any), `targetType` (Any), `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](ES-Runtime-Helpers-0#helper-0b33b8a261f4e332).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](ES-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Target

        (

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )

        {

            int targetTypeValue = NumberConversions.ToInt(targetType);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;

            int serial = 0;



            if (targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase))

                TryGetObject(target, out serial);



            bridge.Target

            (

                NumberConversions.ToInt(targetKey),

                serial,

                targetTypeValue,

                ResolveType(type),

                NumberConversions.ToInt(x),

                NumberConversions.ToInt(y),

                NumberConversions.ToInt(z)

            );

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targetbyresource"></a>

[Українська](UO-Commands-29#entry-api-uo-targetbyresource) · [Русский](RU-UO-Commands-29#entry-api-uo-targetbyresource) · [English](EN-UO-Commands-22#entry-api-uo-targetbyresource) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetbyresource) · [Français](FR-UO-Commands-25#entry-api-uo-targetbyresource) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetbyresource) · [Español](ES-UO-Commands-24#entry-api-uo-targetbyresource) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetbyresource) · [日本語](JA-UO-Commands-26#entry-api-uo-targetbyresource) · [한국어](KO-UO-Commands-25#entry-api-uo-targetbyresource)

<a name="entry-api-uo-targetbyresource-uotargetbyresource"></a>
## UO.TargetByResource

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-targetbyresource-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.TargetByResource(object? objID, object? resource);
```

Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

<a name="entry-api-uo-targetbyresource-parámetros"></a>
### Parámetros

- `objID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `resource` — Gráfico/type elemento a buscar, ResolveType permitido; este no es el número de campo de recurso de Pascal API.

<a name="entry-api-uo-targetbyresource-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-targetbyresource-comportamiento"></a>
### Comportamiento

- En esta implementación, FindType(ResolveType(Recurso), -1, 0, -1, true) busca un elemento. Si se encuentra! = 0, primero puente.WaitTargetObject(ObjID), luego puente.UseObject(encontrado).
- No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete de destino de recursos separado; alcance=0 selecciona elementos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se pasa al puente, pero esta rama de alcance0 usa RootContainer.

<a name="entry-api-uo-targetbyresource-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-targetbyresource-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TargetByResource");
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

```csharp
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- En esta implementación, FindType(ResolveType(Recurso), -1, 0, -1, true) busca un elemento. Si se encuentra! = 0, primero puente.WaitTargetObject(ObjID), luego puente.UseObject(encontrado).

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetbyresource-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete de destino de recursos separado; alcance=0 selecciona elementos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se pasa al puente, pero esta rama de alcance0 usa RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetbyresource-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-targetbyresource-uotargetbyresourceobjid-resource--uotargetbyresourceanyany"></a>
#### `UO.TargetByResource(objID, resource)` — `UO.TargetByResource(Any,Any)`

**Parámetros:** `objID` (Any), `resource` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b581b36419b1652e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targetbyresource":

                {

                    int found = bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true);

                    if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); }

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targetid"></a>

[Українська](UO-Commands-29#entry-api-uo-targetid) · [Русский](RU-UO-Commands-29#entry-api-uo-targetid) · [English](EN-UO-Commands-22#entry-api-uo-targetid) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetid) · [Français](FR-UO-Commands-25#entry-api-uo-targetid) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetid) · [Español](ES-UO-Commands-24#entry-api-uo-targetid) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetid) · [日本語](JA-UO-Commands-26#entry-api-uo-targetid) · [한국어](KO-UO-Commands-25#entry-api-uo-targetid)

<a name="entry-api-uo-targetid-uotargetid"></a>
## UO.TargetID

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-targetid-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.TargetID();
```

Lee el ID del cursor de destino actual.

<a name="entry-api-uo-targetid-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-targetid-valor-devuelto"></a>
### Valor devuelto

int - 32 bit ID del cursor, no serial del último objeto. Si no hay cursor, se devuelve 0. Si se establece el bit más significativo, int es negativo; Int2Hex guarda sus bits. Real cursorID=0 y el alcance local también pueden dar 0: marque TargetPresent para ver si hay actividad. En este cliente, no se utiliza la sustitución especial no nula para el nulo ID.

<a name="entry-api-uo-targetid-comportamiento"></a>
### Comportamiento

- LastTarget/GetSerial("lasttarget") se refiere al objeto seleccionado, TargetID se refiere a la solicitud de destino. Estos valores no se pueden reemplazar entre sí.

<a name="entry-api-uo-targetid-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-targetid-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.TargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-targetid-1-imprimir-id-del-cursor-activo---script-directo"></a>
#### 1. Imprimir ID del cursor activo - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Int2Hex le permite ver todos los bits de ID, incluido el bit más significativo.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetid-2-distinguir-entre-dos-tipos-id---función-de-script"></a>
#### 2. Distinguir entre dos tipos ID - función de script

**Parámetros y flujo de ejecución:**

- cursor - ID de la vista, object - serial del objeto.
- En TargetToObject, se pasa object, no el cursor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

<a name="entry-api-uo-targetid-3-verificar-después-de-esperar-clase-de-secuencia-de-comandos"></a>
#### 3. Verificar después de esperar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 1000: tiempo de espera en milisegundos.
- El signo de ocurrencia es el resultado WaitForTarget; Para ello no se comprueba el signo del cursor.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetid-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-targetid-uotargetid--uotargetid"></a>
#### `UO.TargetID()` — `UO.TargetID()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-6111d2cfd43a168b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](ES-Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targettoxyz"></a>

[Українська](UO-Commands-29#entry-api-uo-targettoxyz) · [Русский](RU-UO-Commands-29#entry-api-uo-targettoxyz) · [English](EN-UO-Commands-23#entry-api-uo-targettoxyz) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targettoxyz) · [Français](FR-UO-Commands-25#entry-api-uo-targettoxyz) · [Italiano](IT-UO-Commands-24#entry-api-uo-targettoxyz) · [Español](ES-UO-Commands-24#entry-api-uo-targettoxyz) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targettoxyz) · [日本語](JA-UO-Commands-26#entry-api-uo-targettoxyz) · [한국어](KO-UO-Commands-25#entry-api-uo-targettoxyz)

<a name="entry-api-uo-targettoxyz-uotargettoxyz"></a>
## UO.TargetToXYZ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-targettoxyz-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.TargetToXYZ(object? x, object? y, object? z);
```

Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.

<a name="entry-api-uo-targettoxyz-parámetros"></a>
### Parámetros

- `x` — Coordenada mundial X en el mapa actual, 0...65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `y` — Coordenada mundial Y en el mapa actual, 0...65535.
- `z` - Altura del punto de juego, para un objetivo de red use -128..127. Esto no es un piso ni una capa de equipo.

<a name="entry-api-uo-targettoxyz-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="entry-api-uo-targettoxyz-comportamiento"></a>
### Comportamiento

- Sin un cursor de servidor activo, no hace nada y no crea una respuesta diferida. Para la preparación preliminar, utilice WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Este comando no procesa el ClientRequest* local y otras vistas de devolución de llamada.
- Un objetivo con graphic=0 requiere una mira; La mira del objeto no acepta el suelo.

<a name="entry-api-uo-targettoxyz-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-targettoxyz-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TargetToXYZ");
UO.TargetToXYZ(1445, 1690, 0);
```

<a name="entry-api-uo-targettoxyz-1-responder-a-vista-abierta---guión-directo"></a>
#### 1. Responder a vista abierta - guión directo

**Parámetros y flujo de ejecución:**

- Los parámetros dan un ejemplo de un punto real: reemplace las coordenadas y graphic con los valores deseados.
- No se agrega nada a la cola de alcance futuro.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-2-primero-espere-a-ver-función-de-script"></a>
#### 2. Primero espere a ver: función de script

**Parámetros y flujo de ejecución:**

- 3000 — espera máxima en milisegundos; La acción que solicitó la vista debe realizarse previamente.
- El comando se llama solo después de que aparece la vista; La acción del juego puede entonces terminar en una falla del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-3-verificar-respuesta-diferida---clase-de-script"></a>
#### 3. Verificar respuesta diferida - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget cierra la vista anterior y borra la cola.
- A falta de un nuevo alcance, el desafío no genera anticipación. La salida de la cola permanece 0 a menos que otro script la haya cambiado.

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targettoxyz-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-targettoxyz-uotargettoxyzx-y-z--uotargettoxyzanyanyany"></a>
#### `UO.TargetToXYZ(x, y, z)` — `UO.TargetToXYZ(Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-8c27fea0507cb4b8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](ES-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targeting"></a>

[Українська](UO-Commands-29#entry-api-uo-targeting) · [Русский](RU-UO-Commands-29#entry-api-uo-targeting) · [English](EN-UO-Commands-23#entry-api-uo-targeting) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targeting) · [Français](FR-UO-Commands-25#entry-api-uo-targeting) · [Italiano](IT-UO-Commands-24#entry-api-uo-targeting) · [Español](ES-UO-Commands-24#entry-api-uo-targeting) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targeting) · [日本語](JA-UO-Commands-26#entry-api-uo-targeting) · [한국어](KO-UO-Commands-25#entry-api-uo-targeting)

<a name="entry-api-uo-targeting-uotargeting"></a>
## UO.Targeting

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-targeting-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Targeting();
```

Comprueba si hay un cursor de selección de destino activo en el cliente.

<a name="entry-api-uo-targeting-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-targeting-valor-devuelto"></a>
### Valor devuelto

int 1 - TargetManager.IsTargeting establecido; 0: sin cursor activo. También se tiene en cuenta el destino de devolución de llamada local. Esto no es serial ni el estado de la cola WaitTarget.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-targeting-comportamiento"></a>
### Comportamiento

- Lee el estado una vez; no espera a que aparezca el cursor.
- Para esperar una mira del servidor después de una acción del juego, use WaitForTarget. Para el resultado del local ClientRequest* - WaitForClientTargetResponse.

<a name="entry-api-uo-targeting-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-targeting-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Targeting();
UO.Print("Targeting: " + Convert.ToString(result));
```

<a name="entry-api-uo-targeting-1-mostrar-estado---guión-directo"></a>
#### 1. Mostrar estado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Se muestra 1 o 0.

```csharp
UO.Print(Convert.ToString(UO.Targeting()));
```

<a name="entry-api-uo-targeting-2-cancelar-cursor-abierto---función-de-script"></a>
#### 2. Cancelar cursor abierto - función de script

**Parámetros y flujo de ejecución:**

- La condición es verificada por el cursor activo.
- CancelTarget en este cliente también borra las respuestas preparadas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targeting-3-después-de-solicitar-una-acción-de-juego---clase-de-escenario"></a>
#### 3. Después de solicitar una acción de juego - clase de escenario

**Parámetros y flujo de ejecución:**

- UseSkill solicita la habilidad, WaitForTarget espera hasta que 3000 ms.
- TargetToObject responde sólo al objetivo del servidor activo; Si hay un tiempo de espera, la rama no se ejecuta.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.Targeting()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targeting-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-targeting-uotargeting--uotargeting"></a>
#### `UO.Targeting()` — `UO.Targeting()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](ES-Runtime-Helpers-9#helper-9b373f1db195c12b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](ES-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminate"></a>

[Українська](UO-Commands-29#entry-api-uo-terminate) · [Русский](RU-UO-Commands-29#entry-api-uo-terminate) · [English](EN-UO-Commands-23#entry-api-uo-terminate) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminate) · [Français](FR-UO-Commands-25#entry-api-uo-terminate) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminate) · [Español](ES-UO-Commands-24#entry-api-uo-terminate) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminate) · [日本語](JA-UO-Commands-26#entry-api-uo-terminate) · [한국어](KO-UO-Commands-25#entry-api-uo-terminate)

<a name="entry-api-uo-terminate-uoterminate"></a>
## UO.Terminate

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-terminate-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Terminate();
void UO.Terminate(object? subrutineName);
```

<a name="entry-api-uo-terminate-parámetros"></a>
### Parámetros

- `subrutineName` — Cadena opcional. Sin argumento o con una cadena vacía se selecciona el último archivo iniciado; "all" solicita cancelar todas las ejecuciones. Para los archivos C#, usa una clave exacta del catálogo, por ejemplo `harvest.csx::Main`. Un nombre de callback local como `Harvest` solo funciona tras registrarlo explícitamente con `RegisterRoutine`. Un archivo tiene una entrada `Main`; los métodos de clase no se convierten automáticamente en procedimientos ejecutables independientes.

<a name="entry-api-uo-terminate-valor-devuelto"></a>
### Valor devuelto

void: el comando no devuelve un número y no espera a que finalice el subproceso de trabajo. Ella inmediatamente solicita una cancelación. La ejecución se detiene en el siguiente cheque de cancelación; se interrumpen las pausas, los puntos de interrupción y las esperas integradas. Las acciones del servidor que ya se enviaron antes de la cancelación no se revierten.

<a name="entry-api-uo-terminate-comportamiento"></a>
### Comportamiento

`UO.FunRunning(name) == 0` también puede ocurrir inmediatamente después de solicitar la cancelación. No significa que el callback anterior haya terminado su bloque `finally`. Otro `CallSub` o `Exec` para el mismo nombre local se omite hasta que el trabajador anterior termina realmente.

- UO.Terminate() selecciona procedimientos por orden de ejecución en lugar de por nombre, línea del editor, hora de la última acción u orden de visualización. También se considera en ejecución un procedimiento pausado.
- El objetivo local perteneciente a esta carrera se borra y la ruta automática restante se cancela. La cancelación de movimiento se realiza en el hilo del juego; si la ruta ya ha sido reemplazada por otro recorrido o usuario, el propietario anterior no la detiene. Los pasos enviados al servidor no se recuperan.
- El comando permanece disponible cuando la configuración para un inicio simultáneo está habilitada. Un procedimiento cancelado libera espacio sólo después de que se haya borrado su subproceso de trabajo; Antes de esto, se omite el nuevo lanzamiento.
- La parada por nombre también cancela las correspondientes salidas pendientes. Los procedimientos completados no se modifican. El cliente informa la ausencia de un lanzamiento adecuado en el estado. Una llamada bloqueada a un complemento nativo de terceros que no admite la cancelación no se puede interrumpir de forma segura eliminando el hilo a la fuerza.

<a name="entry-api-uo-terminate-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

Para los archivos C#, usa una clave exacta del catálogo, por ejemplo `harvest.csx::Main`. Un nombre de callback local como `Harvest` solo funciona tras registrarlo explícitamente con `RegisterRoutine`. Un archivo tiene una entrada `Main`; los métodos de clase no se convierten automáticamente en procedimientos ejecutables independientes.

<a name="entry-api-uo-terminate-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
UO.Terminate("harvest.csx::Main");
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-1-dejar-de-cosechar-por-nombre-dejando-otros-procedimientos---guión-directo"></a>
#### 1. Dejar de cosechar por nombre, dejando otros procedimientos - guión directo

Esto solicita la cancelación de `harvest.csx::Main` que ya se está ejecutando. El mensaje no confirma el fin de su bloque `finally` ni revierte acciones de juego ya realizadas.

```csharp
var procedureName = "harvest.csx::Main";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-2-seleccione-principal-solo-desde-un-archivo-específico---función-de-script"></a>
#### 2. Seleccione Principal solo desde un archivo específico - función de script

La clave exacta `harvest.csx::Main` es distinta de `heal.csx::Main`. Sustitúyela por la clave de tu archivo cargado. Sufijos arbitrarios como `#2` no crean otra entrada.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

<a name="entry-api-uo-terminate-3-formulario-de-consola-compatible-a-través-de-exec---clase-de-script"></a>
#### 3. Formulario de consola compatible a través de Exec - clase de script

La cadena `terminate harvest.csx::Main` pasa la misma clave mediante `UO.Exec`. Una clave con espacios debe ir entre comillas dentro de la cadena del comando.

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
        var command = "terminate harvest.csx::Main";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

<a name="entry-api-uo-terminate-4-detener-la-última-ejecución-cuando-el-estado-sea-bajo-script-directo"></a>
#### 4. Detener la última ejecución cuando el estado sea bajo: script directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumentos selecciona el último script en ejecución, incluido el que está en pausa. Esta es una política que da ejemplo, no una respuesta obligatoria a la mala salud; Se muestra un mensaje antes de la solicitud de cancelación.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminate-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-terminate-uoterminate--uoterminate"></a>
#### `UO.Terminate()` — `UO.Terminate()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](ES-Runtime-Helpers-6#helper-66fb45b9e4b6fdd2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](ES-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(string.Empty)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Terminate() => bridge.Terminate(string.Empty);
```

<a name="entry-api-uo-terminate-uoterminatesubrutinename--uoterminatestring"></a>
#### `UO.Terminate(subrutineName)` — `UO.Terminate(String)`

**Parámetros:** `subrutineName` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ES-Runtime-Helpers-7#helper-7695f77f11e1d761).
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](ES-Runtime-Helpers-6#helper-6205bb5821527188).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](ES-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(subrutineName)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminateall"></a>

[Українська](UO-Commands-29#entry-api-uo-terminateall) · [Русский](RU-UO-Commands-29#entry-api-uo-terminateall) · [English](EN-UO-Commands-23#entry-api-uo-terminateall) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminateall) · [Français](FR-UO-Commands-25#entry-api-uo-terminateall) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminateall) · [Español](ES-UO-Commands-24#entry-api-uo-terminateall) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminateall) · [日本語](JA-UO-Commands-26#entry-api-uo-terminateall) · [한국어](KO-UO-Commands-25#entry-api-uo-terminateall)

<a name="entry-api-uo-terminateall-uoterminateall"></a>
## UO.TerminateAll

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-terminateall-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-terminateall-valor-devuelto"></a>
### Valor devuelto

void: sin resultado. El comando solicita la cancelación de todas las ejecuciones actuales y devuelve el control al código de llamada si no se ha cancelado. Los hilos de trabajo se limpian después de que se activan sus comprobaciones de cancelación.

<a name="entry-api-uo-terminateall-comportamiento"></a>
### Comportamiento

- La sintaxis exacta es UO.TerminateAll(), sin espacios dentro del nombre ni argumentos. UO.Terminate("all") se admite como notación alternativa compatible.
- Detiene la ejecución de procedimientos, procedimientos pausados ​​manualmente y con puntos de interrupción, esperas integradas y ejecuciones retrasadas registradas. Volver a llamar cuando no hay trabajo es seguro.
- Al eliminar las vistas locales y las rutas automáticas se tienen en cuenta sus propietarios. La ruta restante del script detenido se cancela en el hilo del juego; Se guarda la nueva ruta del usuario que la reemplazó. Los paquetes de mociones ya enviados no se cancelan.
- Cancelar no revierte las acciones ya enviadas al servidor. El código de complemento nativo de terceros sin soporte de cancelación no se puede destruir de forma segura junto con la transmisión. Se permiten nuevos inicios explícitos después de la ejecución del comando; cuando la casilla de verificación está habilitada, esperan a que se libere espacio en el sentido de que el intento se omite en lugar de ponerse en cola hasta que se complete la limpieza.

<a name="entry-api-uo-terminateall-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-terminateall-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TerminateAll");
UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-1-evite-que-todos-los-scripts-se-revisen-dentro-de-un-script-en-funcionamiento-script-directo"></a>
#### 1. Evite que todos los scripts se revisen dentro de un script en funcionamiento: script directo

**Parámetros y flujo de ejecución:**

- TerminateAll no tiene parámetros. La condición UO.Dead() verifica la muerte del personaje antes de la siguiente iteración.
- Cuando se cumple la condición, se cancelan tanto la ejecución principal actual como las restantes C#. El mensaje Print se ubica antes de la parada, ya que después de ella se detiene el código de este procedimiento.
- WaitAsync(250) especifica la pausa 250 milisegundos entre comprobaciones en este ejemplo. El comando de parada no cambia la duración de las pausas normales del script.

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-terminateall-2-formulario-compatible-con-todos---función-de-script"></a>
#### 2. Formulario compatible con todos - función de script

**Parámetros y flujo de ejecución:**

- Esta notación alternativa utiliza UO.Terminate con un parámetro subrutineName="todo". Este es el equivalente a UO.TerminateAll().
- La cadena all es un valor especial, no el nombre del procedimiento que debe declararse. EmergencyStop también se cancela.
- Para la clave del juego de emergencia, utilice el comando de una línea del primer ejemplo: el procedimiento separado EmergencyStop está sujeto a la prohibición de ejecuciones paralelas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

<a name="entry-api-uo-terminateall-3-detener-la-operación-general-si-un-objeto-requerido-deja-de-estar-disponible---clase-de-script"></a>
#### 3. Detener la operación general si un objeto requerido deja de estar disponible - clase de script

**Parámetros y flujo de ejecución:**

- GetSerial almacena serial el objeto requerido, aquí su propia mochila. Exists=0 significa que este objeto es actualmente desconocido para el cliente.
- TerminateAll se llama sin argumentos solo cuando se viola la condición seleccionada. Esta política detiene todos los procedimientos, no solo el trabajo en una mochila determinada.
- En primer lugar, se muestra el motivo de la parada. Una vez realizada una solicitud de cancelación, también se da por terminado el procedimiento actual; No se puede contar con la siguiente acción.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-terminateall-4-detenga-todo-el-trabajo-después-de-perder-la-conexión-secuencia-de-comandos-directa"></a>
#### 4. Detenga todo el trabajo después de perder la conexión: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- Si no hay conexión, se detienen todos los inicios. El comando no devuelve el número de scripts cancelados y también cancela la ejecución actual.

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminateall-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-terminateall-uoterminateall--uoterminateall"></a>
#### `UO.TerminateAll()` — `UO.TerminateAll()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TerminateAll`](ES-Runtime-Helpers-0#helper-0673761e99013dfe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](ES-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate("all")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TerminateAll() => bridge.Terminate("all");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textclear"></a>

[Українська](UO-Commands-29#entry-api-uo-textclear) · [Русский](RU-UO-Commands-29#entry-api-uo-textclear) · [English](EN-UO-Commands-23#entry-api-uo-textclear) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textclear) · [Français](FR-UO-Commands-25#entry-api-uo-textclear) · [Italiano](IT-UO-Commands-24#entry-api-uo-textclear) · [Español](ES-UO-Commands-24#entry-api-uo-textclear) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textclear) · [日本語](JA-UO-Commands-27#entry-api-uo-textclear) · [한국어](KO-UO-Commands-25#entry-api-uo-textclear)

<a name="entry-api-uo-textclear-uotextclear"></a>
## UO.TextClear

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-textclear-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.TextClear();
```

Borra el búfer de la ventana de texto local.

<a name="entry-api-uo-textclear-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-textclear-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-textclear-comportamiento"></a>
### Comportamiento

- Borra _textWindow; si la ventana estaba abierta, la vuelve a mostrar con una lista vacía. Una ventana cerrada permanece cerrada. El registro del cliente no se borra.
- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

<a name="entry-api-uo-textclear-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-textclear-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="entry-api-uo-textclear-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Borra el búfer de la ventana de texto local.

```csharp
UO.TextClear();
```

<a name="entry-api-uo-textclear-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Borra _textWindow; si la ventana estaba abierta, la vuelve a mostrar con una lista vacía. Una ventana cerrada permanece cerrada. El registro del cliente no se borra.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="entry-api-uo-textclear-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textclear-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](ES-Runtime-Helpers-0#helper-009cc8c5e186a5b0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](ES-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textclose"></a>

[Українська](UO-Commands-29#entry-api-uo-textclose) · [Русский](RU-UO-Commands-29#entry-api-uo-textclose) · [English](EN-UO-Commands-23#entry-api-uo-textclose) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textclose) · [Français](FR-UO-Commands-25#entry-api-uo-textclose) · [Italiano](IT-UO-Commands-24#entry-api-uo-textclose) · [Español](ES-UO-Commands-24#entry-api-uo-textclose) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textclose) · [日本語](JA-UO-Commands-27#entry-api-uo-textclose) · [한국어](KO-UO-Commands-25#entry-api-uo-textclose)

<a name="entry-api-uo-textclose-uotextclose"></a>
## UO.TextClose

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-textclose-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.TextClose();
```

Cierra la ventana de texto local, guardando el búfer.

<a name="entry-api-uo-textclose-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-textclose-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-textclose-comportamiento"></a>
### Comportamiento

- Establece _textWindowOpen=false y elimina el BadNewbieTextWindowGump existente. La lista _textWindow no se borra; TextOpen volverá a mostrar sus líneas.
- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

<a name="entry-api-uo-textclose-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-textclose-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="entry-api-uo-textclose-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cierra la ventana de texto local, guardando el búfer.

```csharp
UO.TextClose();
```

<a name="entry-api-uo-textclose-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Establece _textWindowOpen=false y elimina el BadNewbieTextWindowGump existente. La lista _textWindow no se borra; TextOpen volverá a mostrar sus líneas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="entry-api-uo-textclose-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textclose-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](ES-Runtime-Helpers-9#helper-943f68a281f99c3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](ES-Runtime-Helpers-C#helper-ca59d5df4fb0f279): `bridge.TextClose()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textopen"></a>

[Українська](UO-Commands-29#entry-api-uo-textopen) · [Русский](RU-UO-Commands-29#entry-api-uo-textopen) · [English](EN-UO-Commands-23#entry-api-uo-textopen) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textopen) · [Français](FR-UO-Commands-25#entry-api-uo-textopen) · [Italiano](IT-UO-Commands-24#entry-api-uo-textopen) · [Español](ES-UO-Commands-24#entry-api-uo-textopen) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textopen) · [日本語](JA-UO-Commands-27#entry-api-uo-textopen) · [한국어](KO-UO-Commands-25#entry-api-uo-textopen)

<a name="entry-api-uo-textopen-uotextopen"></a>
## UO.TextOpen

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-textopen-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.TextOpen();
```

Abre una ventana de texto local.

<a name="entry-api-uo-textopen-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-textopen-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-textopen-comportamiento"></a>
### Comportamiento

- Almacena _textWindowOpen=true y llama a BadNewbieTextWindowGump.Show con la _textWindow actual. El búfer no se borra; La reapertura muestra las filas acumuladas.
- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

<a name="entry-api-uo-textopen-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-textopen-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="entry-api-uo-textopen-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Abre una ventana de texto local.

```csharp
UO.TextOpen();
```

<a name="entry-api-uo-textopen-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Almacena _textWindowOpen=true y llama a BadNewbieTextWindowGump.Show con la _textWindow actual. El búfer no se borra; La reapertura muestra las filas acumuladas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="entry-api-uo-textopen-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textopen-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](ES-Runtime-Helpers-6#helper-68926b02930238ec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](ES-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textprint"></a>

[Українська](UO-Commands-29#entry-api-uo-textprint) · [Русский](RU-UO-Commands-29#entry-api-uo-textprint) · [English](EN-UO-Commands-23#entry-api-uo-textprint) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textprint) · [Français](FR-UO-Commands-25#entry-api-uo-textprint) · [Italiano](IT-UO-Commands-24#entry-api-uo-textprint) · [Español](ES-UO-Commands-24#entry-api-uo-textprint) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textprint) · [日本語](JA-UO-Commands-27#entry-api-uo-textprint) · [한국어](KO-UO-Commands-25#entry-api-uo-textprint)

<a name="entry-api-uo-textprint-uotextprint"></a>
## UO.TextPrint

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-textprint-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.TextPrint(object? text);
```

Agrega una línea a una ventana de texto local y la abre.

<a name="entry-api-uo-textprint-parámetros"></a>
### Parámetros

- `text` — Texto a través de ToString; guardado como transmitido.

<a name="entry-api-uo-textprint-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-textprint-comportamiento"></a>
### Comportamiento

- En el límite, MaxTextWindowLines=2000 elimina líneas antiguas, luego agrega texto o una línea vacía, establece _textWindowOpen=true y muestra la ventana. Esto no es UO.Print en el registro ni es un discurso dirigido al servidor.
- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

<a name="entry-api-uo-textprint-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-textprint-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="entry-api-uo-textprint-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Agrega una línea a una ventana de texto local y la abre.

```csharp
UO.TextPrint("Example");
```

<a name="entry-api-uo-textprint-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- En el límite, MaxTextWindowLines=2000 elimina líneas antiguas, luego agrega texto o una línea vacía, establece _textWindowOpen=true y muestra la ventana. Esto no es UO.Print en el registro ni es un discurso dirigido al servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="entry-api-uo-textprint-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textprint-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**Parámetros:** `text` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](ES-Runtime-Helpers-C#helper-c869807c1683b0ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](ES-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(text)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ticksdead"></a>

[Українська](UO-Commands-29#entry-api-uo-ticksdead) · [Русский](RU-UO-Commands-29#entry-api-uo-ticksdead) · [English](EN-UO-Commands-23#entry-api-uo-ticksdead) · [Deutsch](DE-UO-Commands-24#entry-api-uo-ticksdead) · [Français](FR-UO-Commands-25#entry-api-uo-ticksdead) · [Italiano](IT-UO-Commands-24#entry-api-uo-ticksdead) · [Español](ES-UO-Commands-24#entry-api-uo-ticksdead) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-ticksdead) · [日本語](JA-UO-Commands-27#entry-api-uo-ticksdead) · [한국어](KO-UO-Commands-25#entry-api-uo-ticksdead)

<a name="entry-api-uo-ticksdead-uoticksdead"></a>
## UO.TicksDead

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-ticksdead-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.TicksDead();
```

Lee o marca una muerte notada por primera vez.

<a name="entry-api-uo-ticksdead-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-ticksdead-valor-devuelto"></a>
### Valor devuelto

int — UO.Timer en décimas de segundo desde el inicio del tiempo de ejecución, inicialmente 0. Ni el número de muertes ni la duración de la muerte.

<a name="entry-api-uo-ticksdead-comportamiento"></a>
### Comportamiento

- En cada llamada, si bridge.Dead()!=0 y ticksDead==0, guarda Timer(). En caso contrario devuelve el ticksDead anterior. Después de la reactivación, el campo no se restablece mediante este método.
- Esta es la marca de la primera llamada TicksDead en el momento de la muerte observada, no la hora exacta del evento del servidor. En la primera décima de segundo se puede restablecer el valor de 0.

<a name="entry-api-uo-ticksdead-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-ticksdead-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TicksDead();
UO.Print("TicksDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-ticksdead-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee o marca una muerte notada por primera vez.

```csharp
UO.Print(UO.TicksDead());
```

<a name="entry-api-uo-ticksdead-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- En cada llamada, si bridge.Dead()!=0 y ticksDead==0, guarda Timer(). En caso contrario devuelve el ticksDead anterior. Después de la reactivación, el campo no se restablece mediante este método.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ticksdead-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Esta es la marca de la primera llamada TicksDead en el momento de la muerte observada, no la hora exacta del evento del servidor. En la primera décima de segundo se puede restablecer el valor de 0.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ticksdead-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-ticksdead-uoticksdead--uoticksdead"></a>
#### `UO.TicksDead()` — `UO.TicksDead()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksDead`](ES-Runtime-Helpers-4#helper-41d6f60b1ca1b7a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](ES-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksDead()

        {

            if (bridge.Dead() != 0 && ticksDead == 0)

                ticksDead = Timer();

            return ticksDead;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tickstarget"></a>

[Українська](UO-Commands-29#entry-api-uo-tickstarget) · [Русский](RU-UO-Commands-29#entry-api-uo-tickstarget) · [English](EN-UO-Commands-23#entry-api-uo-tickstarget) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tickstarget) · [Français](FR-UO-Commands-25#entry-api-uo-tickstarget) · [Italiano](IT-UO-Commands-24#entry-api-uo-tickstarget) · [Español](ES-UO-Commands-24#entry-api-uo-tickstarget) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tickstarget) · [日本語](JA-UO-Commands-27#entry-api-uo-tickstarget) · [한국어](KO-UO-Commands-25#entry-api-uo-tickstarget)

<a name="entry-api-uo-tickstarget-uotickstarget"></a>
## UO.TicksTarget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-tickstarget-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.TicksTarget();
```

Lee la última marca de tiempo de aprovisionamiento del objetivo a través de WaitTargetObject/WaitTargetTile y sus shells de llamada.

<a name="entry-api-uo-tickstarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-tickstarget-valor-devuelto"></a>
### Valor devuelto

int: el valor de UO.Timer en el momento de la preparación, en décimas de segundo desde el inicio del tiempo de ejecución. Antes del primer entrenamiento de este tipo: 0. Esta es una marca, no una duración de espera, ni un milisegundo, ni un objetivo ID.

<a name="entry-api-uo-tickstarget-comportamiento"></a>
### Comportamiento

- Inmediato TargetToObject/TargetToTile/TargetToXYZ no prepara la cola y no actualiza esta marca.
- Algunos comandos de búsqueda envían la respuesta directamente a través del puente; TicksTarget no es la hora universal de ningún cambio de objetivo.

<a name="entry-api-uo-tickstarget-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-tickstarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TicksTarget();
UO.Print("TicksTarget: " + Convert.ToString(result));
```

<a name="entry-api-uo-tickstarget-1-recuerda-el-momento-de-preparación---guión-directo"></a>
#### 1. Recuerda el momento de preparación - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; WaitTargetSelf actualiza la elevación.
- El sello se mide en décimas de segundo.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-tickstarget-2-calcular-el-tiempo-transcurrido-función-de-secuencia-de-comandos"></a>
#### 2. Calcular el tiempo transcurrido: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- UO.Wait=250 milisegundos.
- Debido a la discreción de la marca, el tiempo transcurrido suele ser 2 o 3 en lugar de 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-tickstarget-3-asegure-el-mismo-tiempo-para-serial-numérico---clase-de-escenario"></a>
#### 3. Asegure el mismo tiempo para serial numérico - clase de escenario

**Parámetros y flujo de ejecución:**

- selfId - int serial de tu personaje.
- La forma numérica actualiza la marca como la forma de cadena; TicksTarget no tiene parámetros.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tickstarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-tickstarget-uotickstarget--uotickstarget"></a>
#### `UO.TicksTarget()` — `UO.TicksTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksTarget`](ES-Runtime-Helpers-1#helper-1b7ec99ebaac6a6e).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-time"></a>

[Українська](UO-Commands-29#entry-api-uo-time) · [Русский](RU-UO-Commands-30#entry-api-uo-time) · [English](EN-UO-Commands-23#entry-api-uo-time) · [Deutsch](DE-UO-Commands-24#entry-api-uo-time) · [Français](FR-UO-Commands-25#entry-api-uo-time) · [Italiano](IT-UO-Commands-24#entry-api-uo-time) · [Español](ES-UO-Commands-24#entry-api-uo-time) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-time) · [日本語](JA-UO-Commands-27#entry-api-uo-time) · [한국어](KO-UO-Commands-25#entry-api-uo-time)

<a name="entry-api-uo-time-uotime"></a>
## UO.Time

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-time-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Time();
```

Lee la hora local del día de la computadora usando el número HHMMSS. Conveniente para seleccionar el tiempo de funcionamiento permitido, no para medir la duración.

<a name="entry-api-uo-time-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-time-valor-devuelto"></a>
### Valor devuelto

int HHMMSS, 0..235959 con minutos y segundos válidos. 07:29:35 -> 72935; medianoche -> 0. Cero es un tiempo válido, no un error o una bandera lógica false.

<a name="entry-api-uo-time-comportamiento"></a>
### Comportamiento

- No hay parámetros, ni formularios con argumentos. Los paréntesis vacíos solo leen la hora: la llamada no espera, no inicia un cronómetro ni envía paquetes al juego.
- RealTimeSource. Ahora se lee DateTime. Ahora: la fecha/hora local de la computadora, no UTC, ni la hora del fragmento ni el reloj del juego. La zona horaria, el horario de verano y el cambio manual del reloj afectan los resultados. Cada llamada captura un momento diferente.
- Los ceros a la izquierda no se conservan ni los milisegundos. Numéricamente, 13:00:00 menos 12:59:59 da 4041, aunque haya pasado un segundo. A medianoche el valor vuelve a ser cero.
- No reste los códigos del calendario para calcular el retraso. Utilice Timer() y dos marcas de una ejecución. El reloj del calendario puede retroceder.

<a name="entry-api-uo-time-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-time-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Time();
UO.Print("Time: " + Convert.ToString(result));
```

<a name="entry-api-uo-time-1-mostrar-campos-de-tiempo-individuales---script-directo"></a>
#### 1. Mostrar campos de tiempo individuales - script directo

**Parámetros y flujo de ejecución:**

- El sello se lee una vez para no mezclar segundos diferentes. Int(sello/10000) — horas; Int(sello/100) MOD 100 — minutos; MOD 100 – segundos. Una cadena simple no rellena los campos con ceros.

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

<a name="entry-api-uo-time-2-permitir-series-solo-en-horario-nocturno---función-de-guión"></a>
#### 2. Permitir series solo en horario nocturno - función de guión

**Parámetros y flujo de ejecución:**

- 180000 - 18:00:00 inclusive; 220000 - 22:00:00 no incluido. Una verificación decide si continuar con Main. El horario no queda registrado y la serie no comienza automáticamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-time-3-considere-el-intervalo-después-de-medianoche---clase-de-escenario"></a>
#### 3. Considere el intervalo después de medianoche - clase de escenario

**Parámetros y flujo de ejecución:**

- ClockInWindow(sello,primero,último) acepta HHMMSS válido. 230000..20000 significa desde 23:00 inclusive hasta 02:00 no inclusivo: OR tiene en cuenta la medianoche. Límites iguales significan intervalo vacío. Durante el período de tranquilidad, Main termina; La función se da en su totalidad.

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-time-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-time-uotime--uotime"></a>
#### `UO.Time()` — `UO.Time()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Time`](ES-Runtime-Helpers-A#helper-ae980b23d1c98929).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Time()

        {

            var now = timeSource.Now;

            return now.Hour * 10000 + now.Minute * 100 + now.Second;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-timer"></a>

[Українська](UO-Commands-29#entry-api-uo-timer) · [Русский](RU-UO-Commands-30#entry-api-uo-timer) · [English](EN-UO-Commands-23#entry-api-uo-timer) · [Deutsch](DE-UO-Commands-24#entry-api-uo-timer) · [Français](FR-UO-Commands-25#entry-api-uo-timer) · [Italiano](IT-UO-Commands-24#entry-api-uo-timer) · [Español](ES-UO-Commands-24#entry-api-uo-timer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-timer) · [日本語](JA-UO-Commands-27#entry-api-uo-timer) · [한국어](KO-UO-Commands-25#entry-api-uo-timer)

<a name="entry-api-uo-timer-uotimer"></a>
## UO.Timer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-timer-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Timer();
```

Lee el tiempo de ejecución del tiempo de ejecución actual en décimas de segundo. Adecuado para sus propios retrasos y marcas de acción.

<a name="entry-api-uo-timer-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-timer-valor-devuelto"></a>
### Valor devuelto

int 0..2147483647; la unidad es 100 ms. En 399 se devolverá ms 3. Esta es la lectura del reloj, no true/false ni la recarga restante.

<a name="entry-api-uo-timer-comportamiento"></a>
### Comportamiento

- No hay parámetros, ni formularios con argumentos. Los paréntesis vacíos solo leen la hora: la llamada no espera, no inicia un cronómetro ni envía paquetes al juego.
- El origen pertenece a esta instancia de tiempo de ejecución. Un nuevo procedimiento en ejecución puede recibir un nuevo reloj; No puede comparar valores de diferentes ejecuciones ni almacenarlos como una fecha absoluta. Durante UO.Wait y una pausa del guión, el tiempo real continúa corriendo.
- Se descarta la parte fraccionaria de las décimas. Después de aproximadamente 2485.5 días, el número llega a 2147483647 y permanece allí sin desbordarse.
- Este es su retraso, no un tiempo de reutilización del servidor de una habilidad/hechizo o una confirmación de éxito. El comando no le permite eludir las restricciones del servidor sobre movimiento, hechizos o scripts.

<a name="entry-api-uo-timer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-timer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Timer();
UO.Print("Timer: " + Convert.ToString(result));
```

<a name="entry-api-uo-timer-1-medir-la-duración-de-una-operación---script-directo"></a>
#### 1. Medir la duración de una operación - script directo

**Parámetros y flujo de ejecución:**

- WaitAsync(250) solicita 250 ms; El retraso real puede ser mayor. La diferencia entre las dos marcas se divide por 10.0 para obtener los segundos. Paso de indicación UO.Timer - 100 ms.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-timer-2-limite-la-espera-de-una-mira-ya-solicitada-a-tres-segundos-función-de-script"></a>
#### 2. Limite la espera de una mira ya solicitada a tres segundos: función de script

**Parámetros y flujo de ejecución:**

- El límite 30 se da en unidades de esta función. UO.Wait(50) libera la ejecución entre comprobaciones. UO.Targeting lee la presencia de una vista; El ejemplo no lanza ni apunta. Si la vista no aparece, el ciclo finaliza.
- Una comprobación adicional del límite superior finaliza la espera incluso si el contador se ha detenido en el límite int. El estado del osciloscopio se lee repetidamente y puede cambiar entre lecturas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-timer-3-función-de-intervalo-de-reintento-personalizado-clase-de-secuencia-de-comandos"></a>
#### 3. Función de intervalo de reintento personalizado: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- IntervalPassed(iniciado, actual, intervalo) está completamente definido en Principal. intervalo=5 — medio segundo en unidades de este reloj. Intervalo negativo, inversión y int en el límite superior dan false; lograr el intervalo exactamente da true.
- Este es su retraso, no un tiempo de reutilización del servidor de una habilidad/hechizo o una confirmación de éxito. El comando no le permite eludir las restricciones del servidor sobre movimiento, hechizos o scripts.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-timer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-timer-uotimer--uotimer"></a>
#### `UO.Timer()` — `UO.Timer()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-togglefly"></a>

[Українська](UO-Commands-29#entry-api-uo-togglefly) · [Русский](RU-UO-Commands-30#entry-api-uo-togglefly) · [English](EN-UO-Commands-23#entry-api-uo-togglefly) · [Deutsch](DE-UO-Commands-24#entry-api-uo-togglefly) · [Français](FR-UO-Commands-25#entry-api-uo-togglefly) · [Italiano](IT-UO-Commands-24#entry-api-uo-togglefly) · [Español](ES-UO-Commands-24#entry-api-uo-togglefly) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-togglefly) · [日本語](JA-UO-Commands-27#entry-api-uo-togglefly) · [한국어](KO-UO-Commands-25#entry-api-uo-togglefly)

<a name="entry-api-uo-togglefly-uotogglefly"></a>
## UO.ToggleFly

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-togglefly-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ToggleFly();
```

Solicita cambiar el vuelo de tu propia Gárgola: de tierra a vuelo, de vuelo a tierra. Esta es una acción y UO.Flying() solo verifica el estado. El comando será útil ante una ruta que requiera un determinado modo.

<a name="entry-api-uo-togglefly-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-togglefly-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esto no es true/false ni la confirmación del servidor. Verifique el resultado real mediante UO.Flying() después de procesar la respuesta del servidor.

<a name="entry-api-uo-togglefly-comportamiento"></a>
### Comportamiento

- La única forma es UO.ToggleFly(), sin ID, coordenadas y parámetro true/false. Se relaciona con tu personaje; el vuelo de otro mobile no se puede cambiar.
- Envía una solicitud 0xBF con un subcomando 0x0032. La llamada en sí no verifica la raza, la versión del protocolo, los permisos del servidor o el modo actual; elígelo para tu propia Gárgola en un servidor habilitado para vuelos.
- El servidor puede fallar y la actualización del estado llega más tarde. No llame a ToggleFly en un bucle de espera: llamar nuevamente puede cancelar el cambio anterior. Envíe una solicitud y lea Flying hasta que se agote el tiempo.
- La altitud Z y la señal de vuelo son datos diferentes. UO.Flying() devuelve int 1/true o 0/false; false también es posible si no hay ningún carácter o el protocolo anterior.

<a name="entry-api-uo-togglefly-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-togglefly-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ToggleFly");
UO.ToggleFly();
```

<a name="entry-api-uo-togglefly-1-habilite-el-vuelo-si-es-necesario-y-verifique-el-resultado---script-directo"></a>
#### 1. Habilite el vuelo si es necesario y verifique el resultado - script directo

**Parámetros y flujo de ejecución:**

- El ejemplo es para tu Gargoyle en un servidor que admite vuelos. EnsureFlight(timeoutMs) devuelve 1/true si se observa vuelo; en caso contrario, 0/false. 2000 — límite de espera en milisegundos; comprueba cada 50 ms. Si ya estás volando, no se llama a ToggleFly. Se envía como máximo una solicitud y luego se verifica el estado de la respuesta. La pausa del script/el retraso del programador pueden aumentar el tiempo real.

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-togglefly-2-solicitar-embarque-sólo-durante-el-vuelo---función-script"></a>
#### 2. Solicitar embarque sólo durante el vuelo - función script

**Parámetros y flujo de ejecución:**

- Hasta 40 espera 50 ms, solo una solicitud. La verificación Connected impide que la parada sea aceptada como un aterrizaje exitoso. Pausar el guión puede aumentar el tiempo real.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-togglefly-3-comando-de-alternancia-manual-para-teclas-de-acceso-rápido-clase-de-secuencia-de-comandos"></a>
#### 3. Comando de alternancia manual para teclas de acceso rápido: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Asigne Main a una clave para una solicitud de cambio. Esto no es EnsureFlight: presionar nuevamente durante el vuelo solicita aterrizaje. Una repetición de clave o dos scripts paralelos pueden enviar múltiples solicitudes; aquí no hay ningún limitador instalado.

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-togglefly-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-togglefly-uotogglefly--uotogglefly"></a>
#### `UO.ToggleFly()` — `UO.ToggleFly()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-2e386a3a55928f91).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`](ES-Runtime-Helpers-B#helper-b22f68177b160b13): `bridge.ToggleFly()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "togglefly": bridge.ToggleFly(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-track"></a>

[Українська](UO-Commands-29#entry-api-uo-track) · [Русский](RU-UO-Commands-30#entry-api-uo-track) · [English](EN-UO-Commands-23#entry-api-uo-track) · [Deutsch](DE-UO-Commands-24#entry-api-uo-track) · [Français](FR-UO-Commands-25#entry-api-uo-track) · [Italiano](IT-UO-Commands-24#entry-api-uo-track) · [Español](ES-UO-Commands-24#entry-api-uo-track) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-track) · [日本語](JA-UO-Commands-27#entry-api-uo-track) · [한국어](KO-UO-Commands-25#entry-api-uo-track)

<a name="entry-api-uo-track-uotrack"></a>
## UO.Track

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-track-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Track();
void UO.Track(object? flag);
void UO.Track(object? flagRaw, object? x, object? y);
```

Crea o elimina una flecha local a las coordenadas. Ayuda a marcar el lugar de regreso. No activa la habilidad de Rastreo, no busca criaturas y no mueve al personaje.

<a name="entry-api-uo-track-parámetros"></a>
### Parámetros

- `flag` — 0 — elimina la flecha local; cualquier otro todo - espectáculo. UO.Track() y UO.Track(1) lo colocan en el X/Y actual del personaje. UO.Track(1, x, y) lo coloca en el punto indicado; UO.Track(0, x, y) ignora las coordenadas. La forma de dos parámetros no está incluida en el API registrado.
- `flagRaw` — 0 — elimina la flecha local; cualquier otro todo - espectáculo. UO.Track() y UO.Track(1) lo colocan en el X/Y actual del personaje. UO.Track(1, x, y) lo coloca en el punto indicado; UO.Track(0, x, y) ignora las coordenadas. La forma de dos parámetros no está incluida en el API registrado.
- `x`: coordenadas de celda en el mapa actual, no píxeles de ventana. No se aceptan Z ni número de tarjeta. Seleccione un punto existente en su mapa; el equipo no comprueba el terreno, no traza una ruta ni sigue un objetivo en movimiento.
- `y`: coordenadas de celda en el mapa actual, no píxeles de ventana. No se aceptan Z ni número de tarjeta. Seleccione un punto existente en su mapa; el equipo no comprueba el terreno, no traza una ruta ni sigue un objetivo en movimiento.

<a name="entry-api-uo-track-valor-devuelto"></a>
### Valor devuelto

void - sin valor; el comando no devuelve movimiento exitoso o bool. Sólo se cambia el token local.

<a name="entry-api-uo-track-comportamiento"></a>
### Comportamiento

- Las flechas locales y del servidor se almacenan por separado. Track(0) no elimina la flecha del servidor. Sin gráficos, el marcador se guarda y aparece cuando se abre la ventana. Cerrar la ventana del juego no elimina los marcadores; romper la conexión los borra. El servidor puede mover o quitar su flecha. Las coordenadas no prueban que el objetivo sea alcanzable.
- Coordenadas de celda en el mapa actual, no píxeles de ventana. No se aceptan Z ni número de tarjeta. Seleccione un punto existente en su mapa; el equipo no comprueba el terreno, no traza una ruta ni sigue un objetivo en movimiento.
- 0 — elimina la flecha local; cualquier otro todo - espectáculo. UO.Track() y UO.Track(1) lo colocan en el X/Y actual del personaje. UO.Track(1, x, y) lo coloca en el punto indicado; UO.Track(0, x, y) ignora las coordenadas. La forma de dos parámetros no está incluida en el API registrado.

<a name="entry-api-uo-track-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-track-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Track");
UO.Track();
```

<a name="entry-api-uo-track-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- UO.Track() recuerda el punto actual: después de salir, la flecha apunta hacia atrás. El punto no se actualiza automáticamente siguiendo el carácter.

```csharp
UO.Track();
```

<a name="entry-api-uo-track-2-condición-de-juego---función-de-escenario"></a>
#### 2. Condición de juego - función de escenario

**Parámetros y flujo de ejecución:**

- Muestra una flecha local a 1450,1690 en el mapa actual. Si ya estás dentro de un cuadrado, Track(0) lo elimina. Sustituye tus coordenadas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-track-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La función MarkIfDistant usa el mismo X/Y y distancia: si el objetivo está a más de dos celdas, coloca una flecha; de lo contrario, la elimina. La función completa se muestra a continuación; aquí no hay movimiento ni expectativa de logro.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-track-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-track-uotrack--uotrack"></a>
#### `UO.Track()` — `UO.Track()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ES-Runtime-Helpers-C#helper-cfd336780e1cc50d).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ES-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(1, GetX(), GetY())`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```

<a name="entry-api-uo-track-uotrackflag--uotrackany"></a>
#### `UO.Track(flag)` — `UO.Track(Any)`

**Parámetros:** `flag` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ES-Runtime-Helpers-6#helper-6cbc3862ce739a06).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ES-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flag), GetX(), GetY())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flag)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```

<a name="entry-api-uo-track-uotrackflagraw-x-y--uotrackanyanyany"></a>
#### `UO.Track(flagRaw, x, y)` — `UO.Track(Any,Any,Any)`

**Parámetros:** `flagRaw` (Any), `x` (Any), `y` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ES-Runtime-Helpers-8#helper-8d9d6e46aa94a6d8).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ES-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flagRaw)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecheck"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecheck) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecheck) · [English](EN-UO-Commands-23#entry-api-uo-tradecheck) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tradecheck) · [Français](FR-UO-Commands-25#entry-api-uo-tradecheck) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecheck) · [Español](ES-UO-Commands-24#entry-api-uo-tradecheck) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecheck) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecheck) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecheck)

<a name="entry-api-uo-tradecheck-uotradecheck"></a>
## UO.TradeCheck

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-tradecheck-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.TradeCheck(object? windowIndex);
dynamic UO.TradeCheck(object? tradeNum, object? num);
int UO.TradeCheck(object? windowIndex, object? checkbox, object? stateValue);
```

Lee banderas de consentimiento; el formulario de tres parámetros también modifica su propia casilla de verificación.

<a name="entry-api-uo-tradecheck-parámetros"></a>
### Parámetros

- `windowIndex` — Entero: índice de la ventana actual de 0 a TradeCount()-1. Un índice negativo o faltante produce un resultado en blanco. Esto no es serial.
- `tradeNum` — Entero: índice de la ventana actual de 0 a TradeCount()-1. Un índice negativo o faltante produce un resultado en blanco. Esto no es serial.
- `num` — Formulario de dos parámetros únicamente: 1 — bandera propia, 2 — bandera del socio; otros significados dan 0. TradeNum aquí comienza con 0.
- `checkbox`: formulario de tres parámetros únicamente: 0: su propia bandera, 1: la de su socio. La bandera ajena sólo se lee; otro significado lo da 0.
- `stateValue`: solo con casilla de verificación=0: 0/false elimina el consentimiento, cualquier número distinto de cero/true incluye. Si checkbox=1 el valor se ignora.

<a name="entry-api-uo-tradecheck-valor-devuelto"></a>
### Valor devuelto

int: 1 (condición cumplida): la casilla de verificación seleccionada está seleccionada; 0 (condición no cumplida): eliminada, falta la ventana o el lado es incorrecto. El formulario de registro devuelve el estado en lugar de la indicación de una transacción exitosa: al borrar la casilla de verificación se devuelve 0.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-tradecheck-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-tradecheck-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-tradecheck-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TradeCheck(0);
UO.Print("TradeCheck: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecheck-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- UO.TradeCheck(0) y UO.TradeCheck(0,1) leen su acuerdo de la primera ventana; UO.TradeCheck(0,2) - de otra persona. No hay grabación ni confirmación automática.

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

<a name="entry-api-uo-tradecheck-2-otros-scripts-y-opciones-función-de-script"></a>
#### 2. Otros scripts y opciones: función de script

**Parámetros y flujo de ejecución:**

- UO.TradeCheck(0,0,false) retira su consentimiento. UO.TradeCheck(0,1,false) solo lee el consentimiento de la pareja: false no puede cambiar el bando de otra persona. Esperamos el resultado 0 después de la retirada.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
    return null;
}
```

<a name="entry-api-uo-tradecheck-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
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
        var accepted = BothAccepted(0);
        if (Truth(Truth(accepted) == true))
        {
            UO.Print("Both boxes are checked; server completion is not known");
        }

        return null;
    }

    dynamic BothAccepted(dynamic index)
    {
        if (Truth(index < 0) || Truth(index >= UO.TradeCount()))
        {
            return false;
        }

        var own = UO.TradeCheck(index, 1);
        var other = UO.TradeCheck(index, 2);
        return Truth(Truth(own) == true) && Truth(Truth(other) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecheck-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-tradecheck-uotradecheckwindowindex--uotradecheckany"></a>
#### `UO.TradeCheck(windowIndex)` — `UO.TradeCheck(Any)`

**Parámetros:** `windowIndex` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](ES-Runtime-Helpers-3#helper-3de91eb0fe7f52a4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](ES-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```

<a name="entry-api-uo-tradecheck-uotradechecktradenum-num--uotradecheckanyany"></a>
#### `UO.TradeCheck(tradeNum, num)` — `UO.TradeCheck(Any,Any)`

**Parámetros:** `tradeNum` (Any), `num` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1432cb2754bd1f7b).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](ES-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "tradecheck":

                    // The compatibility reader uses participants 1/2; the legacy

                    // one/three-argument forms use checkbox indices 0/1.

                    int tradeSide = Arg(1);

                    return new InjectionValue(tradeSide is 1 or 2

                        ? bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false) : 0);
```

<a name="entry-api-uo-tradecheck-uotradecheckwindowindex-checkbox-statevalue--uotradecheckanyanyany"></a>
#### `UO.TradeCheck(windowIndex, checkbox, stateValue)` — `UO.TradeCheck(Any,Any,Any)`

**Parámetros:** `windowIndex` (Any), `checkbox` (Any), `stateValue` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](ES-Runtime-Helpers-6#helper-66b335b0beda9251).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](ES-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecontainer"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecontainer) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecontainer) · [English](EN-UO-Commands-23#entry-api-uo-tradecontainer) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tradecontainer) · [Français](FR-UO-Commands-25#entry-api-uo-tradecontainer) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecontainer) · [Español](ES-UO-Commands-24#entry-api-uo-tradecontainer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecontainer) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecontainer) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecontainer)

<a name="entry-api-uo-tradecontainer-uotradecontainer"></a>
## UO.TradeContainer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-tradecontainer-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.TradeContainer(object? windowIndex);
```

Devuelve serial de su contenedor de intercambio como una cadena hexadecimal.

<a name="entry-api-uo-tradecontainer-parámetros"></a>
### Parámetros

- `windowIndex` — Entero: índice de la ventana actual de 0 a TradeCount()-1. Un índice negativo o faltante produce un resultado en blanco. Esto no es serial.

<a name="entry-api-uo-tradecontainer-valor-devuelto"></a>
### Valor devuelto

string: hexadecimal de la forma "0x40000011"; "0x00000000" si no hay ventana. Este es el ID de su contenedor, no el bool ni la cadena vacía.

<a name="entry-api-uo-tradecontainer-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-tradecontainer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-tradecontainer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TradeContainer(0);
UO.Print("TradeContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecontainer-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- La llamada se realiza una vez, el resultado se almacena en valor/resultado. 0 es el primer índice, 1 es el primer número (consulte la sintaxis de este comando). HEX muestra el serial numérico; Convertir.ToString: número o cadena.

```csharp
var value = UO.TradeContainer(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradecontainer-2-otros-scripts-y-opciones-función-de-script"></a>
#### 2. Otros scripts y opciones: función de script

**Parámetros y flujo de ejecución:**

- total — instantánea del número de ventanas; index - índice/número actual. El ejemplo de enumeración no confirma nada. En GetTradeContainer dos llamadas leen su contenedor (1) y el de otra persona (2) de la primera ventana (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeContainer(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradecontainer-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeContainer(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecontainer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-tradecontainer-uotradecontainerwindowindex--uotradecontainerany"></a>
#### `UO.TradeContainer(windowIndex)` — `UO.TradeContainer(Any)`

**Parámetros:** `windowIndex` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeContainer`](ES-Runtime-Helpers-3#helper-3e1aa8178a082c81).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`](ES-Runtime-Helpers-2#helper-278d1f2efa1df76b): `bridge.TradeContainer(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecount"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecount) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecount) · [English](EN-UO-Commands-23#entry-api-uo-tradecount) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradecount) · [Français](FR-UO-Commands-25#entry-api-uo-tradecount) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecount) · [Español](ES-UO-Commands-24#entry-api-uo-tradecount) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecount) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecount) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecount)

<a name="entry-api-uo-tradecount-uotradecount"></a>
## UO.TradeCount

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-tradecount-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.TradeCount();
```

Devuelve el número de ventanas de intercambio abiertas.

<a name="entry-api-uo-tradecount-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-tradecount-valor-devuelto"></a>
### Valor devuelto

int: número de ventanas desde 0. Ésta es una cantidad, no un bool; para comprobar disponibilidad utilice > 0.

<a name="entry-api-uo-tradecount-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-tradecount-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-tradecount-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TradeCount();
UO.Print("TradeCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecount-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- La llamada se realiza una vez, el resultado se almacena en valor/resultado. 0 es el primer índice, 1 es el primer número (consulte la sintaxis de este comando). HEX muestra el serial numérico; Convertir.ToString: número o cadena.

```csharp
var value = UO.TradeCount();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradecount-2-otros-scripts-y-opciones-función-de-script"></a>
#### 2. Otros scripts y opciones: función de script

**Parámetros y flujo de ejecución:**

- antes/después: dos instantáneas separadas con un intervalo de 500 milisegundos. La pausa no espera un intercambio específico; Entre lecturas el estado puede cambiar varias veces.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.TradeCount();
    await Delay(500);
    var after = UO.TradeCount();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-tradecount-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.TradeCount();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecount-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-tradecount-uotradecount--uotradecount"></a>
#### `UO.TradeCount()` — `UO.TradeCount()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCount`](ES-Runtime-Helpers-4#helper-4e892098d58c7d3b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`](ES-Runtime-Helpers-0#helper-097b3d17d421b097): `bridge.TradeCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradename"></a>

[Українська](UO-Commands-30#entry-api-uo-tradename) · [Русский](RU-UO-Commands-30#entry-api-uo-tradename) · [English](EN-UO-Commands-23#entry-api-uo-tradename) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradename) · [Français](FR-UO-Commands-25#entry-api-uo-tradename) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradename) · [Español](ES-UO-Commands-24#entry-api-uo-tradename) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradename) · [日本語](JA-UO-Commands-27#entry-api-uo-tradename) · [한국어](KO-UO-Commands-25#entry-api-uo-tradename)

<a name="entry-api-uo-tradename-uotradename"></a>
## UO.TradeName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-tradename-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.TradeName(object? windowIndex);
```

Devuelve el nombre del socio desde la ventana de intercambio por índice desde cero.

<a name="entry-api-uo-tradename-parámetros"></a>
### Parámetros

- `windowIndex` — Entero: índice de la ventana actual de 0 a TradeCount()-1. Un índice negativo o faltante produce un resultado en blanco. Esto no es serial.

<a name="entry-api-uo-tradename-valor-devuelto"></a>
### Valor devuelto

string: nombre del socio guardado; cadena vacía si no hay ventana/nombre. El nombre del elemento del contenedor no se utiliza.

<a name="entry-api-uo-tradename-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-tradename-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-tradename-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TradeName(0);
UO.Print("TradeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradename-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- La llamada se realiza una vez, el resultado se almacena en valor/resultado. 0 es el primer índice, 1 es el primer número (consulte la sintaxis de este comando). HEX muestra el serial numérico; Convertir.ToString: número o cadena.

```csharp
var value = UO.TradeName(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradename-2-otros-scripts-y-opciones-función-de-script"></a>
#### 2. Otros scripts y opciones: función de script

**Parámetros y flujo de ejecución:**

- total — instantánea del número de ventanas; index - índice/número actual. El ejemplo de enumeración no confirma nada. En GetTradeContainer dos llamadas leen su contenedor (1) y el de otra persona (2) de la primera ventana (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradename-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "";
        }

        return UO.TradeName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradename-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-tradename-uotradenamewindowindex--uotradenameany"></a>
#### `UO.TradeName(windowIndex)` — `UO.TradeName(Any)`

**Parámetros:** `windowIndex` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeName`](ES-Runtime-Helpers-A#helper-a38dd701b305e764).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`](ES-Runtime-Helpers-3#helper-30d163f0a3f82410): `bridge.TradeName(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string TradeName(InjectionValue windowIndex) => bridge.TradeName(NumberConversions.ToInt(windowIndex));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradeopponent"></a>

[Українська](UO-Commands-30#entry-api-uo-tradeopponent) · [Русский](RU-UO-Commands-30#entry-api-uo-tradeopponent) · [English](EN-UO-Commands-23#entry-api-uo-tradeopponent) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradeopponent) · [Français](FR-UO-Commands-25#entry-api-uo-tradeopponent) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradeopponent) · [Español](ES-UO-Commands-24#entry-api-uo-tradeopponent) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradeopponent) · [日本語](JA-UO-Commands-27#entry-api-uo-tradeopponent) · [한국어](KO-UO-Commands-25#entry-api-uo-tradeopponent)

<a name="entry-api-uo-tradeopponent-uotradeopponent"></a>
## UO.TradeOpponent

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-tradeopponent-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.TradeOpponent(object? windowIndex);
```

Devuelve serial del contenedor asociado como una cadena hexadecimal; este no es un carácter ID.

<a name="entry-api-uo-tradeopponent-parámetros"></a>
### Parámetros

- `windowIndex` — Entero: índice de la ventana actual de 0 a TradeCount()-1. Un índice negativo o faltante produce un resultado en blanco. Esto no es serial.

<a name="entry-api-uo-tradeopponent-valor-devuelto"></a>
### Valor devuelto

string: hexadecimal serial del ID2 del contenedor de otra persona; "0x00000000" si no hay ventana. Para un carácter ID, use GetTradeOpponent(índice + 1).

<a name="entry-api-uo-tradeopponent-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-tradeopponent-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-tradeopponent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TradeOpponent(0);
UO.Print("TradeOpponent: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradeopponent-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- La llamada se realiza una vez, el resultado se almacena en valor/resultado. 0 es el primer índice, 1 es el primer número (consulte la sintaxis de este comando). HEX muestra el serial numérico; Convertir.ToString: número o cadena.

```csharp
var value = UO.TradeOpponent(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradeopponent-2-otros-scripts-y-opciones-función-de-script"></a>
#### 2. Otros scripts y opciones: función de script

**Parámetros y flujo de ejecución:**

- total — instantánea del número de ventanas; index - índice/número actual. El ejemplo de enumeración no confirma nada. En GetTradeContainer dos llamadas leen su contenedor (1) y el de otra persona (2) de la primera ventana (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradeopponent-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeOpponent(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradeopponent-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-tradeopponent-uotradeopponentwindowindex--uotradeopponentany"></a>
#### `UO.TradeOpponent(windowIndex)` — `UO.TradeOpponent(Any)`

**Parámetros:** `windowIndex` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeOpponent`](ES-Runtime-Helpers-E#helper-e3e25cb332a4d5d1).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`](ES-Runtime-Helpers-F#helper-fdd0547985e4bde3): `bridge.TradeOpponent(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uoamessage"></a>

[Українська](UO-Commands-30#entry-api-uo-uoamessage) · [Русский](RU-UO-Commands-30#entry-api-uo-uoamessage) · [English](EN-UO-Commands-23#entry-api-uo-uoamessage) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uoamessage) · [Français](FR-UO-Commands-25#entry-api-uo-uoamessage) · [Italiano](IT-UO-Commands-24#entry-api-uo-uoamessage) · [Español](ES-UO-Commands-24#entry-api-uo-uoamessage) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uoamessage) · [日本語](JA-UO-Commands-27#entry-api-uo-uoamessage) · [한국어](KO-UO-Commands-25#entry-api-uo-uoamessage)

<a name="entry-api-uo-uoamessage-uouoamessage"></a>
## UO.UOAMessage

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-uoamessage-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.UOAMessage(object? text);
```

Imprime un mensaje local en ClassicUO con hue configurado en UO.FontColor. Adecuado para notificaciones de script sobre inventario, estado de ruta o finalización de etapa.

<a name="entry-api-uo-uoamessage-parámetros"></a>
### Parámetros

<a name="entry-api-uo-uoamessage-valor-devuelto"></a>
### Valor devuelto

void: No devuelve texto, índice de registro ni true/false. La llamada realiza una salida local; No se devuelve ninguna confirmación de visualización.

<a name="entry-api-uo-uoamessage-comportamiento"></a>
### Comportamiento

- Utiliza el estado.FontColor del tiempo de ejecución actual, originalmente 0x03B2. La grabación pasa por el área inferior de mensajes y el registro del cliente, así como por la salida IDE.
- No envía voz al servidor, no genera una ventana emergente, no envía un mensaje a otro jugador. El UO.Print normal tiene su propio color.
- Para el color de un mensaje sin cambiar de estado.FontColor puedes usar UO.Print(text,color).

<a name="entry-api-uo-uoamessage-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-uoamessage-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente sin valor de retorno (`void`). El texto del mensaje aparece directamente en la llamada.

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="entry-api-uo-uoamessage-1-alerta-de-inventario-destacado-secuencia-de-comandos-directa"></a>
#### 1. Alerta de inventario destacado: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- 0x0021 — índice hue; El tono final depende de la ficha de tonos del cliente. El mensaje es visible localmente; no lo dice el personaje.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uoamessage-2-procedimiento-general-de-notificación-de-color-función-de-secuencia-de-comandos"></a>
#### 2. Procedimiento general de notificación de color: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Aviso completo acepta texto y hue. El último hue instalado permanece para el próximo UOAMessage de este tiempo de ejecución. No hay FontColor() incorporado para leer aquí.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="entry-api-uo-uoamessage-3-volver-al-color-base-conocido-clase-de-secuencia-de-comandos"></a>
#### 3. Volver al color base conocido: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 0x03B2: valor inicial FontColor del nuevo tiempo de ejecución. Finalmente devuelve exactamente la base seleccionada en el manejo normal de finalización/error; no restaura el valor anterior desconocido.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uoamessage-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-uoamessage-uouoamessagetext--uouoamessageany"></a>
#### `UO.UOAMessage(text)` — `UO.UOAMessage(Any)`

**Parámetros:** `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-9#helper-9d04d05271e2912b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ES-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


