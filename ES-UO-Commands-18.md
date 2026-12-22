# Comandos UO 18

<a name="entry-api-uo-laststatusx"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusx) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusx) · [English](EN-UO-Commands-17#entry-api-uo-laststatusx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusx) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusx) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusx) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusx) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusx) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusx)

<a name="entry-api-uo-laststatusx-uolaststatusx"></a>
## UO.LastStatusX

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-laststatusx-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.LastStatusX();
```

Devuelve la coordenada X almacenada del último objeto de estado aceptado.

<a name="entry-api-uo-laststatusx-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-laststatusx-valor-devuelto"></a>
### Valor devuelto

int es la coordenada X guardada, no un píxel de la ventana de estado ni un bool. Antes del primer estado o después de limpiar el mundo - 0; también es admisible la propia coordenada 0. Marque UO.LastStatus() para distinguir entre las entradas que faltan.

<a name="entry-api-uo-laststatusx-comportamiento"></a>
### Comportamiento

- Sin parámetros. La lectura no envía paquetes, no abre una ventana ni espera una respuesta. UO.GetStatus(id), RequestStats y UpdateObject solo solicitan datos: el envío no cambia LastStatus.
- El paquete aceptado 0x11 almacena X/Y serial y conocido por el cliente juntos en World para todos los scripts. Un objeto desconocido/destruido y un paquete base incompleto no reemplazan la entrada. Paquetes posteriores de otros objetos pueden reemplazarlo.
- X/Y es una instantánea de la Entidad en el momento de la recepción, no de la posición actual. Para mobile estas son células mundiales; para un artículo dentro de un contenedor, estas podrían ser las coordenadas del contenido. El paquete de estado en sí no transmite X/Y. Mover/quitar un objeto después de la recepción no cambia la imagen; World.Clear lo restablece. Para las coordenadas actuales de una característica existente, use GetX/GetY.
- Las llamadas individuales no forman una instantánea atómica; el servidor puede actualizar el registro entre ellos. La igualdad serial no prueba una nueva respuesta específicamente a su consulta. laststatus sin paréntesis es un valor incorporado activo si el script no lo ha anulado con una variable; UO.LastStatus() es una función registrada.

<a name="entry-api-uo-laststatusx-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-laststatusx-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastStatusX();
UO.Print("LastStatusX: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusx-1-leer-el-último-valor---guión-directo"></a>
#### 1. Leer el último valor - guión directo

**Parámetros y flujo de ejecución:**

- El valor se lee una vez. Para serial, HEX conserva la notación hexadecimal conveniente; para la coordenada Convertir.ToString imprime el número. La llamada no selecciona un objeto.

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusx-2-consultar-estado-y-leer-datos-conocidos-función-de-script"></a>
#### 2. Consultar estado y leer datos conocidos: función de script

**Parámetros y flujo de ejecución:**

- asunto — serial self. 500 es una pausa en milisegundos, elegida solo a modo de ejemplo. No garantiza respuesta: se muestra el registro actual, que podría quedar antiguo o pertenecer a otro objeto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusx-3-ayudante-completo-readsavedstatus---clase-de-script"></a>
#### 3. Ayudante completo ReadSavedStatus - Clase de script

**Parámetros y flujo de ejecución:**

- expectedId - serial, saved in Main. The helper is fully defined below; -1 significa que la entrada seleccionada ya no existe y no es el resultado del comando en sí. La verificación antes/después reduce el riesgo de mezclar objetos, pero no garantiza la atomicidad al actualizar el mismo serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusx-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-laststatusx-uolaststatusx--uolaststatusx"></a>
#### `UO.LastStatusX()` — `UO.LastStatusX()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusX`](ES-Runtime-Helpers-5#helper-5a7c58019c9a3e56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](ES-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastStatusX() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatusy"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusy) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusy) · [English](EN-UO-Commands-17#entry-api-uo-laststatusy) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusy) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusy) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusy) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusy) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusy) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusy) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusy)

<a name="entry-api-uo-laststatusy-uolaststatusy"></a>
## UO.LastStatusY

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-laststatusy-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.LastStatusY();
```

Devuelve la coordenada Y almacenada del último objeto de estado aceptado.

<a name="entry-api-uo-laststatusy-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-laststatusy-valor-devuelto"></a>
### Valor devuelto

int es la coordenada Y guardada, no un píxel de la ventana de estado ni un bool. Antes del primer estado o después de limpiar el mundo - 0; también es admisible la propia coordenada 0. Marque UO.LastStatus() para distinguir entre las entradas que faltan.

<a name="entry-api-uo-laststatusy-comportamiento"></a>
### Comportamiento

- Sin parámetros. La lectura no envía paquetes, no abre una ventana ni espera una respuesta. UO.GetStatus(id), RequestStats y UpdateObject solo solicitan datos: el envío no cambia LastStatus.
- El paquete aceptado 0x11 almacena X/Y serial y conocido por el cliente juntos en World para todos los scripts. Un objeto desconocido/destruido y un paquete base incompleto no reemplazan la entrada. Paquetes posteriores de otros objetos pueden reemplazarlo.
- X/Y es una instantánea de la Entidad en el momento de la recepción, no de la posición actual. Para mobile estas son células mundiales; para un artículo dentro de un contenedor, estas podrían ser las coordenadas del contenido. El paquete de estado en sí no transmite X/Y. Mover/quitar un objeto después de la recepción no cambia la imagen; World.Clear lo restablece. Para las coordenadas actuales de una característica existente, use GetX/GetY.
- Las llamadas individuales no forman una instantánea atómica; el servidor puede actualizar el registro entre ellos. La igualdad serial no prueba una nueva respuesta específicamente a su consulta. laststatus sin paréntesis es un valor incorporado activo si el script no lo ha anulado con una variable; UO.LastStatus() es una función registrada.

<a name="entry-api-uo-laststatusy-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-laststatusy-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastStatusY();
UO.Print("LastStatusY: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusy-1-leer-el-último-valor---guión-directo"></a>
#### 1. Leer el último valor - guión directo

**Parámetros y flujo de ejecución:**

- El valor se lee una vez. Para serial, HEX conserva la notación hexadecimal conveniente; para la coordenada Convertir.ToString imprime el número. La llamada no selecciona un objeto.

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusy-2-consultar-estado-y-leer-datos-conocidos-función-de-script"></a>
#### 2. Consultar estado y leer datos conocidos: función de script

**Parámetros y flujo de ejecución:**

- asunto — serial self. 500 es una pausa en milisegundos, elegida solo a modo de ejemplo. No garantiza respuesta: se muestra el registro actual, que podría quedar antiguo o pertenecer a otro objeto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusy-3-ayudante-completo-readsavedstatus---clase-de-script"></a>
#### 3. Ayudante completo ReadSavedStatus - Clase de script

**Parámetros y flujo de ejecución:**

- expectedId - serial, saved in Main. The helper is fully defined below; -1 significa que la entrada seleccionada ya no existe y no es el resultado del comando en sí. La verificación antes/después reduce el riesgo de mezclar objetos, pero no garantiza la atomicidad al actualizar el mismo serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusy-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-laststatusy-uolaststatusy--uolaststatusy"></a>
#### `UO.LastStatusY()` — `UO.LastStatusY()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusY`](ES-Runtime-Helpers-B#helper-b61438d97552e9e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](ES-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastStatusY() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusY : bridge.GetY(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststepquseddoor"></a>

<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-firmas-de-c"></a>
<a name="entry-api-uo-laststepquseddoor-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? value);
```

Lee o cambia manualmente el indicador de intento de apertura de puerta del último comando StepQ.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-parámetros"></a>
<a name="entry-api-uo-laststepquseddoor-parámetros"></a>
### Parámetros

- `value` — Entero opcional. Exactamente este número se almacena con el argumento; sin argumento, se realiza la lectura.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-valor-devuelto"></a>
<a name="entry-api-uo-laststepquseddoor-valor-devuelto"></a>
### Valor devuelto

int: marca guardada. El StepQ habitual lo restablece a 0 y, con moveOpenDoor habilitado, escribe el resultado TryOpenDoorForStep: 1 si se detecta un intento, 0 en caso contrario. El formulario manual permite otros números. Esto no es un serial de puerta ni una confirmación de su apertura.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-comportamiento"></a>
<a name="entry-api-uo-laststepquseddoor-comportamiento"></a>
### Comportamiento

- El cheque no lee el estado de la puerta del servidor. La llamada alternativa OpenDoor no cambia la marca cero.
- Si StepQ falla antes de tiempo debido a la conexión/resistencia, el restablecimiento aún no se realiza, por lo que el valor anterior puede permanecer.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-scripts-independientes-de-c"></a>
<a name="entry-api-uo-laststepquseddoor-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-ejemplo-sencillo"></a>
<a name="entry-api-uo-laststepquseddoor-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-1-marca-de-lectura---guión-directo"></a>
<a name="entry-api-uo-laststepquseddoor-1-marca-de-lectura---guión-directo"></a>
#### 1. Marca de lectura - guión directo

**Parámetros y flujo de ejecución:**

- Sin argumentos, se lee el número almacenado.
- No lo use como ID para UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-2-restablecer-antes-de-intentar-un-paso-función-de-script"></a>
<a name="entry-api-uo-laststepquseddoor-2-restablecer-antes-de-intentar-un-paso-función-de-script"></a>
#### 2. Restablecer antes de intentar un paso: función de script

**Parámetros y flujo de ejecución:**

- value=0 borra la marca anterior. dirección=2 — E; ejecutar=false.
- El resultado de StepQ y la marca de la puerta tienen significados diferentes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-3-guardar-y-restaurar-marca-clase-de-secuencia-de-comandos"></a>
<a name="entry-api-uo-laststepquseddoor-3-guardar-y-restaurar-marca-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar y restaurar marca: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- anterior: valor guardado.
- La recuperación manual no realiza ninguna acción en la puerta.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-implementación-del-comando"></a>
<a name="entry-api-uo-laststepquseddoor-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
#### `UO.LastStepQUsedDoor()` — `UO.LastStepQUsedDoor()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
#### `UO.LastStepQUsedDoor(value)` — `UO.LastStepQUsedDoor(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-laststepquseddoor-uo-move"></a>


<a name="entry-api-uo-lasttarget"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttarget) · [Русский](RU-UO-Commands-21#entry-api-uo-lasttarget) · [English](EN-UO-Commands-17#entry-api-uo-lasttarget) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttarget) · [Français](FR-UO-Commands-18#entry-api-uo-lasttarget) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttarget) · [Español](ES-UO-Commands-18#entry-api-uo-lasttarget) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttarget) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttarget) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttarget)

<a name="entry-api-uo-lasttarget-uolasttarget"></a>
## UO.LastTarget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-lasttarget-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.LastTarget();
```

Lee serial del último objeto de destino guardado.

<a name="entry-api-uo-lasttarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-lasttarget-valor-devuelto"></a>
### Valor devuelto

int - serial/ID, no type y no bool. 0 significa la ausencia de un objetivo-objeto; terrestre y estático también tienen serial 0, aunque se pueden almacenar coordenadas. Se conservan todos los bits 32. Para verificar si hay un ID distinto de cero, use != 0, no > 0, o == true.

<a name="entry-api-uo-lasttarget-comportamiento"></a>
### Comportamiento

- Sin parámetros. No enciende la mira, no selecciona un nuevo objetivo, no ataca ni envía paquetes. LastTarget es diferente de LastAttack y LastStatus. La elección normal self no reemplaza el último objetivo; un ClientMarkChar explícito puede cambiarlo.
- En SetEntity se conserva la Entidad.X/Y conocida; para un artículo en un contenedor, estas podrían ser las coordenadas del contenido. SetLand/SetStatic guarda el mundo X/Y del punto seleccionado. El movimiento/eliminación posterior del objeto no cambia las coordenadas guardadas. Para la posición actual utilice GetX/GetY(serial).
- Clear y World.Clear grabación clara, incluso cuando se guardan los guiones. La incógnita serial en un escenario explícito no hereda las anteriores X/Y: se convierten en 0. Esto no garantiza que el destino exista en el servidor.
- Leer serial y X/Y mediante comandos separados no es atómico. Para el objeto de destino, LastTile almacena la red X/Y=65535; esta no es una posición de objeto guardada. Para tierra/estática LastTile(1)/(2) lea seleccionado X/Y. lasttarget sin paréntesis es un valor activo incorporado a menos que lo anule una variable.
- Llamadas World.Clear ClearWorldState: restablece la devolución de llamada activa, el objetivo guardado y el paquete de reproducción. Un reinicio normal guarda el historial. El TargetLast interno envía el paquete almacenado solo al destino del servidor activo; sin historial o para una devolución de llamada local, no envía nada y guarda el objetivo. Una devolución de llamada de un cliente activo recibe null una vez como cancelación: ClientTargetResponsePresent se convierte en 1 si la respuesta está vacía. Una selección completa no se notifica nuevamente.

<a name="entry-api-uo-lasttarget-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-lasttarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastTarget();
UO.Print("LastTarget: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttarget-1-leer-valor-almacenado---script-directo"></a>
#### 1. Leer valor almacenado - script directo

**Parámetros y flujo de ejecución:**

- el valor es el único resultado del comando; HEX muestra ID, Convertir.ToString es la coordenada. La llamada no selecciona nada.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-lasttarget-2-comparar-la-posición-guardada-y-la-actual-función-de-script"></a>
#### 2. Comparar la posición guardada y la actual: función de script

**Parámetros y flujo de ejecución:**

- id - guardado serial. Exists comprueba la presencia de un objeto antes de GetX/GetY. Las coordenadas guardadas y las actuales pueden diferir. Con serial=0 el ejemplo imprime el punto seleccionado, pero 0 en sí no prueba que el punto fue seleccionado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttarget-3-ayudante-completo-readtargetvalue---clase-de-script"></a>
#### 3. Ayudante completo ReadTargetValue - Clase de script

**Parámetros y flujo de ejecución:**

- mínimo/máximo especifica el rango aceptable del resultado del asistente, no los parámetros API. El asistente está completamente definido; -1 es su propia señal de estar fuera de rango. Para ID, el cheque almacena cualquier serial distinto de cero, incluido el bit más significativo, en lugar del rango.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-lasttarget-uolasttarget--uolasttarget"></a>
#### `UO.LastTarget()` — `UO.LastTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-943919f6cf2f615d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttargetx"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargetx) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargetx) · [English](EN-UO-Commands-17#entry-api-uo-lasttargetx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargetx) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargetx) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargetx) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargetx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargetx) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargetx) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargetx)

<a name="entry-api-uo-lasttargetx-uolasttargetx"></a>
## UO.LastTargetX

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-lasttargetx-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.LastTargetX();
```

Lee la coordenada X guardada cuando se seleccionó el último objetivo.

<a name="entry-api-uo-lasttargetx-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-lasttargetx-valor-devuelto"></a>
### Valor devuelto

int es la coordenada guardada de X, no un píxel de la pantalla. Antes/después de Borrar o para un objeto desconocido - 0; la coordenada real 0 también es aceptable. No es bool. Para tierra/estático también funciona con LastTarget()=0.

<a name="entry-api-uo-lasttargetx-comportamiento"></a>
### Comportamiento

- Sin parámetros. No enciende la mira, no selecciona un nuevo objetivo, no ataca ni envía paquetes. LastTarget es diferente de LastAttack y LastStatus. La elección normal self no reemplaza el último objetivo; un ClientMarkChar explícito puede cambiarlo.
- En SetEntity se conserva la Entidad.X/Y conocida; para un artículo en un contenedor, estas podrían ser las coordenadas del contenido. SetLand/SetStatic guarda el mundo X/Y del punto seleccionado. El movimiento/eliminación posterior del objeto no cambia las coordenadas guardadas. Para la posición actual utilice GetX/GetY(serial).
- Clear y World.Clear grabación clara, incluso cuando se guardan los guiones. La incógnita serial en un escenario explícito no hereda las anteriores X/Y: se convierten en 0. Esto no garantiza que el destino exista en el servidor.
- Leer serial y X/Y mediante comandos separados no es atómico. Para el objeto de destino, LastTile almacena la red X/Y=65535; esta no es una posición de objeto guardada. Para tierra/estática LastTile(1)/(2) lea seleccionado X/Y. lasttarget sin paréntesis es un valor activo incorporado a menos que lo anule una variable.
- Llamadas World.Clear ClearWorldState: restablece la devolución de llamada activa, el objetivo guardado y el paquete de reproducción. Un reinicio normal guarda el historial. El TargetLast interno envía el paquete almacenado solo al destino del servidor activo; sin historial o para una devolución de llamada local, no envía nada y guarda el objetivo. Una devolución de llamada de un cliente activo recibe null una vez como cancelación: ClientTargetResponsePresent se convierte en 1 si la respuesta está vacía. Una selección completa no se notifica nuevamente.

<a name="entry-api-uo-lasttargetx-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-lasttargetx-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastTargetX();
UO.Print("LastTargetX: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargetx-1-leer-valor-almacenado---script-directo"></a>
#### 1. Leer valor almacenado - script directo

**Parámetros y flujo de ejecución:**

- el valor es el único resultado del comando; HEX muestra ID, Convertir.ToString es la coordenada. La llamada no selecciona nada.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargetx-2-comparar-la-posición-guardada-y-la-actual-función-de-script"></a>
#### 2. Comparar la posición guardada y la actual: función de script

**Parámetros y flujo de ejecución:**

- id - guardado serial. Exists comprueba la presencia de un objeto antes de GetX/GetY. Las coordenadas guardadas y las actuales pueden diferir. Con serial=0 el ejemplo imprime el punto seleccionado, pero 0 en sí no prueba que el punto fue seleccionado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargetx-3-ayudante-completo-readtargetvalue---clase-de-script"></a>
#### 3. Ayudante completo ReadTargetValue - Clase de script

**Parámetros y flujo de ejecución:**

- mínimo/máximo especifica el rango aceptable del resultado del asistente, no los parámetros API. El asistente está completamente definido; -1 es su propia señal de estar fuera de rango. Para ID, el cheque almacena cualquier serial distinto de cero, incluido el bit más significativo, en lugar del rango.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetX();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargetx-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-lasttargetx-uolasttargetx--uolasttargetx"></a>
#### `UO.LastTargetX()` — `UO.LastTargetX()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetX`](ES-Runtime-Helpers-A#helper-a7aa0244cda16d72).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttargety"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargety) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargety) · [English](EN-UO-Commands-17#entry-api-uo-lasttargety) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargety) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargety) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargety) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargety) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargety) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargety) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargety)

<a name="entry-api-uo-lasttargety-uolasttargety"></a>
## UO.LastTargetY

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-lasttargety-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.LastTargetY();
```

Lee la coordenada Y guardada cuando se seleccionó el último objetivo.

<a name="entry-api-uo-lasttargety-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-lasttargety-valor-devuelto"></a>
### Valor devuelto

int es la coordenada guardada de Y, no un píxel de la pantalla. Antes/después de Borrar o para un objeto desconocido - 0; la coordenada real 0 también es aceptable. No es bool. Para tierra/estático también funciona con LastTarget()=0.

<a name="entry-api-uo-lasttargety-comportamiento"></a>
### Comportamiento

- Sin parámetros. No enciende la mira, no selecciona un nuevo objetivo, no ataca ni envía paquetes. LastTarget es diferente de LastAttack y LastStatus. La elección normal self no reemplaza el último objetivo; un ClientMarkChar explícito puede cambiarlo.
- En SetEntity se conserva la Entidad.X/Y conocida; para un artículo en un contenedor, estas podrían ser las coordenadas del contenido. SetLand/SetStatic guarda el mundo X/Y del punto seleccionado. El movimiento/eliminación posterior del objeto no cambia las coordenadas guardadas. Para la posición actual utilice GetX/GetY(serial).
- Clear y World.Clear grabación clara, incluso cuando se guardan los guiones. La incógnita serial en un escenario explícito no hereda las anteriores X/Y: se convierten en 0. Esto no garantiza que el destino exista en el servidor.
- Leer serial y X/Y mediante comandos separados no es atómico. Para el objeto de destino, LastTile almacena la red X/Y=65535; esta no es una posición de objeto guardada. Para tierra/estática LastTile(1)/(2) lea seleccionado X/Y. lasttarget sin paréntesis es un valor activo incorporado a menos que lo anule una variable.
- Llamadas World.Clear ClearWorldState: restablece la devolución de llamada activa, el objetivo guardado y el paquete de reproducción. Un reinicio normal guarda el historial. El TargetLast interno envía el paquete almacenado solo al destino del servidor activo; sin historial o para una devolución de llamada local, no envía nada y guarda el objetivo. Una devolución de llamada de un cliente activo recibe null una vez como cancelación: ClientTargetResponsePresent se convierte en 1 si la respuesta está vacía. Una selección completa no se notifica nuevamente.

<a name="entry-api-uo-lasttargety-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-lasttargety-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastTargetY();
UO.Print("LastTargetY: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargety-1-leer-valor-almacenado---script-directo"></a>
#### 1. Leer valor almacenado - script directo

**Parámetros y flujo de ejecución:**

- el valor es el único resultado del comando; HEX muestra ID, Convertir.ToString es la coordenada. La llamada no selecciona nada.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargety-2-comparar-la-posición-guardada-y-la-actual-función-de-script"></a>
#### 2. Comparar la posición guardada y la actual: función de script

**Parámetros y flujo de ejecución:**

- id - guardado serial. Exists comprueba la presencia de un objeto antes de GetX/GetY. Las coordenadas guardadas y las actuales pueden diferir. Con serial=0 el ejemplo imprime el punto seleccionado, pero 0 en sí no prueba que el punto fue seleccionado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargety-3-ayudante-completo-readtargetvalue---clase-de-script"></a>
#### 3. Ayudante completo ReadTargetValue - Clase de script

**Parámetros y flujo de ejecución:**

- mínimo/máximo especifica el rango aceptable del resultado del asistente, no los parámetros API. El asistente está completamente definido; -1 es su propia señal de estar fuera de rango. Para ID, el cheque almacena cualquier serial distinto de cero, incluido el bit más significativo, en lugar del rango.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargety-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-lasttargety-uolasttargety--uolasttargety"></a>
#### `UO.LastTargetY()` — `UO.LastTargetY()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetY`](ES-Runtime-Helpers-1#helper-15518b60f8a79430).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttile"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttile) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttile) · [English](EN-UO-Commands-17#entry-api-uo-lasttile) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttile) · [Français](FR-UO-Commands-18#entry-api-uo-lasttile) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttile) · [Español](ES-UO-Commands-18#entry-api-uo-lasttile) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttile) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttile) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttile)

<a name="entry-api-uo-lasttile-uolasttile"></a>
## UO.LastTile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-lasttile-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.LastTile();
int UO.LastTile(object? index);
```

Lee el último destino de mosaico guardado.

<a name="entry-api-uo-lasttile-parámetros"></a>
### Parámetros

- `index` - Opcional int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Fuera de rango - 0. Sin índice, se devuelve la fila de todo el registro.

<a name="entry-api-uo-lasttile-valor-devuelto"></a>
### Valor devuelto

Sin argumentos string "graphic X Y Z" con campos decimales; con índice - int de un campo. La entrada faltante/corta se rellena con ceros.

<a name="entry-api-uo-lasttile-comportamiento"></a>
### Comportamiento

- NormalizeLastTile completa los campos que faltan hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una graphic/coordenada real o ningún campo.
- El comando solo lee el destino del mosaico guardado; no crea un objetivo y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de presencia de registros separada.

<a name="entry-api-uo-lasttile-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-lasttile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastTile();
UO.Print("LastTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttile-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el último destino de mosaico guardado.

```csharp
UO.Print(UO.LastTile());
```

<a name="entry-api-uo-lasttile-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- NormalizeLastTile completa los campos que faltan hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una graphic/coordenada real o ningún campo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

<a name="entry-api-uo-lasttile-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El comando solo lee el destino del mosaico guardado; no crea un objetivo y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de presencia de registros separada.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttile-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-lasttile-uolasttile--uolasttile"></a>
#### `UO.LastTile()` — `UO.LastTile()`

**Parámetros:** Sin parámetros.

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](ES-Runtime-Helpers-E#helper-ef038c5ed03de882).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](ES-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](ES-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```

<a name="entry-api-uo-lasttile-uolasttileindex--uolasttileany"></a>
#### `UO.LastTile(index)` — `UO.LastTile(Any)`

**Parámetros:** `index` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](ES-Runtime-Helpers-A#helper-a1e741a1e7ef9294).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](ES-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge?.LastTile())`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastTile(InjectionValue index)

        {

            var i = NumberConversions.ToInt(index);

            if (i < 0 || i > 3)

                return 0;



            return NormalizeLastTile(bridge?.LastTile())[i];



        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-launch"></a>

[Українська](UO-Commands-22#entry-api-uo-launch) · [Русский](RU-UO-Commands-22#entry-api-uo-launch) · [English](EN-UO-Commands-17#entry-api-uo-launch) · [Deutsch](DE-UO-Commands-18#entry-api-uo-launch) · [Français](FR-UO-Commands-18#entry-api-uo-launch) · [Italiano](IT-UO-Commands-18#entry-api-uo-launch) · [Español](ES-UO-Commands-18#entry-api-uo-launch) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-launch) · [日本語](JA-UO-Commands-20#entry-api-uo-launch) · [한국어](KO-UO-Commands-18#entry-api-uo-launch)

<a name="entry-api-uo-launch-uolaunch"></a>
## UO.Launch

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-launch-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Launch(object? file);
int UO.Launch(object? file, object? parameters);
int UO.Launch(object? file, object? parameters, object? workingDirectory);
int UO.Launch(object? file, object? parameters, object? workingDirectory, object? hidden);
```

<a name="entry-api-uo-launch-parámetros"></a>
### Parámetros

- `file` — Ruta/nombre obligatorio del programa o documento; convertido a texto, se eliminan los espacios exteriores. Un valor vacío da 0 y un mensaje de error. Para seleccionar el programa exacto, utilice la ruta completa; No es necesario agregar comillas externas al archivo.
- `workingDirectory` — Carpeta de trabajo opcional del proceso. Si hay una omisión o una línea vacía, se toma la carpeta del script actual. Si el tiempo de ejecución no tiene dicha carpeta, bridge usa la carpeta de trabajo actual del cliente. Esta no siempre es la carpeta del juego o la carpeta del cliente EXE.
- `hidden`: valor booleano opcional, predeterminado false. true desactiva la apertura a través del shell del sistema operativo y solicita el inicio sin una ventana de consola; necesitas un archivo ejecutable. false permite asociaciones de documentos. El programa GUI todavía puede mostrar su ventana.

<a name="entry-api-uo-launch-valor-devuelto"></a>
### Valor devuelto

int: 1 (true) si Process.Start devolvió un objeto de proceso; en caso contrario 0 (false). En C# verifique resultado == 1 o resultado!= 0; int no se puede comparar directamente con true. Esto no es PID, un código de salida ni una confirmación de finalización del trabajo. Si se produce una excepción, se genera un error y se devuelve 0. Al abrir un documento a través de un programa que ya se está ejecutando, el sistema operativo a veces no devuelve un nuevo proceso: 0 en este caso no prueba que el documento no se abrió.

<a name="entry-api-uo-launch-comportamiento"></a>
### Comportamiento

- Sólo se permiten sobrecargas de uno a cuatro argumentos, en el orden especificado. Para especificar oculto y dejar la carpeta de trabajo predeterminada, pase una cadena vacía como tercer argumento. Las conversiones de archivo/parámetros/workingDirectory a texto no verifican la existencia del archivo de antemano.
- La carpeta predeterminada está determinada por el script que se está ejecutando actualmente. Con oculto=true la ruta relativa del programa se compara primero con workingDirectory. La búsqueda parcial de nombres de sistema operativo y las asociaciones son específicas del sistema; la ruta completa elimina la ambigüedad. Si la carpeta o el programa de trabajo no está disponible, es posible que el inicio falle.
- El proceso externo se ejecuta de forma independiente. Launch no espera a que se complete, no lee stdout/stderr y no lo finaliza cuando se detiene el script. true para oculto es una solicitud de un método de inicio y no una garantía de la invisibilidad de ninguna ventana. El objeto Proceso se libera después de la solicitud; el programa en ejecución continúa ejecutándose.

<a name="entry-api-uo-launch-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-launch-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Launch("loot-report.txt");
UO.Print("Launch: " + Convert.ToString(result));
```

<a name="entry-api-uo-launch-1-abra-un-informe-de-minería-listo-para-usar-guión-directo"></a>
#### 1. Abra un informe de minería listo para usar: guión directo

**Parámetros y flujo de ejecución:**

- Coloque el botín-report.txt existente junto al script. El sistema operativo lo abre con la aplicación asignada al .txt. Main devuelve el resultado de la solicitud Launch, no el contenido del informe ni la confirmación de que se leyó.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

<a name="entry-api-uo-launch-2-pasar-ruta-con-espacios-al-editor---función-de-script"></a>
#### 2. Pasar ruta con espacios al editor - función de script

**Parámetros y flujo de ejecución:**

- La carpeta y el informe deben existir; reemplázalos por los tuyos propios. Chr(34) incluye la ruta completa del informe entre comillas dobles dentro de los argumentos. notepad.exe debe ser accesible para el sistema. false habilita la ventana del editor normal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-launch-3-prepare-una-lista-de-registros-locales-sin-una-ventana-de-consola-clase-de-script"></a>
#### 3. Prepare una lista de registros locales sin una ventana de consola: clase de script

**Parámetros y flujo de ejecución:**

- El ejemplo de Windows ejecuta el cmd.exe integrado. En la carpeta del script, se crea o se sobrescribe log-files.txt con una lista de *.logs. Un tercer argumento vacío guarda la carpeta del script, true oculta la consola. true desde Principal significa solo iniciar: es posible que el archivo aún no esté listo y la ausencia de *.log o un error de utilidad no cambia el resultado ya obtenido Launch.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-launch-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-launch-uolaunchfile--uolaunchany"></a>
#### `UO.Launch(file)` — `UO.Launch(Any)`

**Parámetros:** `file` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](ES-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](ES-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters--uolaunchanyany"></a>
#### `UO.Launch(file, parameters)` — `UO.Launch(Any,Any)`

**Parámetros:** `file` (Any), `parameters` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](ES-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](ES-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory--uolaunchanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory)` — `UO.Launch(Any,Any,Any)`

**Parámetros:** `file` (Any), `parameters` (Any), `workingDirectory` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](ES-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](ES-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory-hidden--uolaunchanyanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory, hidden)` — `UO.Launch(Any,Any,Any,Any)`

**Parámetros:** `file` (Any), `parameters` (Any), `workingDirectory` (Any), `hidden` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](ES-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](ES-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-life"></a>

[Українська](UO-Commands-22#entry-api-uo-life) · [Русский](RU-UO-Commands-22#entry-api-uo-life) · [English](EN-UO-Commands-17#entry-api-uo-life) · [Deutsch](DE-UO-Commands-18#entry-api-uo-life) · [Français](FR-UO-Commands-18#entry-api-uo-life) · [Italiano](IT-UO-Commands-18#entry-api-uo-life) · [Español](ES-UO-Commands-18#entry-api-uo-life) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-life) · [日本語](JA-UO-Commands-20#entry-api-uo-life) · [한국어](KO-UO-Commands-18#entry-api-uo-life)

<a name="entry-api-uo-life-uolife"></a>
## UO.Life

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-life-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.Life();
```

Lee el estado actual del modelo local.

<a name="entry-api-uo-life-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-life-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo Hits, no el porcentaje ni bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="entry-api-uo-life-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="entry-api-uo-life-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-life-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.Life();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-life-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="entry-api-uo-life-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Life();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-life-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- Este nombre no tiene forma con ID. ReadValue sin parámetros lee self; las dos llamadas están separadas por UO.Wait(1000). La comparación de dos instantáneas puede pasar por alto cambios intermedios.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Life();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-life-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-life-uolife--uolife"></a>
#### `UO.Life()` — `UO.Life()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a186b54dc25a72ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ES-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "life": return new InjectionValue(bridge.GetHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-light"></a>

[Українська](UO-Commands-22#entry-api-uo-light) · [Русский](RU-UO-Commands-22#entry-api-uo-light) · [English](EN-UO-Commands-17#entry-api-uo-light) · [Deutsch](DE-UO-Commands-18#entry-api-uo-light) · [Français](FR-UO-Commands-18#entry-api-uo-light) · [Italiano](IT-UO-Commands-18#entry-api-uo-light) · [Español](ES-UO-Commands-18#entry-api-uo-light) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-light) · [日本語](JA-UO-Commands-20#entry-api-uo-light) · [한국어](KO-UO-Commands-18#entry-api-uo-light)

<a name="entry-api-uo-light-uolight"></a>
## UO.Light

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-light-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Light();
void UO.Light(object? value);
```

Establece localmente la iluminación general del cliente.

<a name="entry-api-uo-light-parámetros"></a>
### Parámetros

- `value` — Entero opcional: 0..30, limitado a este rango. La forma sin argumentos utiliza 0; Esto es una escritura, no una lectura.

<a name="entry-api-uo-light-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-light-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna Light.Overall y Light.RealOverall un valor de byte limitado.
- No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.

<a name="entry-api-uo-light-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-light-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="entry-api-uo-light-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Establece localmente la iluminación general del cliente.

```csharp
UO.Light();
```

<a name="entry-api-uo-light-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna Light.Overall y Light.RealOverall un valor de byte limitado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Light(15);
    return null;
}
```

<a name="entry-api-uo-light-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-light-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-light-uolight--uolight"></a>
#### `UO.Light()` — `UO.Light()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](ES-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a name="entry-api-uo-light-uolightvalue--uolightany"></a>
#### `UO.Light(value)` — `UO.Light(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](ES-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linecount"></a>

[Українська](UO-Commands-22#entry-api-uo-linecount) · [Русский](RU-UO-Commands-22#entry-api-uo-linecount) · [English](EN-UO-Commands-17#entry-api-uo-linecount) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linecount) · [Français](FR-UO-Commands-18#entry-api-uo-linecount) · [Italiano](IT-UO-Commands-18#entry-api-uo-linecount) · [Español](ES-UO-Commands-18#entry-api-uo-linecount) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linecount) · [日本語](JA-UO-Commands-20#entry-api-uo-linecount) · [한국어](KO-UO-Commands-19#entry-api-uo-linecount)

<a name="entry-api-uo-linecount-uolinecount"></a>
## UO.LineCount

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-linecount-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LineCount();
```

Lee el número de filas coincidentes de la última búsqueda.

<a name="entry-api-uo-linecount-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-linecount-valor-devuelto"></a>
### Valor devuelto

int es el número de registros coincidentes en la última área marcada. 0 si no hay coincidencias; para newestOnly=true no más de 1. Este no es el número de líneas en todo el registro, ni el número de apariciones de una subcadena en un mensaje, ni la posición del texto encontrado.

<a name="entry-api-uo-linecount-comportamiento"></a>
### Comportamiento

- La búsqueda tiene en cuenta el límite, el tiempo, serial, hue y un argumento SetJournalLine. Directo Journal/GetJournal no vuelve a calcular el contador. La limpieza lo restablece. El contador pertenece al puente del script actual.

<a name="entry-api-uo-linecount-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-linecount-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LineCount();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linecount-1-todos-los-partidos-son-guión-directo"></a>
#### 1. Todos los partidos son guión directo.

**Parámetros y flujo de ejecución:**

- Busca sin límite y regístrate. Se cuentan las líneas, no el número de minerales dentro de la línea.
- resultado — posición más 1; fósforos: una cantidad separada.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

<a name="entry-api-uo-linecount-2-las-coincidencias-entre-las-últimas-diez-líneas-son-función-del-guión"></a>
#### 2. Las coincidencias entre las últimas diez líneas son función del guión.

**Parámetros y flujo de ejecución:**

- 10 — número máximo de líneas a comprobar; Se tiene en cuenta el caso.
- El recuento puede oscilar entre 0 y 10, incluso si hay muchas más coincidencias antiguas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

<a name="entry-api-uo-linecount-3-búsqueda-de-finalización-anticipada-clase-de-secuencia-de-comandos"></a>
#### 3. Búsqueda de finalización anticipada: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- serial/color=-1, time=0/0: los filtros están deshabilitados. true detiene la búsqueda en la primera línea coincidente.
- checkedMatches es igual a 0 o 1 y no indica el número total de coincidencias en todo el registro.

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linecount-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-linecount-uolinecount--uolinecount"></a>
#### `UO.LineCount()` — `UO.LineCount()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-72b8d5fc64d5e7f5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](ES-Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lineid"></a>

[Українська](UO-Commands-22#entry-api-uo-lineid) · [Русский](RU-UO-Commands-22#entry-api-uo-lineid) · [English](EN-UO-Commands-17#entry-api-uo-lineid) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lineid) · [Français](FR-UO-Commands-18#entry-api-uo-lineid) · [Italiano](IT-UO-Commands-18#entry-api-uo-lineid) · [Español](ES-UO-Commands-18#entry-api-uo-lineid) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lineid) · [日本語](JA-UO-Commands-20#entry-api-uo-lineid) · [한국어](KO-UO-Commands-19#entry-api-uo-lineid)

<a name="entry-api-uo-lineid-uolineid"></a>
## UO.LineID

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-lineid-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LineID();
```

Devuelve el número serial del autor de la entrada de diario seleccionada.

<a name="entry-api-uo-lineid-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-lineid-valor-devuelto"></a>
### Valor devuelto

int - 32-bit serial del autor. No hay elección - 0. El bit más significativo puede resultar en un número negativo debido al signo int; GetFoundedTextSerial conserva la representación hexadecimal completa. Esto no es graphic/type.

<a name="entry-api-uo-lineid-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Getter no ejecuta una búsqueda ni selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.

<a name="entry-api-uo-lineid-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-lineid-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LineID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lineid-1-leer-campo-después-de-la-búsqueda---script-directo"></a>
#### 1. Leer campo después de la búsqueda - script directo

**Parámetros y flujo de ejecución:**

- aviso: un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- int - 32-bit serial del autor. No hay elección - 0. El bit más significativo puede resultar en un número negativo debido al signo int; GetFoundedTextSerial conserva la representación hexadecimal completa. Esto no es graphic/type.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineID();
    UO.Print("Speaker serial: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-2-leer-campo-de-una-línea-específica---función-de-script"></a>
#### 2. Leer campo de una línea específica - función de script

**Parámetros y flujo de ejecución:**

- Journal(0) selecciona una nueva entrada. El índice y el valor se leen hasta Print.
- La verificación del índice le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineID();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-3-guardar-campo-antes-de-la-siguiente-búsqueda-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar campo antes de la siguiente búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La primera búsqueda selecciona el éxito, la segunda reemplaza o restablece la selección. guardado ya contiene una copia del campo requerido.
- La var guardada no cambia con nuevas búsquedas, limpiezas o mensajes.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineID();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lineid-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-lineid-uolineid--uolineid"></a>
#### `UO.LineID()` — `UO.LineID()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-bb547dc37a78e6a8).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lineindex"></a>

[Українська](UO-Commands-22#entry-api-uo-lineindex) · [Русский](RU-UO-Commands-22#entry-api-uo-lineindex) · [English](EN-UO-Commands-17#entry-api-uo-lineindex) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lineindex) · [Français](FR-UO-Commands-19#entry-api-uo-lineindex) · [Italiano](IT-UO-Commands-18#entry-api-uo-lineindex) · [Español](ES-UO-Commands-18#entry-api-uo-lineindex) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lineindex) · [日本語](JA-UO-Commands-20#entry-api-uo-lineindex) · [한국어](KO-UO-Commands-19#entry-api-uo-lineindex)

<a name="entry-api-uo-lineindex-uolineindex"></a>
## UO.LineIndex

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-lineindex-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LineIndex();
```

Devuelve el índice actual de la entrada seleccionada, si todavía está almacenado en el registro.

<a name="entry-api-uo-lineindex-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-lineindex-valor-devuelto"></a>
### Valor devuelto

int es el índice actual de 0 (fila más nueva). -1 significa que no hay opción o que la entrada seleccionada ya ha sido eliminada/anulada. Este no es el resultado de InJournal: no es necesario restar 1 del índice.

<a name="entry-api-uo-lineindex-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- El índice se vuelve a calcular en función de la identidad del registro. Los nuevos mensajes lo aumentan. El antiguo índice almacenado no es constante ID; para texto, GetFoundedText es más seguro.

<a name="entry-api-uo-lineindex-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-lineindex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LineIndex();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lineindex-1-índice-del-registro-encontrado---guión-directo"></a>
#### 1. Índice del registro encontrado - guión directo

**Parámetros y flujo de ejecución:**

- Getter sin argumentos lee la selección del script actual. 0 — nueva línea, -1 — ninguna línea en el búfer actual.
- El texto se toma de la entrada guardada para que los mensajes nuevos no lo reemplacen.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.LineIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineindex-2-comprobar-lectura-directa-función-de-secuencia-de-comandos"></a>
#### 2. Comprobar lectura directa: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Journal(0) selecciona la última entrada; la verificación excluye un registro vacío.
- Se permite texto vacío para una entrada válida.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    if (Truth(UO.LineIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineindex-3-actualizar-índice-después-de-esperar-clase-de-secuencia-de-comandos"></a>
#### 3. Actualizar índice después de esperar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Esperar 100 ms permite que lleguen nuevos mensajes. después encuentra la misma entrada nuevamente.
- después puede aumentar o convertirse en -1 cuando se elimina; GetFoundedText todavía contiene el texto guardado.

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.LineIndex();
            UO.Wait(100);
            var after = UO.LineIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lineindex-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-lineindex-uolineindex--uolineindex"></a>
#### `UO.LineIndex()` — `UO.LineIndex()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-e2d002807cd83e19).
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](ES-Runtime-Helpers-7#helper-79dc02fd3f22786f): `GetFoundedTextIndex()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linemsgtype"></a>

[Українська](UO-Commands-22#entry-api-uo-linemsgtype) · [Русский](RU-UO-Commands-22#entry-api-uo-linemsgtype) · [English](EN-UO-Commands-17#entry-api-uo-linemsgtype) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linemsgtype) · [Français](FR-UO-Commands-19#entry-api-uo-linemsgtype) · [Italiano](IT-UO-Commands-18#entry-api-uo-linemsgtype) · [Español](ES-UO-Commands-18#entry-api-uo-linemsgtype) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linemsgtype) · [日本語](JA-UO-Commands-20#entry-api-uo-linemsgtype) · [한국어](KO-UO-Commands-19#entry-api-uo-linemsgtype)

<a name="entry-api-uo-linemsgtype-uolinemsgtype"></a>
## UO.LineMsgType

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-linemsgtype-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LineMsgType();
```

Devuelve el tipo de mensaje de red de la entrada de registro seleccionada.

<a name="entry-api-uo-linemsgtype-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-linemsgtype-valor-devuelto"></a>
### Valor devuelto

int - código MessageType: 0 Regular, 1 Sistema, 2 Emote, 3 Limit3Spell, 6 Etiqueta, 7 Enfoque, 8 Susurro, 9 Gritar, 10 Hechizo, 13 Gremio, 14 Alianza, 15 Comando, 16 GmChat, 192 Codificado, 255 Partido. No hay elección 0. Estos son los códigos Clásicos UO; no los reemplace con números diferentes de ejemplos de terceros.

<a name="entry-api-uo-linemsgtype-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Getter no ejecuta una búsqueda ni selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.

<a name="entry-api-uo-linemsgtype-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-linemsgtype-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LineMsgType();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linemsgtype-1-leer-campo-después-de-la-búsqueda---script-directo"></a>
#### 1. Leer campo después de la búsqueda - script directo

**Parámetros y flujo de ejecución:**

- aviso: un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- int - código MessageType: 0 Regular, 1 Sistema, 2 Emote, 3 Limit3Spell, 6 Etiqueta, 7 Enfoque, 8 Susurro, 9 Gritar, 10 Hechizo, 13 Gremio, 14 Alianza, 15 Comando, 16 GmChat, 192 Codificado, 255 Partido. No hay elección 0. Estos son los códigos Clásicos UO; no los reemplace con números diferentes de ejemplos de terceros.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineMsgType();
    UO.Print("Message type: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linemsgtype-2-leer-campo-de-una-línea-específica---función-de-script"></a>
#### 2. Leer campo de una línea específica - función de script

**Parámetros y flujo de ejecución:**

- Journal(0) selecciona una nueva entrada. El índice y el valor se leen hasta Print.
- La verificación del índice le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineMsgType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linemsgtype-3-guardar-campo-antes-de-la-siguiente-búsqueda-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar campo antes de la siguiente búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La primera búsqueda selecciona el éxito, la segunda reemplaza o restablece la selección. guardado ya contiene una copia del campo requerido.
- La var guardada no cambia con nuevas búsquedas, limpiezas o mensajes.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineMsgType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linemsgtype-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-linemsgtype-uolinemsgtype--uolinemsgtype"></a>
#### `UO.LineMsgType()` — `UO.LineMsgType()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a7a56a0cf5b45d41).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linename"></a>

[Українська](UO-Commands-22#entry-api-uo-linename) · [Русский](RU-UO-Commands-22#entry-api-uo-linename) · [English](EN-UO-Commands-17#entry-api-uo-linename) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linename) · [Français](FR-UO-Commands-19#entry-api-uo-linename) · [Italiano](IT-UO-Commands-18#entry-api-uo-linename) · [Español](ES-UO-Commands-18#entry-api-uo-linename) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linename) · [日本語](JA-UO-Commands-20#entry-api-uo-linename) · [한국어](KO-UO-Commands-19#entry-api-uo-linename)

<a name="entry-api-uo-linename-uolinename"></a>
## UO.LineName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-linename-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LineName();
```

Devuelve el nombre del autor de la entrada del diario seleccionada.

<a name="entry-api-uo-linename-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-linename-valor-devuelto"></a>
### Valor devuelto

string — nombre del autor de la entrada seleccionada, por ejemplo, nombre del sistema o del personaje; cadena vacía sin selección/sin nombre. Un nombre no garantiza la singularidad de un personaje.

<a name="entry-api-uo-linename-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Getter no ejecuta una búsqueda ni selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.

<a name="entry-api-uo-linename-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-linename-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LineName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linename-1-leer-campo-después-de-la-búsqueda---script-directo"></a>
#### 1. Leer campo después de la búsqueda - script directo

**Parámetros y flujo de ejecución:**

- aviso: un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- string — nombre del autor de la entrada seleccionada, por ejemplo, nombre del sistema o del personaje; cadena vacía sin selección/sin nombre. Un nombre no garantiza la singularidad de un personaje.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineName();
    UO.Print("Speaker: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linename-2-leer-campo-de-una-línea-específica---función-de-script"></a>
#### 2. Leer campo de una línea específica - función de script

**Parámetros y flujo de ejecución:**

- Journal(0) selecciona una nueva entrada. El índice y el valor se leen hasta Print.
- La verificación del índice le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineName();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linename-3-guardar-campo-antes-de-la-siguiente-búsqueda-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar campo antes de la siguiente búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La primera búsqueda selecciona el éxito, la segunda reemplaza o restablece la selección. guardado ya contiene una copia del campo requerido.
- La var guardada no cambia con nuevas búsquedas, limpiezas o mensajes.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineName();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linename-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-linename-uolinename--uolinename"></a>
#### `UO.LineName()` — `UO.LineName()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-593d5eb131733ee0).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetextcolor"></a>

[Українська](UO-Commands-22#entry-api-uo-linetextcolor) · [Русский](RU-UO-Commands-22#entry-api-uo-linetextcolor) · [English](EN-UO-Commands-17#entry-api-uo-linetextcolor) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetextcolor) · [Français](FR-UO-Commands-19#entry-api-uo-linetextcolor) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetextcolor) · [Español](ES-UO-Commands-18#entry-api-uo-linetextcolor) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetextcolor) · [日本語](JA-UO-Commands-20#entry-api-uo-linetextcolor) · [한국어](KO-UO-Commands-19#entry-api-uo-linetextcolor)

<a name="entry-api-uo-linetextcolor-uolinetextcolor"></a>
## UO.LineTextColor

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-linetextcolor-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LineTextColor();
```

Devuelve el color numérico de la entrada de registro seleccionada.

<a name="entry-api-uo-linetextcolor-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-linetextcolor-valor-devuelto"></a>
### Valor devuelto

int - UO hue de la entrada seleccionada (0…65535); no hay elección 0. El cero es aceptable como color. Este no es el RGB o ID del autor.

<a name="entry-api-uo-linetextcolor-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Getter no ejecuta una búsqueda ni selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.

<a name="entry-api-uo-linetextcolor-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-linetextcolor-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LineTextColor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetextcolor-1-leer-campo-después-de-la-búsqueda---script-directo"></a>
#### 1. Leer campo después de la búsqueda - script directo

**Parámetros y flujo de ejecución:**

- aviso: un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- int - UO hue de la entrada seleccionada (0…65535); no hay elección 0. El cero es aceptable como color. Este no es el RGB o ID del autor.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTextColor();
    UO.Print("Hue: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextcolor-2-leer-campo-de-una-línea-específica---función-de-script"></a>
#### 2. Leer campo de una línea específica - función de script

**Parámetros y flujo de ejecución:**

- Journal(0) selecciona una nueva entrada. El índice y el valor se leen hasta Print.
- La verificación del índice le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTextColor();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextcolor-3-guardar-campo-antes-de-la-siguiente-búsqueda-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar campo antes de la siguiente búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La primera búsqueda selecciona el éxito, la segunda reemplaza o restablece la selección. guardado ya contiene una copia del campo requerido.
- La var guardada no cambia con nuevas búsquedas, limpiezas o mensajes.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTextColor();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetextcolor-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-linetextcolor-uolinetextcolor--uolinetextcolor"></a>
#### `UO.LineTextColor()` — `UO.LineTextColor()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-6d0780633fdeb8be).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linetextcolor":

                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetextfont"></a>

[Українська](UO-Commands-22#entry-api-uo-linetextfont) · [Русский](RU-UO-Commands-22#entry-api-uo-linetextfont) · [English](EN-UO-Commands-17#entry-api-uo-linetextfont) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetextfont) · [Français](FR-UO-Commands-19#entry-api-uo-linetextfont) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetextfont) · [Español](ES-UO-Commands-18#entry-api-uo-linetextfont) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetextfont) · [日本語](JA-UO-Commands-20#entry-api-uo-linetextfont) · [한국어](KO-UO-Commands-19#entry-api-uo-linetextfont)

<a name="entry-api-uo-linetextfont-uolinetextfont"></a>
## UO.LineTextFont

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-linetextfont-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LineTextFont();
```

Devuelve la fuente de la entrada de registro seleccionada.

<a name="entry-api-uo-linetextfont-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-linetextfont-valor-devuelto"></a>
### Valor devuelto

int — UO fuente ID del registro seleccionado (0…255 en el cliente); no hay elección 0. Esta es la fuente del juego ID, no el tamaño de fuente IDE.

<a name="entry-api-uo-linetextfont-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Getter no ejecuta una búsqueda ni selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.

<a name="entry-api-uo-linetextfont-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-linetextfont-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LineTextFont();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetextfont-1-leer-campo-después-de-la-búsqueda---script-directo"></a>
#### 1. Leer campo después de la búsqueda - script directo

**Parámetros y flujo de ejecución:**

- aviso: un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- int — UO fuente ID del registro seleccionado (0…255 en el cliente); no hay elección 0. Esta es la fuente del juego ID, no el tamaño de fuente IDE.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTextFont();
    UO.Print("Font ID: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextfont-2-leer-campo-de-una-línea-específica---función-de-script"></a>
#### 2. Leer campo de una línea específica - función de script

**Parámetros y flujo de ejecución:**

- Journal(0) selecciona una nueva entrada. El índice y el valor se leen hasta Print.
- La verificación del índice le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTextFont();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextfont-3-guardar-campo-antes-de-la-siguiente-búsqueda-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar campo antes de la siguiente búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La primera búsqueda selecciona el éxito, la segunda reemplaza o restablece la selección. guardado ya contiene una copia del campo requerido.
- La var guardada no cambia con nuevas búsquedas, limpiezas o mensajes.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTextFont();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetextfont-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-linetextfont-uolinetextfont--uolinetextfont"></a>
#### `UO.LineTextFont()` — `UO.LineTextFont()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-8a3e7a99e0656c67).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetime"></a>

[Українська](UO-Commands-22#entry-api-uo-linetime) · [Русский](RU-UO-Commands-22#entry-api-uo-linetime) · [English](EN-UO-Commands-17#entry-api-uo-linetime) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetime) · [Français](FR-UO-Commands-19#entry-api-uo-linetime) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetime) · [Español](ES-UO-Commands-18#entry-api-uo-linetime) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetime) · [日本語](JA-UO-Commands-20#entry-api-uo-linetime) · [한국어](KO-UO-Commands-19#entry-api-uo-linetime)

<a name="entry-api-uo-linetime-uolinetime"></a>
## UO.LineTime

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-linetime-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LineTime();
```

Devuelve la marca de tiempo del calendario de la entrada de registro seleccionada.

<a name="entry-api-uo-linetime-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-linetime-valor-devuelto"></a>
### Valor devuelto

double — OLE Automatización Date, número de días desde 30.12.1899, la parte fraccionaria especifica la hora del día. No hay elección 0. No son milisegundos de Now() ni una marca de tiempo completa de Unix. La diferencia de dos de esas marcas se multiplica por 86400000 durante milisegundos.

<a name="entry-api-uo-linetime-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Getter no ejecuta una búsqueda ni selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.

<a name="entry-api-uo-linetime-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-linetime-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LineTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetime-1-leer-campo-después-de-la-búsqueda---script-directo"></a>
#### 1. Leer campo después de la búsqueda - script directo

**Parámetros y flujo de ejecución:**

- aviso: un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- double — OLE Automatización Date, número de días desde 30.12.1899, la parte fraccionaria especifica la hora del día. No hay elección 0. No son milisegundos de Now() ni una marca de tiempo completa de Unix. La diferencia de dos de esas marcas se multiplica por 86400000 durante milisegundos.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTime();
    UO.Print("OLE date: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetime-2-leer-campo-de-una-línea-específica---función-de-script"></a>
#### 2. Leer campo de una línea específica - función de script

**Parámetros y flujo de ejecución:**

- Journal(0) selecciona una nueva entrada. El índice y el valor se leen hasta Print.
- La verificación del índice le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTime();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetime-3-guardar-campo-antes-de-la-siguiente-búsqueda-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar campo antes de la siguiente búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La primera búsqueda selecciona el éxito, la segunda reemplaza o restablece la selección. guardado ya contiene una copia del campo requerido.
- La var guardada no cambia con nuevas búsquedas, limpiezas o mensajes.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTime();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetime-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-linetime-uolinetime--uolinetime"></a>
#### `UO.LineTime()` — `UO.LineTime()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-0255997a1657c575).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetype"></a>

[Українська](UO-Commands-22#entry-api-uo-linetype) · [Русский](RU-UO-Commands-22#entry-api-uo-linetype) · [English](EN-UO-Commands-17#entry-api-uo-linetype) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetype) · [Français](FR-UO-Commands-19#entry-api-uo-linetype) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetype) · [Español](ES-UO-Commands-18#entry-api-uo-linetype) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetype) · [日本語](JA-UO-Commands-20#entry-api-uo-linetype) · [한국어](KO-UO-Commands-19#entry-api-uo-linetype)

<a name="entry-api-uo-linetype-uolinetype"></a>
## UO.LineType

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-linetype-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LineType();
```

Devuelve la categoría de texto de la entrada de registro seleccionada.

<a name="entry-api-uo-linetype-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-linetype-valor-devuelto"></a>
### Valor devuelto

int - categoría TextType del cliente: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No hay elección 0. Esta es una categoría de visualización, no serial, no graphic y no MessageType.

<a name="entry-api-uo-linetype-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Getter no ejecuta una búsqueda ni selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.

<a name="entry-api-uo-linetype-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-linetype-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LineType();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetype-1-leer-campo-después-de-la-búsqueda---script-directo"></a>
#### 1. Leer campo después de la búsqueda - script directo

**Parámetros y flujo de ejecución:**

- aviso: un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- int - categoría TextType del cliente: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No hay elección 0. Esta es una categoría de visualización, no serial, no graphic y no MessageType.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineType();
    UO.Print("Text category: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetype-2-leer-campo-de-una-línea-específica---función-de-script"></a>
#### 2. Leer campo de una línea específica - función de script

**Parámetros y flujo de ejecución:**

- Journal(0) selecciona una nueva entrada. El índice y el valor se leen hasta Print.
- La verificación del índice le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetype-3-guardar-campo-antes-de-la-siguiente-búsqueda-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar campo antes de la siguiente búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La primera búsqueda selecciona el éxito, la segunda reemplaza o restablece la selección. guardado ya contiene una copia del campo requerido.
- La var guardada no cambia con nuevas búsquedas, limpiezas o mensajes.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetype-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-linetype-uolinetype--uolinetype"></a>
#### `UO.LineType()` — `UO.LineType()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-96546328b6a7f779).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-loadhotkeys"></a>

[Українська](UO-Commands-22#entry-api-uo-loadhotkeys) · [Русский](RU-UO-Commands-22#entry-api-uo-loadhotkeys) · [English](EN-UO-Commands-17#entry-api-uo-loadhotkeys) · [Deutsch](DE-UO-Commands-18#entry-api-uo-loadhotkeys) · [Français](FR-UO-Commands-19#entry-api-uo-loadhotkeys) · [Italiano](IT-UO-Commands-18#entry-api-uo-loadhotkeys) · [Español](ES-UO-Commands-18#entry-api-uo-loadhotkeys) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-loadhotkeys) · [日本語](JA-UO-Commands-20#entry-api-uo-loadhotkeys) · [한국어](KO-UO-Commands-19#entry-api-uo-loadhotkeys)

<a name="entry-api-uo-loadhotkeys-uoloadhotkeys"></a>
## UO.LoadHotkeys

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-loadhotkeys-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.LoadHotkeys();
```

Carga macros y teclas de acceso rápido guardadas.

<a name="entry-api-uo-loadhotkeys-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-loadhotkeys-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-loadhotkeys-comportamiento"></a>
### Comportamiento

- LoadHotkeys llama a _world.Macros.Load mediante Invoke. La tabla de macros actual se reemplaza con datos de perfil local.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

<a name="entry-api-uo-loadhotkeys-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-loadhotkeys-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="entry-api-uo-loadhotkeys-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Carga macros y teclas de acceso rápido guardadas.

```csharp
UO.LoadHotkeys();
```

<a name="entry-api-uo-loadhotkeys-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- LoadHotkeys llama a _world.Macros.Load mediante Invoke. La tabla de macros actual se reemplaza con datos de perfil local.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="entry-api-uo-loadhotkeys-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-loadhotkeys-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-2#helper-28cf5f8d3d289284).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](ES-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lowjournal"></a>

[Українська](UO-Commands-22#entry-api-uo-lowjournal) · [Русский](RU-UO-Commands-22#entry-api-uo-lowjournal) · [English](EN-UO-Commands-17#entry-api-uo-lowjournal) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lowjournal) · [Français](FR-UO-Commands-19#entry-api-uo-lowjournal) · [Italiano](IT-UO-Commands-18#entry-api-uo-lowjournal) · [Español](ES-UO-Commands-18#entry-api-uo-lowjournal) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lowjournal) · [日本語](JA-UO-Commands-20#entry-api-uo-lowjournal) · [한국어](KO-UO-Commands-19#entry-api-uo-lowjournal)

<a name="entry-api-uo-lowjournal-uolowjournal"></a>
## UO.LowJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-lowjournal-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.LowJournal();
```

Devuelve el índice de registro mínimo disponible.

<a name="entry-api-uo-lowjournal-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-lowjournal-valor-devuelto"></a>
### Valor devuelto
int: -1 cuando el cargador está vacío; de lo contrario, 0 es el índice del registro disponible más reciente. Journal/GetJournal usa índices cero desde el registro nuevo hasta el antiguo; un resultado positivo InJournal utiliza un conteo único diferente.

<a name="entry-api-uo-lowjournal-comportamiento"></a>
### Comportamiento

- Los nuevos mensajes y la limpieza cambian los límites. El orden aquí es Journal(0) del registro nuevo al antiguo.

<a name="entry-api-uo-lowjournal-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-lowjournal-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LowJournal();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lowjournal-1-buscar-entradas---guión-directo"></a>
#### 1. Buscar entradas - guión directo

**Parámetros y flujo de ejecución:**

- Un límite negativo significa un búfer vacío.
- Si el búfer no está vacío, Journal(0) lee una nueva entrada.

```csharp
if (Truth(UO.LowJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lowjournal-2-leer-línea-en-el-límite-función-de-script"></a>
#### 2. Leer línea en el límite: función de script

**Parámetros y flujo de ejecución:**

- El índice se pasa directamente a Journal, sin restar uno.
- El índice puede cambiar con los mensajes entrantes; El búfer no se congela entre llamadas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = UO.LowJournal();
    if (Truth(index >= 0))
    {
        var text = UO.Journal(index);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lowjournal-3-leer-rango-de-registro-actual-clase-de-secuencia-de-comandos"></a>
#### 3. Leer rango de registro actual: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- LowJournal y HighJournal forman los límites de los índices. No es el número de líneas; El contenido del registro puede cambiar entre llamadas.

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
        int first = UO.LowJournal();
        int last = UO.HighJournal();
        if (first > last)
            return null;
        for (int index = first; index <= last; index++)
            UO.Print($"{index}: {UO.Journal(index)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lowjournal-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-lowjournal-uolowjournal--uolowjournal"></a>
#### `UO.LowJournal()` — `UO.LowJournal()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a21f1e736cd3677b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](ES-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-luck"></a>

[Українська](UO-Commands-22#entry-api-uo-luck) · [Русский](RU-UO-Commands-22#entry-api-uo-luck) · [English](EN-UO-Commands-17#entry-api-uo-luck) · [Deutsch](DE-UO-Commands-18#entry-api-uo-luck) · [Français](FR-UO-Commands-19#entry-api-uo-luck) · [Italiano](IT-UO-Commands-18#entry-api-uo-luck) · [Español](ES-UO-Commands-18#entry-api-uo-luck) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-luck) · [日本語](JA-UO-Commands-20#entry-api-uo-luck) · [한국어](KO-UO-Commands-19#entry-api-uo-luck)

<a name="entry-api-uo-luck-uoluck"></a>
## UO.Luck

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-luck-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Luck();
```

Lee el contador de estado de tu personaje: puntos de suerte.

<a name="entry-api-uo-luck-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-luck-valor-devuelto"></a>
### Valor devuelto

int - puntos de suerte, 0...65535 en el modelo de cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="entry-api-uo-luck-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.Luck si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Luck lee los puntos de suerte del servidor almacenados como UInt16 desde el estado type >= 4. Esto no es un porcentaje, un número aleatorio ni una garantía de la calidad del botín. Al leer, el cliente no calcula la tasa de caída y no agrega bonificaciones de equipo.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="entry-api-uo-luck-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-luck-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Luck();
UO.Print("Luck: " + Convert.ToString(result));
```

<a name="entry-api-uo-luck-1-mostrar-contador-guardado---script-directo"></a>
#### 1. Mostrar contador guardado - script directo

**Parámetros y flujo de ejecución:**

- value almacena una llamada sin argumentos a su propio carácter; Convertir.ToString formatea el número del registro sin cambiar su significado.

```csharp
var value = UO.Luck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="entry-api-uo-luck-2-observar-cambio-función-de-secuencia-de-comandos"></a>
#### 2. Observar cambio: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- UO.Wait(500) separa el antes y el después en 500 milisegundos. la diferencia puede ser positiva, cero o negativa; Es posible que se omitan las actualizaciones provisionales y los cambios de personajes. La pausa es un ejemplo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Luck();
    await Delay(500);
    var after = UO.Luck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-luck-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- LuckAtLeast(mínimo) recibe un requisito numérico; 1000 es un ejemplo, no un límite o porcentaje. Rechaza la ausencia de un Jugador, lee la suerte una vez y devuelve bool: true o false por valor >= mínimo. La suerte en sí no es bool. Los puntos almacenados en caché se comparan y no se predicen las caídas de botín.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Luck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-luck-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-luck-uoluck--uoluck"></a>
#### `UO.Luck()` — `UO.Luck()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-cfa7193494159889).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](ES-Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "luck": return new InjectionValue(bridge.Luck);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mfgi"></a>

[Українська](UO-Commands-22#entry-api-uo-mfgi) · [Русский](RU-UO-Commands-22#entry-api-uo-mfgi) · [English](EN-UO-Commands-17#entry-api-uo-mfgi) · [Deutsch](DE-UO-Commands-18#entry-api-uo-mfgi) · [Français](FR-UO-Commands-19#entry-api-uo-mfgi) · [Italiano](IT-UO-Commands-18#entry-api-uo-mfgi) · [Español](ES-UO-Commands-18#entry-api-uo-mfgi) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-mfgi) · [日本語](JA-UO-Commands-20#entry-api-uo-mfgi) · [한국어](KO-UO-Commands-19#entry-api-uo-mfgi)

<a name="entry-api-uo-mfgi-uomfgi"></a>
## UO.MFGI

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-mfgi-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.MFGI();
```

Imprime la lista actual de resultados de búsqueda.

<a name="entry-api-uo-mfgi-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-mfgi-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-mfgi-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con un "|" delimitador. No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

<a name="entry-api-uo-mfgi-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-mfgi-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="entry-api-uo-mfgi-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Imprime la lista actual de resultados de búsqueda.

```csharp
UO.MFGI();
```

<a name="entry-api-uo-mfgi-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con un "|" delimitador. No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="entry-api-uo-mfgi-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mfgi-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-mfgi-uomfgi--uomfgi"></a>
#### `UO.MFGI()` — `UO.MFGI()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-5#helper-545117d72a8959d0).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](ES-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "mfgi":

                    SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-makefakeitem"></a>

[Українська](UO-Commands-22#entry-api-uo-makefakeitem) · [Русский](RU-UO-Commands-22#entry-api-uo-makefakeitem) · [English](EN-UO-Commands-17#entry-api-uo-makefakeitem) · [Deutsch](DE-UO-Commands-18#entry-api-uo-makefakeitem) · [Français](FR-UO-Commands-19#entry-api-uo-makefakeitem) · [Italiano](IT-UO-Commands-18#entry-api-uo-makefakeitem) · [Español](ES-UO-Commands-18#entry-api-uo-makefakeitem) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-makefakeitem) · [日本語](JA-UO-Commands-20#entry-api-uo-makefakeitem) · [한국어](KO-UO-Commands-19#entry-api-uo-makefakeitem)

<a name="entry-api-uo-makefakeitem-uomakefakeitem"></a>
## UO.MakeFakeItem

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-makefakeitem-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.MakeFakeItem(object? @type);
void UO.MakeFakeItem(object? @type, object? serial);
void UO.MakeFakeItem(object? @type, object? serial, object? count);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x, object? y);
```

Crea o modifica solo un elemento de cliente local.

<a name="entry-api-uo-makefakeitem-parámetros"></a>
### Parámetros

- `type` - Obligatorio graphic 1..65535; sin nombre type a ResolveType: esta rama heredada usa Arg/int.
- `serial` - Elemento serial opcional. 0 (predeterminado) asigna un ID libre del rango local alrededor de 0x7FFEFFFF; un elemento explícito serial puede coincidir con un elemento ya cargado y cambiar su modelo local.
- `count` - Cantidad opcional, predeterminada 1. Lo no positivo se convierte en 1; máximo 65535.
- `color` - Opcional hue, predeterminado 0; limitado a 0..65535.
- `x` — Coordenadas mundiales opcionales, predeterminadas self; los negativos usan self, luego se limitan a 0...65535. Z es siempre el jugador actual.Z.
- `y` — Coordenadas mundiales opcionales, predeterminadas self; los negativos usan self, luego se limitan a 0...65535. Z es siempre el jugador actual.Z.

<a name="entry-api-uo-makefakeitem-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-makefakeitem-comportamiento"></a>
### Comportamiento

- CreateFakeItem requiere jugador y graphic/artículo serial válido. GetOrCreateItem devuelve el modelo local; si está en un contenedor, elimina la conexión. Asigna ground contenedor 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y IsMulti=false.
- El comando Legacy descarta el serial devuelto. Cuando 0 muestra un mensaje de error. El servidor no crea el artículo: la acción no proporciona un artículo real, botín ni derechos de transferencia. Por ejemplo, deje serial=0.

<a name="entry-api-uo-makefakeitem-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-makefakeitem-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.MakeFakeItem");
UO.MakeFakeItem(0x0E21);
```

<a name="entry-api-uo-makefakeitem-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Crea o modifica solo un elemento de cliente local.

```csharp
UO.MakeFakeItem(0x0E21);
```

<a name="entry-api-uo-makefakeitem-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- CreateFakeItem requiere jugador y graphic/artículo serial válido. GetOrCreateItem devuelve el modelo local; si está en un contenedor, elimina la conexión. Asigna ground contenedor 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y IsMulti=false.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

<a name="entry-api-uo-makefakeitem-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El comando Legacy descarta el serial devuelto. Cuando 0 muestra un mensaje de error. El servidor no crea el artículo: la acción no proporciona un artículo real, botín ni derechos de transferencia. Por ejemplo, deje serial=0.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-makefakeitem-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype--uomakefakeitemany"></a>
#### `UO.MakeFakeItem(type)` — `UO.MakeFakeItem(Any)`

**Parámetros:** `type` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](ES-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial--uomakefakeitemanyany"></a>
#### `UO.MakeFakeItem(type, serial)` — `UO.MakeFakeItem(Any,Any)`

**Parámetros:** `type` (Any), `serial` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](ES-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count--uomakefakeitemanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count)` — `UO.MakeFakeItem(Any,Any,Any)`

**Parámetros:** `type` (Any), `serial` (Any), `count` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](ES-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color--uomakefakeitemanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color)` — `UO.MakeFakeItem(Any,Any,Any,Any)`

**Parámetros:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](ES-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color-x--uomakefakeitemanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any)`

**Parámetros:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](ES-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color-x-y--uomakefakeitemanyanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x, y)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any), `y` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](ES-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mana"></a>

[Українська](UO-Commands-22#entry-api-uo-mana) · [Русский](RU-UO-Commands-22#entry-api-uo-mana) · [English](EN-UO-Commands-17#entry-api-uo-mana) · [Deutsch](DE-UO-Commands-18#entry-api-uo-mana) · [Français](FR-UO-Commands-19#entry-api-uo-mana) · [Italiano](IT-UO-Commands-18#entry-api-uo-mana) · [Español](ES-UO-Commands-18#entry-api-uo-mana) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-mana) · [日本語](JA-UO-Commands-20#entry-api-uo-mana) · [한국어](KO-UO-Commands-19#entry-api-uo-mana)

<a name="entry-api-uo-mana-uomana"></a>
## UO.Mana

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-mana-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.Mana();
```

Lee el maná actual del modelo local.

<a name="entry-api-uo-mana-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-mana-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo Mana, no un porcentaje o bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="entry-api-uo-mana-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="entry-api-uo-mana-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-mana-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.Mana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-mana-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.Mana();
UO.Print("Mana: " + Convert.ToString(value));
```

<a name="entry-api-uo-mana-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Mana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mana-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- Este nombre no tiene forma con ID. ReadValue sin parámetros lee self; las dos llamadas están separadas por UO.Wait(1000). La comparación de dos instantáneas puede pasar por alto cambios intermedios.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Mana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mana-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-mana-uomana--uomana"></a>
#### `UO.Mana()` — `UO.Mana()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-d046fb270cdbc90f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](ES-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "mana": return new InjectionValue(bridge.Mana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-massmove"></a>

[Українська](UO-Commands-22#entry-api-uo-massmove) · [Русский](RU-UO-Commands-22#entry-api-uo-massmove) · [English](EN-UO-Commands-17#entry-api-uo-massmove) · [Deutsch](DE-UO-Commands-19#entry-api-uo-massmove) · [Français](FR-UO-Commands-19#entry-api-uo-massmove) · [Italiano](IT-UO-Commands-18#entry-api-uo-massmove) · [Español](ES-UO-Commands-18#entry-api-uo-massmove) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-massmove) · [日本語](JA-UO-Commands-20#entry-api-uo-massmove) · [한국어](KO-UO-Commands-19#entry-api-uo-massmove)

<a name="entry-api-uo-massmove-uomassmove"></a>
## UO.MassMove

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-massmove-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.MassMove();
void UO.MassMove(object? delay);
void UO.MassMove(object? delay, object? quantity);
void UO.MassMove(object? delay, object? quantity, object? @type);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination, object? x, object? y, object? z);
```

Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activar MassMove, arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor de origen. Otros elementos de este tipo de la misma fuente siguen automáticamente. El tercer parámetro es TYPE/Gráfico, no el ID del elemento. Todos los formularios incluyen espera de la primera transferencia manual; el destino explícito especifica adónde irá.

<a name="entry-api-uo-massmove-parámetros"></a>
### Parámetros

- `delay`: el primer parámetro es el retraso entre solicitudes de transferencia en milisegundos, un número entero de 0 a 2147483647. 350 significa 0,35 segundos. Con 0 no se envía más de un siguiente acarreo por cuadro de juego. No se agrega ningún retraso a GrabDelay. Un valor negativo desactiva el modo y borra la cola; para apagar, se prefiere una notación UO.MassMove() clara.
- `quantity`: el segundo parámetro es el límite TOTAL de artículos individuales (artículos), incluida la primera transferencia manual. Una pila/pila se considera un artículo, independientemente de la cantidad que contenga. 50 significa hasta 50 pilas enteras o 50 artículos individuales. La pila NO se divide en este límite. 0 o ningún parámetro: todos los elementos adecuados. No se permiten valores negativos.
- `type` - El tercer parámetro es el código de tipo de artículo (Gráfico/Tipo), el número entero 0..65535, por ejemplo 0x0EED o la cadena "0x0EED" para oro. Esto NO es serial/ID y NO es el nombre AddObject. 0 o ausencia determina el tipo mediante la primera transferencia manual. Con un tipo explícito, arrastrar otro tipo no activa la cola; El modo continúa esperando un elemento adecuado.
- `destination`: el cuarto parámetro es el propósito. La serie del cofre (número/cadena hexadecimal) o el nombre almacenado AddObject selecciona el contenedor; X/Y es un lugar dentro de su ventana. backpack, self y my seleccionan la mochila del personaje actual, también con coordenadas dentro de la mochila. ground o 0 selecciona tierra: X/Y/Z - posición absoluta en el mapa, los tres parámetros son obligatorios. lastcontainer — último contenedor abierto; lastobject, lasttarget, lastcorpse, finditem, laststatus son válidos si apuntan a un contenedor disponible. receiving y catchbag seleccionan el contenedor SetCatchBag instalado, y si no está instalado, la mochila. self/my aquí significa la mochila, aunque GetX(self) lee la posición del personaje. Los nombres se comparan sin distinguir entre mayúsculas y minúsculas; un nombre desconocido o aún no establecido genera un error en lugar de dejar caer el artículo al suelo. Sin destino, la ubicación se recuerda desde el primer reinicio manual: puedes poner la muestra dentro del contenedor o en el suelo. Para la Tierra, se recuerda el mundo X/Y/Z del primer reinicio.
- `x` — Quinto parámetro. Para un contenedor, la coordenada dentro del contenedor; -1 o 65535 significa colocación automática. Para tierra, la coordenada absoluta del mapa, de 0 a 65535. Para un formulario sin X/Y/Z, -1 se usa en un contenedor explícito.
- `y` — Sexto parámetro. Para un contenedor: la coordenada dentro del contenedor, -1/65535 para ubicación automática; para el terreno: la coordenada absoluta del mapa 0..65535. Para un formulario sin coordenadas en un contenedor explícito, utilice -1.
- `z`: el séptimo parámetro es la altura de destino, número entero -128..127. El contenedor suele contener 0; en el suelo indican la altura real. En forma abreviada, la altura y X/Y se toman de la transferencia manual.

<a name="entry-api-uo-massmove-valor-devuelto"></a>
### Valor devuelto

void: sin valor. Activar MassMove significa habilitar la espera de transferencia manual. La línea total informa la cantidad de artículos individuales para los cuales se enviaron solicitudes, incluido el primero. Una pila se considera un artículo; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

<a name="entry-api-uo-massmove-comportamiento"></a>
### Comportamiento

- Se registran formularios con argumentos 0, 1, 2, 3, 4 y 7. X/Y/Z se especifican solo juntos. No se admiten formularios con argumentos 5, 6 o 8. Orden: retraso, cantidad, type, destino, x, y, z.
- Active el modo ANTES de captura del mouse. La primera transferencia manual se considera un elemento: la pila de 1000 se transfiere por completo y consume solo un espacio del límite 50. El modo habilitado requiere pilas completas sin un diálogo dividido. Si se tomó parte de la pila antes de la inclusión, se rechaza la transferencia: se devuelve la parte y se comienza de nuevo.
- Una activación se refiere a una transferencia manual. Después de seleccionar una muestra, el modo de selección se apaga; la cola restante se procesa automáticamente. Una llamada normal a MoveItem desde otro script no cuenta como selección de muestra manual.
- Se compara el tipo de gráfico. El color no se filtra en este comando. Sólo se procesa el contenido directo del contenedor de origen; Las bolsas cerradas no se abren. Los elementos nuevos que aparecen después de crear la cola no se agregan a ella. Si la muestra estaba en el suelo, se tienen en cuenta los objetos cargados del mismo tipo dentro del radio de captura.
- La cantidad es el límite superior de solicitudes. El comando no reintenta automáticamente las transferencias rechazadas por el servidor. Si el servidor falla, el destino no está disponible, el personaje muere o no se puede tomar el siguiente elemento, la operación finaliza. Cuando el cursor está ocupado, la cola espera hasta 5 segundos para quedar libre.
- UO.MassMove() apaga el modo y cancela la cola restante. UO.TerminateAll() y dejando el personaje también lo cancela. Una solicitud que ya ha sido enviada no se revierte mediante cancelación. El cliente ejecuta la cola después de que regresa el comando; La siguiente línea del script no significa que el servidor ya haya completado la transferencia.
- Para migrar completamente diferentes tipos de contenido, use EmptyContainer. Para llevar un artículo específico: MoveItem. Los ocho argumentos fuente, type, color, destino, x, y, z, retraso se refieren a MoveItems, no a MassMove.
- Llamar repetidamente el mismo comando correctamente, mientras el modo todavía espera el primer arrastre del mouse, desactiva la espera: Desactivar MassMove/MassPriceMove aparece directamente en la ventana del juego. La siguiente llamada vuelve a activar el modo. Después de la primera transferencia, utilice el formulario sin argumentos para detener la cola restante. Las solicitudes que ya se han enviado no se revierten.

<a name="entry-api-uo-massmove-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-massmove-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.MassMove");
UO.MassMove(350, 0);
```

<a name="entry-api-uo-massmove-1-habilite-la-transferencia-del-mouse-sin-limitar-el-número-secuencia-de-comandos-directa"></a>
#### 1. Habilite la transferencia del mouse sin limitar el número: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- delay=350: Las siguientes solicitudes están separadas por al menos 350 ms. cantidad=0: No hay límite superior de usuarios.
- type, destino y X/Y/Z no se transmiten. Después de Activar MassMove, arrastre la muestra desde la bolsa hasta el cofre: el tipo y la fuente se toman de allí, el destino es desde la ubicación de colocación.
- Si la muestra es oro, se mueven las pilas de oro cargadas del mismo contenedor original. Quedan artículos de otros tipos. Print solo explica la acción manual posterior.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

<a name="entry-api-uo-massmove-2-transferir-50-pilas-completas-desde-100---función-de-script"></a>
#### 2. Transferir 50 pilas completas desde 100 - función de script

**Parámetros y flujo de ejecución:**

- el retardo establece 350 ms. el total se pasa al segundo parámetro de cantidad y limita TODA la operación 50 a artículos individuales.
- Si la fuente contiene pilas 100 del mismo tipo, se transferirán pilas 50 enteras: la primera manual una y otra 49. Cada pila puede contener una cantidad diferente; No afecta el contador. Si se trata de artículos individuales, se transfieren 50 artículos individuales.
- No hay otras opciones: la primera captura y asignación se seleccionan con el mouse después de llamar.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

<a name="entry-api-uo-massmove-3-seleccione-el-tipo-de-oro-y-configure-el-cofre-con-anticipación---clase-de-escenario"></a>
#### 3. Seleccione el tipo de oro y configure el cofre con anticipación - clase de escenario

**Parámetros y flujo de ejecución:**

- goldType - TYPE oro, no ID una pila separada. AddObject guarda serial del cofre en el cofre; reemplace 0x40005678 con su ID.
- retraso=350 ms, cantidad=50 artículos individuales, type=0x0EED, destino=cofre. El límite incluye la primera pila y no más de 49; todo el asunto.
- x=-1 e y=-1 establecen la ubicación automática en el cofre, z=0. Estos son los siete parámetros.
- La cola comenzará después de arrastrar manualmente el oro. Su bolso original se convertirá en la fuente. Un cofre explícito reemplaza la ubicación de reinicio del mouse; un elemento de otro tipo no inicia la cola.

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

<a name="entry-api-uo-massmove-4-seleccione-una-muestra-con-el-mouse-pero-establezca-el-terreno-de-antemano-guión-directo"></a>
#### 4. Seleccione una muestra con el mouse, pero establezca el terreno de antemano: guión directo

**Parámetros y flujo de ejecución:**

- retardo=350 ms, cantidad=0 - todos los elementos adecuados. type=0 toma el tipo de la futura transferencia manual.
- destino=0 significa tierra, por lo que se proporciona el triple completo x,y,z. GetX/GetY/GetZ aquí devuelve la posición actual del personaje.
- Después de llamar, levante y suelte la muestra con el mouse. El comando lo enviará junto con otros elementos coincidentes a las coordenadas especificadas, incluso si el mouse estaba sobre el contenedor. El servidor comprueba la disponibilidad de terreno.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

<a name="entry-api-uo-massmove-5-mover-hasta-diez-artículos-de-un-tipo-conocido-a-una-mochila---función-de-script"></a>
#### 5. Mover hasta diez artículos de un tipo conocido a una mochila - función de script

**Parámetros y flujo de ejecución:**

- retraso=500 — medio segundo; cantidad=10 - diez artículos/pilas individuales para toda la operación.
- type=0x0F7A — tipo gráfico del elemento. Por favor indique su tipo; El número de serie del formulario 0x40001234 no está permitido aquí.
- destino=backpack - mochila del personaje. Las coordenadas no se transmiten, por lo que x=-1, y=-1, z=0 se utilizan en su interior.
- La fuente se selecciona transfiriendo primero manualmente un elemento adecuado. Si la fuente ya es una mochila, elija una bolsa de fuente diferente para llevarla útil.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

<a name="entry-api-uo-massmove-6-seleccione-un-lugar-dentro-de-un-cofre-basándose-en-un-objeto-que-ya-se-encuentra---clase-de-escenario"></a>
#### 6. Seleccione un lugar dentro de un cofre basándose en un objeto que ya se encuentra - clase de escenario

**Parámetros y flujo de ejecución:**

- Primero, coloque manualmente el artículo en la ubicación deseada en el cofre. El primer AddObject selecciona el cofre y lo almacena ID en el cofre. El segundo selecciona el elemento que contiene y almacena ID en position_sample.
- GetX/GetY para un elemento dentro de un contenedor devuelve sus coordenadas dentro de ese contenedor. No dependen de dónde esté ubicada la ventana del cofre en la pantalla.
- retraso=350 ms, cantidad=50 elementos enteros, type=0 determinado por futura transferencia manual desde la fuente, destino=cofre.
- xey definen la ubicación seleccionada dentro del cofre, el último z=0. El objeto position_sample sólo sirve para leer coordenadas; el origen y el tipo que se migran están determinados por la migración manual posterior.
- Para una mochila, reemplace el cofre con backpack o self. Para tierra, use ground y coordenadas del mapa como UO.GetX(), UO.GetY(), UO.GetZ() sin argumentos para la posición actual del personaje.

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

<a name="entry-api-uo-massmove-7-del-cofre-al-suelo-selecciona-un-lugar-con-el-mouse---guión-directo"></a>
#### 7. Del cofre al suelo: selecciona un lugar con el mouse - guión directo

**Parámetros y flujo de ejecución:**

- delay=350: al menos 350 ms entre solicitudes posteriores. cantidad=50 - hasta 50 artículos individuales/pilas completas, incluida una muestra; estas no son unidades 50 de la misma pila.
- Después de Activar MassMove, recoge el objeto en el cofre abierto y colócalo en el suelo con el mouse. Su tipo y cofre original están determinados por el patrón; Los destinos mundiales X/Y/Z se recuerdan en la ubicación de este reinicio.
- Los elementos restantes del mismo tipo cargados en este cofre se envían al mismo punto en el suelo. El contenido de las bolsas encajables y de otros tipos no se ve afectado. Para todos los elementos coincidentes, reemplace 50 con 0.
- MassMove no tiene valor de retorno. El procedimiento finaliza después de habilitar el modo, la cola continúa funcionando en el cliente. El mensaje final cuenta las solicitudes enviadas, no las confirmaciones del servidor. Para cancelar la cola restante, llame a UO.MassMove().

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-massmove-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-massmove-uomassmove--uomassmove"></a>
#### `UO.MassMove()` — `UO.MassMove()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](ES-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay--uomassmoveany"></a>
#### `UO.MassMove(delay)` — `UO.MassMove(Any)`

**Parámetros:** `delay` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](ES-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity--uomassmoveanyany"></a>
#### `UO.MassMove(delay, quantity)` — `UO.MassMove(Any,Any)`

**Parámetros:** `delay` (Any), `quantity` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](ES-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type--uomassmoveanyanyany"></a>
#### `UO.MassMove(delay, quantity, type)` — `UO.MassMove(Any,Any,Any)`

**Parámetros:** `delay` (Any), `quantity` (Any), `type` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](ES-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type-destination--uomassmoveanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination)` — `UO.MassMove(Any,Any,Any,Any)`

**Parámetros:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](ES-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type-destination-x-y-z--uomassmoveanyanyanyanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination, x, y, z)` — `UO.MassMove(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](ES-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


