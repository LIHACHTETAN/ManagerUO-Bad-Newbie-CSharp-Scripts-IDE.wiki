[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Cliente y conexión

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Conexión, estado de entrada mundial, latencia, dirección del servidor y lista de caracteres.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Connect | [UO.Connect](ES-UO-Topic-client-connection#uo-connect) |
| Disconnect | [UO.Disconnect](ES-UO-Topic-client-connection#uo-disconnect) |
| Connected | [UO.Connected](ES-UO-Topic-client-connection#uo-connected) |
| Online | [UO.Online](ES-UO-Topic-client-connection#uo-online) |
| Ping | [UO.GetPing](ES-UO-Topic-client-connection#uo-getping) |
| Server IP | [UO.GameServerIPString](ES-UO-Topic-client-connection#uo-gameserveripstring) |
| Shard Name | [UO.ShardName](ES-UO-Topic-client-connection#uo-shardname) |
| Shard Path | [UO.ShardPath](ES-UO-Topic-client-connection#uo-shardpath) |
| Lista de personajes | [UO.GetCharsListForShard](ES-UO-Topic-client-connection#uo-getcharslistforshard) |
| Resend | [UO.Resend](ES-UO-Topic-client-connection#uo-resend) |
| CheckLag | [UO.CheckLag](ES-UO-Topic-client-connection#uo-checklag) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Conexión

[UO.Connect](ES-UO-Topic-client-connection#uo-connect) · [UO.Disconnect](ES-UO-Topic-client-connection#uo-disconnect) · [UO.Connected](ES-UO-Topic-client-connection#uo-connected) · [UO.Online](ES-UO-Topic-client-connection#uo-online) · [UO.IsOnline](ES-UO-Topic-client-connection#uo-isonline) · [UO.ConnectedTime](ES-UO-Topic-client-connection#uo-connectedtime) · [UO.DisconnectedTime](ES-UO-Topic-client-connection#uo-disconnectedtime) · [UO.GetPing](ES-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](ES-UO-Topic-client-connection#uo-checklag) · [UO.GameServerIPString](ES-UO-Topic-client-connection#uo-gameserveripstring) · [UO.ShardName](ES-UO-Topic-client-connection#uo-shardname) · [UO.ShardPath](ES-UO-Topic-client-connection#uo-shardpath) · [UO.GetCharsListForShard](ES-UO-Topic-client-connection#uo-getcharslistforshard) · [UO.Resend](ES-UO-Topic-client-connection#uo-resend) · [UO.CloseUO](ES-UO-Topic-client-connection#uo-closeuo)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.Connected

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-client-connection#uo-connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-client-connection#uo-gameserveripstring)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

## Referencia completa de comandos

---

<a name="uo-checklag"></a>
## UO.CheckLag

[Українська](UO-Topic-client-connection#uo-checklag) · [Русский](RU-UO-Topic-client-connection#uo-checklag) · [English](EN-UO-Topic-client-connection#uo-checklag) · [Deutsch](DE-UO-Topic-client-connection#uo-checklag) · [Français](FR-UO-Topic-client-connection#uo-checklag) · [Italiano](IT-UO-Topic-client-connection#uo-checklag) · [Español](ES-UO-Topic-client-connection#uo-checklag) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-checklag) · [日本語](JA-UO-Topic-client-connection#uo-checklag) · [한국어](KO-UO-Topic-client-connection#uo-checklag)

<a name="uo-checklag-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

Comprueba si se ha recibido una nueva respuesta del servidor del juego dentro del tiempo asignado. Conveniente antes de continuar con el script después de un retraso en la red.

<a name="uo-checklag-parámetros"></a>
### Parámetros

- `timeout` — tiempo de espera / timeoutMS — tiempo de espera para un intento en milisegundos, convertido a int. Un valor negativo está limitado a cero. Con 0 se puede enviar la solicitud, pero no hay expectativa de respuesta; No es un tiempo de espera infinito.
- `timeoutMS` — tiempo de espera / timeoutMS — tiempo de espera para un intento en milisegundos, convertido a int. Un valor negativo está limitado a cero. Con 0 se puede enviar la solicitud, pero no hay expectativa de respuesta; No es un tiempo de espera infinito.
- `retries` - reintentos: número TOTAL de intentos, no el número de repeticiones adicionales. Se convierte a int y está limitado desde abajo a uno. Por ejemplo, (250, 3): hasta tres intentos en 250 ms; una respuesta exitosa completa la verificación temprano.

<a name="uo-checklag-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 (condición cumplida): nueva respuesta recibida; 0 (condición no cumplida): la solicitud es imposible o el plazo ha expirado. ¿Registro de parámetro único object? en realidad devuelve esto int. Este no es el valor de ping ni el número de intentos.

<a name="uo-checklag-comportamiento"></a>
### Comportamiento

- CheckLag() hace un intento, esperando hasta 10000 ms. CheckLag(timeoutMS): un intento con la expectativa especificada. CheckLag(tiempo de espera, reintentos) repite la verificación hasta que se logra o se agota el número total de intentos.
- La espera retrasa el script de llamada en lugar de confirmar la acción del juego. El comando no se vuelve a conectar y no cambia la configuración de la red. Es posible que el servidor no responda al eco: el fallo en sí mismo no prueba que la conexión se haya interrumpido. El momento también depende de la programación del flujo; No llame a la verificación activa en cada cuadro. Detener el guión interrumpe la espera.
- [UO.GetPing](ES-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](ES-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](ES-UO-Topic-client-connection#uo-isonline)

<a name="uo-checklag-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-checklag-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="uo-checklag-1-checklag---1---guión-directo"></a>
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

<a name="uo-checklag-2-checklag--2--función-de-secuencia-de-comandos"></a>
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

<a name="uo-checklag-3-checklag---3---clase-de-escenario"></a>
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
<a name="uo-checklag-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-checklag-uochecklag--uochecklag"></a>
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

<a name="uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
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

<a name="uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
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

---

<a name="uo-closeuo"></a>
## UO.CloseUO

[Українська](UO-Topic-client-connection#uo-closeuo) · [Русский](RU-UO-Topic-client-connection#uo-closeuo) · [English](EN-UO-Topic-client-connection#uo-closeuo) · [Deutsch](DE-UO-Topic-client-connection#uo-closeuo) · [Français](FR-UO-Topic-client-connection#uo-closeuo) · [Italiano](IT-UO-Topic-client-connection#uo-closeuo) · [Español](ES-UO-Topic-client-connection#uo-closeuo) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-closeuo) · [日本語](JA-UO-Topic-client-connection#uo-closeuo) · [한국어](KO-UO-Topic-client-connection#uo-closeuo)

<a name="uo-closeuo-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.CloseUO();
```

Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.

<a name="uo-closeuo-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-closeuo-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-closeuo-comportamiento"></a>
### Comportamiento

- CloseUO se envía al mismo puente.CloseHandle. La salida se ejecuta en el hilo del juego; si falta Client.Game, no hay ninguna acción. El comando no es apagar un gump separado.

<a name="uo-closeuo-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-closeuo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="uo-closeuo-1-terminar-cliente---script-directo"></a>
#### 1. Terminar cliente - Script directo

**Parámetros y flujo de ejecución:**

- La llamada solicita la finalización de la aplicación del cliente.

```csharp
UO.CloseUO();
```

<a name="uo-closeuo-2-condición-de-terminación-explícita-función-de-script"></a>
#### 2. Condición de terminación explícita: función de script

**Parámetros y flujo de ejecución:**

- El ejemplo muestra una condición controlada; el valor 0 mantiene abierto al cliente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeuo-3-procedimiento-de-finalización-clase-de-script"></a>
#### 3. Procedimiento de finalización: clase de script

**Parámetros y flujo de ejecución:**

- Un asistente completamente declarado permite la habilitación de salida explícita.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeuo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](ES-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connect"></a>
## UO.Connect

[Українська](UO-Topic-client-connection#uo-connect) · [Русский](RU-UO-Topic-client-connection#uo-connect) · [English](EN-UO-Topic-client-connection#uo-connect) · [Deutsch](DE-UO-Topic-client-connection#uo-connect) · [Français](FR-UO-Topic-client-connection#uo-connect) · [Italiano](IT-UO-Topic-client-connection#uo-connect) · [Español](ES-UO-Topic-client-connection#uo-connect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connect) · [日本語](JA-UO-Topic-client-connection#uo-connect) · [한국어](KO-UO-Topic-client-connection#uo-connect)

<a name="uo-connect-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Connect();
```

Solicita conexión o reconexión de la sesión actual del cliente.

<a name="uo-connect-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-connect-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-connect-comportamiento"></a>
### Comportamiento

- En una sesión de administrador, llama a SessionControl.RequestConnect. En el cliente independiente, la conexión activa/preparada no se modifica.
- Para GameScene planea una reconexión guardada para no cambiar de escena durante su Actualización. LoginScene usa la cuenta actual y la contraseña guardada, activa Reconectar y llama a Connect con el fragmento/carácter recordado incluso cuando la reconexión automática está desactivada.
- El equipo no está esperando a entrar al mundo. Marque UO.Connected después de una espera separada si otras acciones requieren una conexión.

<a name="uo-connect-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-connect-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Connect");
UO.Connect();
```

<a name="uo-connect-1-conectar---guión-directo"></a>
#### 1. Conectar - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sólo inicia una conexión.

```csharp
UO.Connect();
```

<a name="uo-connect-2-conectarse-cuando-no-hay-conexión---función-de-script"></a>
#### 2. Conectarse cuando no hay conexión - función de script

**Parámetros y flujo de ejecución:**

- La verificación puede evitar una nueva solicitud.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connect-3-verificar-estado-más-tarde---clase-de-script"></a>
#### 3. Verificar estado más tarde - Clase de script

**Parámetros y flujo de ejecución:**

- Esperar 1000 ms no garantiza la entrada; la salida muestra la bandera actual real.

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connect-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-connect-uoconnect--uoconnect"></a>
#### `UO.Connect()` — `UO.Connect()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-683a7c75997f0e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](ES-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connected"></a>
## UO.Connected

[Українська](UO-Topic-client-connection#uo-connected) · [Русский](RU-UO-Topic-client-connection#uo-connected) · [English](EN-UO-Topic-client-connection#uo-connected) · [Deutsch](DE-UO-Topic-client-connection#uo-connected) · [Français](FR-UO-Topic-client-connection#uo-connected) · [Italiano](IT-UO-Topic-client-connection#uo-connected) · [Español](ES-UO-Topic-client-connection#uo-connected) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connected) · [日本語](JA-UO-Topic-client-connection#uo-connected) · [한국어](KO-UO-Topic-client-connection#uo-connected)

<a name="uo-connected-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.Connected();
```

Comprueba si la sesión actual está en el mundo del juego y si su conexión al juego está abierta. Úselo antes de la acción de un personaje o mientras espera la entrada.

<a name="uo-connected-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-connected-valor-devuelto"></a>
### Valor devuelto

int. 1 - hay un jugador, una carta cargada y un zócalo de juego activo al mismo tiempo; en caso contrario 0. Una ventana de cliente abierta, una lista de caracteres o una conexión TCP en la etapa de inicio de sesión no significa 1. Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-connected-comportamiento"></a>
### Comportamiento

- No hay parámetros: serial, type, el nombre del personaje y IP no se pueden transferir. UO.Online(), UO.Connected() y UO.IsOnline() comprueban lo mismo. Este es el estado del propietario de la sesión determinada, no de otro perfil de administrador.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

<a name="uo-connected-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-connected-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connected-1-no-realices-la-habilidad-del-juego-sin-conexión-guión-directo"></a>
#### 1. No realices la habilidad del juego sin conexión: guión directo

**Parámetros y flujo de ejecución:**

- false es equivalente a 0. el retorno termina Principal en UseSkill. Ocultar es el único parámetro de UseSkill, el nombre de la habilidad. Con 1 el script sólo pide usar la habilidad; el resultado depende del estado del personaje y del servidor.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-2-solicitar-conexión-cuando-no-hay-conexión-función-de-script"></a>
#### 2. Solicitar conexión cuando no hay conexión: función de script

**Parámetros y flujo de ejecución:**

- La comparación con 0 verifica la conexión actual, no la configuración de reconexión automática. Connect sin argumentos utiliza la configuración guardada y no espera a que se complete el inicio de sesión. Repetir un comando durante un inicio de sesión que ya comenzó no debería crear una segunda sesión.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-3-espere-a-que-el-mundo-esté-listo-con-límite-de-tiempo---clase-de-escenario"></a>
#### 3. Espere a que el mundo esté listo con límite de tiempo - clase de escenario

**Parámetros y flujo de ejecución:**

- WaitForWorld(timeoutMs) es una función definida por el usuario que se muestra completamente, no un comando integrado. 5000 — presupuesto en ms, UO.Wait(50) — intervalo de verificación. Un valor negativo da false; 0 solo permite un mundo ya hecho. Timer mide segundos, por lo que la diferencia se multiplica por 1000. La pausa automática debe desactivarse con antelación; de lo contrario, se cerrará la salida principal. La función no llama a Connect y no cancela la entrada iniciada cuando expira el tiempo.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connected-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-connected-uoconnected--uoconnected"></a>
#### `UO.Connected()` — `UO.Connected()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connectedtime"></a>
## UO.ConnectedTime

[Українська](UO-Topic-client-connection#uo-connectedtime) · [Русский](RU-UO-Topic-client-connection#uo-connectedtime) · [English](EN-UO-Topic-client-connection#uo-connectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-connectedtime) · [Français](FR-UO-Topic-client-connection#uo-connectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-connectedtime) · [Español](ES-UO-Topic-client-connection#uo-connectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connectedtime) · [日本語](JA-UO-Topic-client-connection#uo-connectedtime) · [한국어](KO-UO-Topic-client-connection#uo-connectedtime)

<a name="uo-connectedtime-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ConnectedTime();
```

Devuelve el sello del calendario de la última entrada exitosa del personaje al mundo. Le ayuda a comprender si la conexión ha cambiado mientras espera o hace una pausa antes de continuar con la misma tarea.

<a name="uo-connectedtime-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-connectedtime-valor-devuelto"></a>
### Valor devuelto

double: número de días desde 1899-12-30, parte fraccionaria - hora del día (OLE fecha de automatización). 0 significa que el propietario de esta sesión aún no ha ingresado al mundo. Después de la desconexión se conserva la última marca de entrada. No es bool ni la duración en segundos.

<a name="uo-connectedtime-comportamiento"></a>
### Comportamiento

- No hay argumentos. El historial es común para scripts del mismo propietario de sesión: inicio tardío, pausa y cierre IDE no cambian las marcas. Un nuevo proceso de sesión inicia una nueva historia; no es un registro de todas las conexiones.
- Un intento fallido de inicio de sesión sin que el personaje aparezca en el mundo no se considera un inicio de sesión exitoso. Las comprobaciones repetidas fuera de línea no cambian el tiempo de apagado. Para el estado actual, utilice UO.Connected() en lugar de una fecha distinta de cero.
- Los relojes se toman del reloj local de la computadora. La diferencia multiplicada por 86400 da segundos calendario; Cambiar el reloj/zona horaria puede distorsionar los resultados. Para tiempos de espera, use Timer() monótono. Las llamadas individuales no forman una instantánea atómica; la misma marca no es una conexión ID única.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

<a name="uo-connectedtime-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-connectedtime-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connectedtime-1-solicite-la-primera-entrada-guión-directo"></a>
#### 1. Solicite la primera entrada: guión directo

**Parámetros y flujo de ejecución:**

- 0 comprueba la ausencia de entradas en este proceso en particular. Connect utiliza el perfil guardado y solo solicita iniciar sesión. Este ejemplo no restaura intencionalmente una conexión ya finalizada.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-2-restablecer-el-objetivo-esperado-después-de-un-nuevo-inicio-de-sesión-función-de-script"></a>
#### 2. Restablecer el objetivo esperado después de un nuevo inicio de sesión: función de script

**Parámetros y flujo de ejecución:**

- 30.0 — seguimiento del presupuesto en segundos Timer; 250 — intervalo UO.Wait en ms. Después de cambiar la marca de entrada, CancelWaitTarget borra el objetivo diferido anterior. Si no hay ninguna entrada nueva, el ciclo finaliza sin esta acción.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-3-pruebe-la-conexión-antes-de-continuar-clase-de-secuencia-de-comandos"></a>
#### 3. Pruebe la conexión antes de continuar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- SameConnection(iniciar sesión) devuelve bool. Guardamos la marca, esperamos 500 ms, luego prohibimos la continuación si no hay conexión o la entrada cambia. Esta es una nueva prueba y no una garantía de disponibilidad futura del servidor.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connectedtime-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
#### `UO.ConnectedTime()` — `UO.ConnectedTime()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-06397325882cc544).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](ES-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnect"></a>
## UO.Disconnect

[Українська](UO-Topic-client-connection#uo-disconnect) · [Русский](RU-UO-Topic-client-connection#uo-disconnect) · [English](EN-UO-Topic-client-connection#uo-disconnect) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnect) · [Français](FR-UO-Topic-client-connection#uo-disconnect) · [Italiano](IT-UO-Topic-client-connection#uo-disconnect) · [Español](ES-UO-Topic-client-connection#uo-disconnect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnect) · [日本語](JA-UO-Topic-client-connection#uo-disconnect) · [한국어](KO-UO-Topic-client-connection#uo-disconnect)

<a name="uo-disconnect-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Disconnect();
```

Desconecta el transporte del cliente actual o instalado y prepara scripts para la reconexión.

<a name="uo-disconnect-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-disconnect-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-disconnect-comportamiento"></a>
### Comportamiento

- Si la reconexión automática está desactivada, BeginScriptControlledDisconnect guarda al trabajador que realiza la llamada para más tarde UO.Connect. La sesión del administrador recibe RequestDisconnect.
- El cliente independiente llama a Socket.Disconnect y PrepareForReconnect. Cuando la reconexión global está habilitada, programa explícitamente la transición de la escena guardada. En LoginScene borra la ventana emergente y regresa Principal.
- Devolver void no informa el resultado de la reconexión. El estado de la conexión se lee por separado; La configuración de reconexión automática puede iniciar un nuevo inicio de sesión.

<a name="uo-disconnect-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-disconnect-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

<a name="uo-disconnect-1-desconectar-sesión---script-directo"></a>
#### 1. Desconectar sesión - script directo

**Parámetros y flujo de ejecución:**

- El comando cancela tanto el transporte activo como el instalado.

```csharp
UO.Disconnect();
```

<a name="uo-disconnect-2-reconexión-explícita-función-de-script"></a>
#### 2. Reconexión explícita: función de script

**Parámetros y flujo de ejecución:**

- Con AR desactivado, el trabajador que llama puede comunicarse con Connect él mismo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-disconnect-3-deshabilitar-solo-la-sesión-conectada---clase-de-script"></a>
#### 3. Deshabilitar solo la sesión conectada - clase de script

**Parámetros y flujo de ejecución:**

- La condición utiliza una bandera local para la sesión actual.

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnect-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-disconnect-uodisconnect--uodisconnect"></a>
#### `UO.Disconnect()` — `UO.Disconnect()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](ES-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnectedtime"></a>
## UO.DisconnectedTime

[Українська](UO-Topic-client-connection#uo-disconnectedtime) · [Русский](RU-UO-Topic-client-connection#uo-disconnectedtime) · [English](EN-UO-Topic-client-connection#uo-disconnectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnectedtime) · [Français](FR-UO-Topic-client-connection#uo-disconnectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-disconnectedtime) · [Español](ES-UO-Topic-client-connection#uo-disconnectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnectedtime) · [日本語](JA-UO-Topic-client-connection#uo-disconnectedtime) · [한국어](KO-UO-Topic-client-connection#uo-disconnectedtime)

<a name="uo-disconnectedtime-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.DisconnectedTime();
```

Devuelve el sello del calendario de la última vez que se perdió la conexión del juego. Es necesario para diagnosticar una interrupción y estimar la duración de una conexión completa, y no para determinar el número de intentos de inicio de sesión.

<a name="uo-disconnectedtime-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-disconnectedtime-valor-devuelto"></a>
### Valor devuelto

double: número de días desde 1899-12-30 con parte fraccionaria del día. Después del descanso: el momento en que el cliente notó la interrupción; antes de la primera pausa es el momento en que se creó el propietario de la sesión. Esta no es una bandera fuera de línea ni milisegundos.

<a name="uo-disconnectedtime-comportamiento"></a>
### Comportamiento

- No hay argumentos. El historial es común para scripts del mismo propietario de sesión: inicio tardío, pausa y cierre IDE no cambian las marcas. Un nuevo proceso de sesión inicia una nueva historia; no es un registro de todas las conexiones.
- Un intento fallido de inicio de sesión sin que el personaje aparezca en el mundo no se considera un inicio de sesión exitoso. Las comprobaciones repetidas fuera de línea no cambian el tiempo de apagado. Para el estado actual, utilice UO.Connected() en lugar de una fecha distinta de cero.
- Los relojes se toman del reloj local de la computadora. La diferencia multiplicada por 86400 da segundos calendario; Cambiar el reloj/zona horaria puede distorsionar los resultados. Para tiempos de espera, use Timer() monótono. Las llamadas individuales no forman una instantánea atómica; la misma marca no es una conexión ID única.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

<a name="uo-disconnectedtime-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-disconnectedtime-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-disconnectedtime-1-estimar-la-duración-de-una-conexión-completa---guión-directo"></a>
#### 1. Estimar la duración de una conexión completa - guión directo

**Parámetros y flujo de ejecución:**

- CompletedConnectionSeconds() devuelve segundos o -1 si no hay una conexión completa o la entrada ha cambiado entre lecturas. 86400 — segundos en un día. Sólo se recalcula el último par de entrada/interrupción; La función no resume el historial de todas las sesiones.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-2-solicitar-inicio-de-sesión-después-de-una-breve-espera-fuera-de-línea-función-de-script"></a>
#### 2. Solicitar inicio de sesión después de una breve espera fuera de línea: función de script

**Parámetros y flujo de ejecución:**

- Cuando se habilita la pausa automática, este controlador sale inmediatamente; Para trabajar sin conexión se debe apagar previamente. Después de UO.Wait(1000) fuera de línea y se verifica nuevamente la marca de interrupción anterior. Connect no garantiza el éxito y no reemplaza la configuración de reconexión automática.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-3-observe-la-pausa-entre-comprobaciones-clase-de-script"></a>
#### 3. Observe la pausa entre comprobaciones: clase de script

**Parámetros y flujo de ejecución:**

- La comparación con previousLoss muestra un punto de equilibrio después de que ya se haya producido el reingreso. 30 segundos limitan la supervisión mientras se ejecuta el script, WaitAsync(250) libera el hilo entre comprobaciones. Se pueden combinar varias interrupciones en una sola notificación.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnectedtime-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-disconnectedtime-uodisconnectedtime--uodisconnectedtime"></a>
#### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](ES-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gameserveripstring"></a>
## UO.GameServerIPString

[Українська](UO-Topic-client-connection#uo-gameserveripstring) · [Русский](RU-UO-Topic-client-connection#uo-gameserveripstring) · [English](EN-UO-Topic-client-connection#uo-gameserveripstring) · [Deutsch](DE-UO-Topic-client-connection#uo-gameserveripstring) · [Français](FR-UO-Topic-client-connection#uo-gameserveripstring) · [Italiano](IT-UO-Topic-client-connection#uo-gameserveripstring) · [Español](ES-UO-Topic-client-connection#uo-gameserveripstring) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-gameserveripstring) · [日本語](JA-UO-Topic-client-connection#uo-gameserveripstring) · [한국어](KO-UO-Topic-client-connection#uo-gameserveripstring)

<a name="uo-gameserveripstring-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GameServerIPString();
```

Lee la dirección del servidor configurado desde la configuración global del cliente.

<a name="uo-gameserveripstring-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-gameserveripstring-valor-devuelto"></a>
### Valor devuelto

string — Configuración.GlobalSettings.IP o una cadena vacía si no hay ningún valor.

<a name="uo-gameserveripstring-comportamiento"></a>
### Comportamiento

- GameServerAddress en el puente actual lee la configuración global IP. Esta no es una solicitud DNS/red, ni verifica la dirección real del par; una sesión de administrador puede tener sus propios parámetros de conexión.

<a name="uo-gameserveripstring-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gameserveripstring-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GameServerIPString();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gameserveripstring-1-leer-dirección---guión-directo"></a>
#### 1. Leer dirección - guión directo

**Parámetros y flujo de ejecución:**

- Se devuelve la configuración global actual IP.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

<a name="uo-gameserveripstring-2-comprobar-si-hay-una-dirección-vacía-función-de-script"></a>
#### 2. Comprobar si hay una dirección vacía: función de script

**Parámetros y flujo de ejecución:**

- Un valor en blanco indica que no hay configuración y no se ha medido un error de red.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gameserveripstring-3-guardar-instantánea-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar instantánea: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La variable almacena la cadena obtenida en la primera llamada.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gameserveripstring-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-gameserveripstring-uogameserveripstring--uogameserveripstring"></a>
#### `UO.GameServerIPString()` — `UO.GameServerIPString()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b50592c00ec700c3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](ES-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcharslistforshard"></a>
## UO.GetCharsListForShard

[Українська](UO-Topic-client-connection#uo-getcharslistforshard) · [Русский](RU-UO-Topic-client-connection#uo-getcharslistforshard) · [English](EN-UO-Topic-client-connection#uo-getcharslistforshard) · [Deutsch](DE-UO-Topic-client-connection#uo-getcharslistforshard) · [Français](FR-UO-Topic-client-connection#uo-getcharslistforshard) · [Italiano](IT-UO-Topic-client-connection#uo-getcharslistforshard) · [Español](ES-UO-Topic-client-connection#uo-getcharslistforshard) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getcharslistforshard) · [日本語](JA-UO-Topic-client-connection#uo-getcharslistforshard) · [한국어](KO-UO-Topic-client-connection#uo-getcharslistforshard)

<a name="uo-getcharslistforshard-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetCharsListForShard();
```

Devuelve los nombres de los personajes del fragmento actual conocido por el cliente.

<a name="uo-getcharslistforshard-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getcharslistforshard-valor-devuelto"></a>
### Valor devuelto

Conjunto de cuerdas. No hay nombres conocidos y el carácter actual es una matriz vacía.

<a name="uo-getcharslistforshard-comportamiento"></a>
### Comportamiento

- La sesión del administrador dice SessionControl.Caracteres. De forma independiente, LastCharacterManager se usa primero para la cuenta/servidor; si la lista está vacía, lea LoginScene.Caracteres sin nombres vacíos; entonces el Player.Name actual se utiliza como único elemento.
- Estos son nombres locales famosos; el comando no solicita una lista completa del servidor y no garantiza la actualización del caché.

<a name="uo-getcharslistforshard-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getcharslistforshard-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetCharsListForShard();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcharslistforshard-1-imprimir-nombres---guión-directo"></a>
#### 1. Imprimir nombres - guión directo

**Parámetros y flujo de ejecución:**

- El bucle opera sobre una serie real de nombres conocidos.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcharslistforshard-2-primer-nombre-conocido-función-de-secuencia-de-comandos"></a>
#### 2. Primer nombre conocido: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El índice 0 solo se usa para una matriz que no está vacía.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcharslistforshard-3-número-de-nombres---clase-de-script"></a>
#### 3. Número de nombres - clase de script

**Parámetros y flujo de ejecución:**

- El tamaño de la lista no indica la cantidad de espacios de cuenta en el servidor.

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcharslistforshard-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getcharslistforshard-uogetcharslistforshard--uogetcharslistforshard"></a>
#### `UO.GetCharsListForShard()` — `UO.GetCharsListForShard()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-5f02184f796848f3).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ES-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](ES-Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getping"></a>
## UO.GetPing

[Українська](UO-Topic-client-connection#uo-getping) · [Русский](RU-UO-Topic-client-connection#uo-getping) · [English](EN-UO-Topic-client-connection#uo-getping) · [Deutsch](DE-UO-Topic-client-connection#uo-getping) · [Français](FR-UO-Topic-client-connection#uo-getping) · [Italiano](IT-UO-Topic-client-connection#uo-getping) · [Español](ES-UO-Topic-client-connection#uo-getping) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getping) · [日本語](JA-UO-Topic-client-connection#uo-getping) · [한국어](KO-UO-Topic-client-connection#uo-getping)

<a name="uo-getping-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetPing();
int UO.GetPing(object? timeout);
```

Lee el retraso de respuesta del servidor del juego. Sin argumento, utiliza la última dimensión; con un tiempo de espera solicita una nueva respuesta.

<a name="uo-getping-parámetros"></a>
### Parámetros

- `timeout` — tiempo de espera / timeoutMS — tiempo de espera para un intento en milisegundos, convertido a int. Un valor negativo está limitado a cero. Con 0 se puede enviar la solicitud, pero no hay expectativa de respuesta; No es un tiempo de espera infinito.

<a name="uo-getping-valor-devuelto"></a>
### Valor devuelto

int, milisegundos. Valor >= 0 – medición; 0 ms también son aceptables. -1 - sin medición: para un formulario con argumento, la solicitud no se completó o la respuesta no se recibió a tiempo. Esto NO es bool; 0 no puede considerarse un fracaso y -1 un éxito.

<a name="uo-getping-comportamiento"></a>
### Comportamiento

- GetPing() no envía nada e inmediatamente lee el último ServerPing. El valor anterior por sí solo no prueba que la conexión funcione ahora. Esta es la última medición del eco del servidor, no el ping del indicador TCP suavizado/de respaldo ni el ping ICMP (host). GetPing(tiempo de espera) espera una nueva respuesta y luego lee la última medición del servidor.
- La espera retrasa el script de llamada en lugar de confirmar la acción del juego. El comando no se vuelve a conectar y no cambia la configuración de la red. Es posible que el servidor no responda al eco: el fallo en sí mismo no prueba que la conexión se haya interrumpido. El momento también depende de la programación del flujo; No llame a la verificación activa en cada cuadro. Detener el guión interrumpe la espera.
- [UO.GetPing](ES-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](ES-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](ES-UO-Topic-client-connection#uo-isonline)

<a name="uo-getping-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getping-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetPing();
UO.Print("GetPing: " + Convert.ToString(result));
```

<a name="uo-getping-1-getping---1---guión-directo"></a>
#### 1. GetPing - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Leer caché sin nueva solicitud de red. El ejemplo selecciona 50 o 200 ms para esperar el script en un umbral de 250 ms. La dimensión desconocida se procesa por separado. Estos números son una configuración de ejemplo, no un límite de servidor universal.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-2-getping--2--función-de-secuencia-de-comandos"></a>
#### 2. GetPing — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 1000: espera máxima para una nueva respuesta en milisegundos. En -1 finaliza el procedimiento. Si la medición es exitosa, se solicita Ocultar; una respuesta de eco no demuestra el uso exitoso de la habilidad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-3-getping---3---clase-de-escenario"></a>
#### 3. GetPing - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- MeanPing(muestras, timeoutMs) se muestra en su totalidad: 3 intenta en 500 ms; las mediciones fallidas se excluyen del promedio. Si no hay ninguno exitoso, se devuelve -1. muestras limitadas a 1–10; UO.Wait(100) reduce la tasa de solicitudes entre intentos.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getping-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getping-uogetping--uogetping"></a>
#### `UO.GetPing()` — `UO.GetPing()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](ES-Runtime-Helpers-3#helper-3bb5c75fbeec5653).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](ES-Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a name="uo-getping-uogetpingtimeout--uogetpingany"></a>
#### `UO.GetPing(timeout)` — `UO.GetPing(Any)`

**Parámetros:** `timeout` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](ES-Runtime-Helpers-D#helper-d7cf481b45ce31a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](ES-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isonline"></a>
## UO.IsOnline

[Українська](UO-Topic-client-connection#uo-isonline) · [Русский](RU-UO-Topic-client-connection#uo-isonline) · [English](EN-UO-Topic-client-connection#uo-isonline) · [Deutsch](DE-UO-Topic-client-connection#uo-isonline) · [Français](FR-UO-Topic-client-connection#uo-isonline) · [Italiano](IT-UO-Topic-client-connection#uo-isonline) · [Español](ES-UO-Topic-client-connection#uo-isonline) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-isonline) · [日本語](JA-UO-Topic-client-connection#uo-isonline) · [한국어](KO-UO-Topic-client-connection#uo-isonline)

<a name="uo-isonline-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsOnline();
```

Comprueba si la sesión actual está en el mundo del juego y si su conexión al juego está abierta. Úselo antes de la acción de un personaje o mientras espera la entrada.

<a name="uo-isonline-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-isonline-valor-devuelto"></a>
### Valor devuelto

int. 1 - hay un jugador, una carta cargada y un zócalo de juego activo al mismo tiempo; en caso contrario 0. Una ventana de cliente abierta, una lista de caracteres o una conexión TCP en la etapa de inicio de sesión no significa 1. Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-isonline-comportamiento"></a>
### Comportamiento

- No hay parámetros: serial, type, el nombre del personaje y IP no se pueden transferir. UO.Online(), UO.Connected() y UO.IsOnline() comprueban lo mismo. Este es el estado del propietario de la sesión determinada, no de otro perfil de administrador.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

<a name="uo-isonline-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-isonline-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="uo-isonline-1-no-realices-la-habilidad-del-juego-sin-conexión-guión-directo"></a>
#### 1. No realices la habilidad del juego sin conexión: guión directo

**Parámetros y flujo de ejecución:**

- false es equivalente a 0. el retorno termina Principal en UseSkill. Ocultar es el único parámetro de UseSkill, el nombre de la habilidad. Con 1 el script sólo pide usar la habilidad; el resultado depende del estado del personaje y del servidor.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-2-solicitar-conexión-cuando-no-hay-conexión-función-de-script"></a>
#### 2. Solicitar conexión cuando no hay conexión: función de script

**Parámetros y flujo de ejecución:**

- La comparación con 0 verifica la conexión actual, no la configuración de reconexión automática. Connect sin argumentos utiliza la configuración guardada y no espera a que se complete el inicio de sesión. Repetir un comando durante un inicio de sesión que ya comenzó no debería crear una segunda sesión.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-3-espere-a-que-el-mundo-esté-listo-con-límite-de-tiempo---clase-de-escenario"></a>
#### 3. Espere a que el mundo esté listo con límite de tiempo - clase de escenario

**Parámetros y flujo de ejecución:**

- WaitForWorld(timeoutMs) es una función definida por el usuario que se muestra completamente, no un comando integrado. 5000 — presupuesto en ms, UO.Wait(50) — intervalo de verificación. Un valor negativo da false; 0 solo permite un mundo ya hecho. Timer mide segundos, por lo que la diferencia se multiplica por 1000. La pausa automática debe desactivarse con antelación; de lo contrario, se cerrará la salida principal. La función no llama a Connect y no cancela la entrada iniciada cuando expira el tiempo.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isonline-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](ES-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-online"></a>
## UO.Online

[Українська](UO-Topic-client-connection#uo-online) · [Русский](RU-UO-Topic-client-connection#uo-online) · [English](EN-UO-Topic-client-connection#uo-online) · [Deutsch](DE-UO-Topic-client-connection#uo-online) · [Français](FR-UO-Topic-client-connection#uo-online) · [Italiano](IT-UO-Topic-client-connection#uo-online) · [Español](ES-UO-Topic-client-connection#uo-online) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-online) · [日本語](JA-UO-Topic-client-connection#uo-online) · [한국어](KO-UO-Topic-client-connection#uo-online)

<a name="uo-online-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Online();
```

Comprueba si la sesión actual está en el mundo del juego y si su conexión al juego está abierta. Úselo antes de la acción de un personaje o mientras espera la entrada.

<a name="uo-online-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-online-valor-devuelto"></a>
### Valor devuelto

int. 1 - hay un jugador, una carta cargada y un zócalo de juego activo al mismo tiempo; en caso contrario 0. Una ventana de cliente abierta, una lista de caracteres o una conexión TCP en la etapa de inicio de sesión no significa 1. Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-online-comportamiento"></a>
### Comportamiento

- No hay parámetros: serial, type, el nombre del personaje y IP no se pueden transferir. UO.Online(), UO.Connected() y UO.IsOnline() comprueban lo mismo. Este es el estado del propietario de la sesión determinada, no de otro perfil de administrador.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

<a name="uo-online-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-online-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="uo-online-1-no-realices-la-habilidad-del-juego-sin-conexión-guión-directo"></a>
#### 1. No realices la habilidad del juego sin conexión: guión directo

**Parámetros y flujo de ejecución:**

- false es equivalente a 0. el retorno termina Principal en UseSkill. Ocultar es el único parámetro de UseSkill, el nombre de la habilidad. Con 1 el script sólo pide usar la habilidad; el resultado depende del estado del personaje y del servidor.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-2-solicitar-conexión-cuando-no-hay-conexión-función-de-script"></a>
#### 2. Solicitar conexión cuando no hay conexión: función de script

**Parámetros y flujo de ejecución:**

- La comparación con 0 verifica la conexión actual, no la configuración de reconexión automática. Connect sin argumentos utiliza la configuración guardada y no espera a que se complete el inicio de sesión. Repetir un comando durante un inicio de sesión que ya comenzó no debería crear una segunda sesión.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-3-espere-a-que-el-mundo-esté-listo-con-límite-de-tiempo---clase-de-escenario"></a>
#### 3. Espere a que el mundo esté listo con límite de tiempo - clase de escenario

**Parámetros y flujo de ejecución:**

- WaitForWorld(timeoutMs) es una función definida por el usuario que se muestra completamente, no un comando integrado. 5000 — presupuesto en ms, UO.Wait(50) — intervalo de verificación. Un valor negativo da false; 0 solo permite un mundo ya hecho. Timer mide segundos, por lo que la diferencia se multiplica por 1000. La pausa automática debe desactivarse con antelación; de lo contrario, se cerrará la salida principal. La función no llama a Connect y no cancela la entrada iniciada cuando expira el tiempo.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-online-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](Runtime-Helpers-C.md#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resend"></a>
## UO.Resend

[Українська](UO-Topic-client-connection#uo-resend) · [Русский](RU-UO-Topic-client-connection#uo-resend) · [English](EN-UO-Topic-client-connection#uo-resend) · [Deutsch](DE-UO-Topic-client-connection#uo-resend) · [Français](FR-UO-Topic-client-connection#uo-resend) · [Italiano](IT-UO-Topic-client-connection#uo-resend) · [Español](ES-UO-Topic-client-connection#uo-resend) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-resend) · [日本語](JA-UO-Topic-client-connection#uo-resend) · [한국어](KO-UO-Topic-client-connection#uo-resend)

<a name="uo-resend-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Resend();
```

Envía una solicitud para resincronizar el mundo.

<a name="uo-resend-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-resend-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-resend-comportamiento"></a>
### Comportamiento

- Resync envía NetClient.Socket.Send_Resync en el hilo del juego. Esta es una solicitud de actualización, no una reconexión ni un reconocimiento de que se han recibido datos.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

<a name="uo-resend-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-resend-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

<a name="uo-resend-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Envía una solicitud para resincronizar el mundo.

```csharp
UO.Resend();
```

<a name="uo-resend-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Resync envía NetClient.Socket.Send_Resync en el hilo del juego. Esta es una solicitud de actualización, no una reconexión ni un reconocimiento de que se han recibido datos.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Resend();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-resend-3-función-auxiliar-completa-clase-de-script"></a>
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
        UO.Resend();
        UO.Wait(500);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resend-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-resend-uoresend--uoresend"></a>
#### `UO.Resend()` — `UO.Resend()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-6643cc21b6afb88c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](ES-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardname"></a>
## UO.ShardName

[Українська](UO-Topic-client-connection#uo-shardname) · [Русский](RU-UO-Topic-client-connection#uo-shardname) · [English](EN-UO-Topic-client-connection#uo-shardname) · [Deutsch](DE-UO-Topic-client-connection#uo-shardname) · [Français](FR-UO-Topic-client-connection#uo-shardname) · [Italiano](IT-UO-Topic-client-connection#uo-shardname) · [Español](ES-UO-Topic-client-connection#uo-shardname) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardname) · [日本語](JA-UO-Topic-client-connection#uo-shardname) · [한국어](KO-UO-Topic-client-connection#uo-shardname)

<a name="uo-shardname-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ShardName();
```

Lee el nombre del fragmento.

<a name="uo-shardname-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-shardname-valor-devuelto"></a>
### Valor devuelto

string — texto del campo puente.ShardName; sin datos disponibles, es posible una cadena vacía. Este no es un signo de conexión y no es un ID numérico.

<a name="uo-shardname-comportamiento"></a>
### Comportamiento

- ExecuteClientApiCompatibility devuelve el puente.ShardName sin cambiar el perfil o la selección del servidor.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="uo-shardname-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-shardname-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardname-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el nombre del fragmento.

```csharp
var value = UO.ShardName();
UO.Print(value);
```

<a name="uo-shardname-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteClientApiCompatibility devuelve el puente.ShardName sin cambiar el perfil o la selección del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardname-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.ShardName();
        UO.Wait(500);
        var after = UO.ShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardname-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-shardname-uoshardname--uoshardname"></a>
#### `UO.ShardName()` — `UO.ShardName()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-9ecd8c4659ef2bff).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ES-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardpath"></a>
## UO.ShardPath

[Українська](UO-Topic-client-connection#uo-shardpath) · [Русский](RU-UO-Topic-client-connection#uo-shardpath) · [English](EN-UO-Topic-client-connection#uo-shardpath) · [Deutsch](DE-UO-Topic-client-connection#uo-shardpath) · [Français](FR-UO-Topic-client-connection#uo-shardpath) · [Italiano](IT-UO-Topic-client-connection#uo-shardpath) · [Español](ES-UO-Topic-client-connection#uo-shardpath) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardpath) · [日本語](JA-UO-Topic-client-connection#uo-shardpath) · [한국어](KO-UO-Topic-client-connection#uo-shardpath)

<a name="uo-shardpath-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ShardPath();
```

Lee la ruta del perfil actual.

<a name="uo-shardpath-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-shardpath-valor-devuelto"></a>
### Valor devuelto

string — texto del campo puente.CurrentProfilePath; sin datos disponibles, es posible una cadena vacía. Este no es un signo de conexión y no es un ID numérico.

<a name="uo-shardpath-comportamiento"></a>
### Comportamiento

- ExecuteClientApiCompatibility devuelve el puente.CurrentProfilePath sin cambiar el perfil o la selección del servidor.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="uo-shardpath-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-shardpath-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ShardPath();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardpath-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee la ruta del perfil actual.

```csharp
var value = UO.ShardPath();
UO.Print(value);
```

<a name="uo-shardpath-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteClientApiCompatibility devuelve el puente.CurrentProfilePath sin cambiar el perfil o la selección del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardPath();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardpath-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.ShardPath();
        UO.Wait(500);
        var after = UO.ShardPath();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardpath-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-shardpath-uoshardpath--uoshardpath"></a>
#### `UO.ShardPath()` — `UO.ShardPath()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c573b56e1240b078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](ES-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
