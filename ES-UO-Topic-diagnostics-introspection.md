[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnóstico e introspección

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Inspección de objetos, tejas y gumps, comprobando nombres, parámetros y firmas API. La presencia de una firma no confirma la posibilidad de una acción del juego en el estado actual.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Help | [UO.Help](ES-UO-Topic-diagnostics-introspection#uo-help) |
| Dump | [UO.Dump](ES-UO-Topic-diagnostics-introspection#uo-dump) |
| Info | [UO.Info](ES-UO-Topic-diagnostics-introspection#uo-info) |
| InfoTile | [UO.InfoTile](ES-UO-Topic-diagnostics-introspection#uo-infotile) |
| InfoGump | [UO.InfoGump](ES-UO-Topic-diagnostics-introspection#uo-infogump) |
| API Name Exists | [UO.ApiNameExists](ES-UO-Topic-diagnostics-introspection#uo-apinameexists) |
| API Signature Exists | [UO.ApiSignatureExists](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) |
| API Parameter Exists | [UO.ApiParameterExists](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) |
| Version | [UO.Version](ES-UO-Topic-diagnostics-introspection#uo-version) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Inspección

[UO.Help](ES-UO-Topic-diagnostics-introspection#uo-help) · [UO.Dump](ES-UO-Topic-diagnostics-introspection#uo-dump) · [UO.Info](ES-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](ES-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.GetInfo](ES-UO-Topic-diagnostics-introspection#uo-getinfo) · [UO.ExtendedInfo](ES-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [UO.InfoTile](ES-UO-Topic-diagnostics-introspection#uo-infotile) · [UO.InfoGump](ES-UO-Topic-diagnostics-introspection#uo-infogump) · [UO.InfoGumps](ES-UO-Topic-diagnostics-introspection#uo-infogumps) · [UO.ApiNameExists](ES-UO-Topic-diagnostics-introspection#uo-apinameexists) · [UO.ApiParameterExists](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [UO.ApiSignatureExists](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [UO.Version](ES-UO-Topic-diagnostics-introspection#uo-version) · [UO.ClientInfo](ES-UO-Topic-diagnostics-introspection#uo-clientinfo)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.InfoGump

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-diagnostics-introspection#uo-infogump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-diagnostics-introspection#uo-apinameexists)

```csharp
return UO.ApiNameExists("UO.GetType");
```

## Referencia completa de comandos

---

<a name="uo-apinameexists"></a>
## UO.ApiNameExists

[Українська](UO-Topic-diagnostics-introspection#uo-apinameexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apinameexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apinameexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apinameexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apinameexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apinameexists)

<a name="uo-apinameexists-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.ApiNameExists(object? arg0);
```

Comprueba el registro del nombre de la función nativa que se llama.

<a name="uo-apinameexists-parámetros"></a>
### Parámetros

- `name` - Obligatorio string: el nombre registrado exacto, no la expresión de llamada. Los espacios entre mayúsculas y minúsculas no son importantes; UO. no se agrega automáticamente. Un nombre vacío o desconocido da 0. No se tienen en cuenta los procedimientos del usuario.

<a name="uo-apinameexists-valor-devuelto"></a>
### Valor devuelto

`int`: `1` significa que el nombre está registrado; `0`, que no lo está. En C#, usa `result != 0` o `result == 0`. Comparar `int` con `true` o `false` no es válido. El registro no confirma ninguna acción del servidor.

<a name="uo-apinameexists-comportamiento"></a>
### Comportamiento

<a name="uo-apinameexists-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-apinameexists-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="uo-apinameexists-1-uoapinameexists---1---guión-directo"></a>
#### 1. UO.ApiNameExists - 1 - guión directo

**Parámetros y flujo de ejecución:**

- El primer ejemplo prueba el nombre del juego con un UO explícito. y devuelve 1. El nombre exacto que se está probando y la cantidad de argumentos cuando se requiere son visibles en la llamada.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="uo-apinameexists-2-uoapinameexists--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.ApiNameExists — 2 — función de secuencia de comandos

Solo se comprueba el registro de nombres nativos. `Convert.ToInt32` es un método de .NET, no una entrada de la API UO, por lo que `ApiNameExists` devuelve `0`. El método sigue disponible en C# normal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="uo-apinameexists-3-uoapinameexists---3---clase-de-escenario"></a>
#### 3. UO.ApiNameExists - 3 - clase de escenario

Cada resultado numérico se compara con `0`; después, `&&` combina dos valores `bool`. Para estos nombres, el resultado es `false`.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

---

<a name="uo-apiparameterexists"></a>
## UO.ApiParameterExists

[Українська](UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

<a name="uo-apiparameterexists-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.ApiParameterExists(object? arg0);
```

Comprueba si está registrado un valor de tiempo de ejecución o un objeto con nombre.

<a name="uo-apiparameterexists-parámetros"></a>
### Parámetros

- `name` - Obligatorio string: el nombre registrado exacto, no la expresión de llamada. Los espacios entre mayúsculas y minúsculas no son importantes; UO. no se agrega automáticamente. Un nombre vacío o desconocido da 0. No se tienen en cuenta los procedimientos del usuario.

<a name="uo-apiparameterexists-valor-devuelto"></a>
### Valor devuelto

`int`: `1` significa que el nombre está registrado; `0`, que no lo está. En C#, usa `result != 0` o `result == 0`. Comparar `int` con `true` o `false` no es válido. El registro no confirma ninguna acción del servidor.

<a name="uo-apiparameterexists-comportamiento"></a>
### Comportamiento

<a name="uo-apiparameterexists-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-apiparameterexists-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="uo-apiparameterexists-1-uoapiparameterexists---1---guión-directo"></a>
#### 1. UO.ApiParameterExists - 1 - guión directo

**Parámetros y flujo de ejecución:**

- El primer ejemplo prueba el nombre del juego con un UO explícito. y devuelve 1. El nombre exacto que se está probando y la cantidad de argumentos cuando se requiere son visibles en la llamada.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="uo-apiparameterexists-2-uoapiparameterexists--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.ApiParameterExists — 2 — función de secuencia de comandos

Se comprueba el selector registrado `backpack`, que devuelve `1`. Esto no inspecciona los parámetros de los métodos C# ni demuestra que exista una mochila en el mundo del juego.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="uo-apiparameterexists-3-uoapiparameterexists---3---clase-de-escenario"></a>
#### 3. UO.ApiParameterExists - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- El tercer ejemplo contiene una función auxiliar completa. Compara la forma corta eliminada o la aridad no compatible con la forma disponible. Los parámetros nombre, primero, segundo y recuento pasan nombres/cuentas sin cambios. El resultado es 0 para verificaciones de llamadas y 0:1 para verificaciones de valores.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

---

<a name="uo-apisignatureexists"></a>
## UO.ApiSignatureExists

[Українська](UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

<a name="uo-apisignatureexists-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.ApiSignatureExists(object? arg0, object? arg1);
```

Prueba el registro de un nombre con el número de argumentos dado.

<a name="uo-apisignatureexists-parámetros"></a>
### Parámetros

- `name` - Obligatorio string: el nombre registrado exacto, no la expresión de llamada. Los espacios entre mayúsculas y minúsculas no son importantes; UO. no se agrega automáticamente. Un nombre vacío o desconocido da 0. No se tienen en cuenta los procedimientos del usuario.
- `argumentCount`: int obligatorio: el número total de argumentos posicionales, incluidos los opcionales, pasados ​​explícitamente. Una cantidad negativa o no respaldada da 0. Los tipos de argumentos en sí no se verifican.

<a name="uo-apisignatureexists-valor-devuelto"></a>
### Valor devuelto

`int`: `1` significa que el nombre está registrado; `0`, que no lo está. En C#, usa `result != 0` o `result == 0`. Comparar `int` con `true` o `false` no es válido. El registro no confirma ninguna acción del servidor.

<a name="uo-apisignatureexists-comportamiento"></a>
### Comportamiento

<a name="uo-apisignatureexists-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-apisignatureexists-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="uo-apisignatureexists-1-uoapisignatureexists---1---guión-directo"></a>
#### 1. UO.ApiSignatureExists - 1 - guión directo

**Parámetros y flujo de ejecución:**

- El primer ejemplo prueba el nombre del juego con un UO explícito. y devuelve 1. El nombre exacto que se está probando y la cantidad de argumentos cuando se requiere son visibles en la llamada.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="uo-apisignatureexists-2-uoapisignatureexists--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.ApiSignatureExists — 2 — función de secuencia de comandos

Se comprueban las formas de `UO.FindType` con uno y cero argumentos. El resultado es la cadena `"1:0"`; la forma sin argumentos no está registrada.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="uo-apisignatureexists-3-uoapisignatureexists---3---clase-de-escenario"></a>
#### 3. UO.ApiSignatureExists - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- El tercer ejemplo contiene una función auxiliar completa. Compara la forma corta eliminada o la aridad no compatible con la forma disponible. Los parámetros nombre, primero, segundo y recuento pasan nombres/cuentas sin cambios. El resultado es 0 para verificaciones de llamadas y 0:1 para verificaciones de valores.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

---

<a name="uo-clientinfo"></a>
## UO.ClientInfo

[Українська](UO-Topic-diagnostics-introspection#uo-clientinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-clientinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-clientinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-clientinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-clientinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-clientinfo)

<a name="uo-clientinfo-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ClientInfo();
```

Lee información breve sobre el cliente en ejecución.

<a name="uo-clientinfo-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-clientinfo-valor-devuelto"></a>
### Valor devuelto

Matriz de tres string: [0] - nombre del producto, [1] - versión del cliente en ejecución, [2] - directorio del cliente. Los índices comienzan con 0. Esta no es la cadena JSON ni es un diccionario.

<a name="uo-clientinfo-comportamiento"></a>
### Comportamiento

- Los datos se leen de RuntimeProductName, RuntimeProductVersion y ClientPath. El comando no cambia nada y no envía nada al servidor.
- Utilice ArrayLength antes de indexar en una función auxiliar general. No confunda la información del cliente con las estadísticas del personaje o la versión del servidor.
- Lee información sobre el cliente ClassicUO actual.

<a name="uo-clientinfo-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clientinfo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clientinfo-1-leer-los-tres-campos-guión-directo"></a>
#### 1. Leer los tres campos: guión directo

**Parámetros y flujo de ejecución:**

- 0 - producto, 1 - versión, 2 - catálogo. El valor de la versión se toma al inicio; en el ejemplo no está arreglado.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="uo-clientinfo-2-bucle-a-través-de-la-matriz---función-de-script"></a>
#### 2. Bucle a través de la matriz - función de script

**Parámetros y flujo de ejecución:**

- ArrayLength devuelve el número de campos. El último índice válido es igual a la longitud menos 1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientinfo-3-función-completa-de-recuperación-de-firma-del-cliente-clase-de-secuencia-de-comandos"></a>
#### 3. Función completa de recuperación de firma del cliente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- ClientCaption devuelve una cadena de título y versión. La matriz original no se modifica.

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dump"></a>
## UO.Dump

[Українська](UO-Topic-diagnostics-introspection#uo-dump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-dump) · [English](EN-UO-Topic-diagnostics-introspection#uo-dump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-dump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-dump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-dump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-dump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-dump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-dump)

<a name="uo-dump-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

Imprime una instantánea de diagnóstico de un objeto conocido por el cliente.

<a name="uo-dump-parámetros"></a>
### Parámetros

- `object` - Opcional serial/enlace. Sin argumento, se utiliza bridge.LastTarget.

<a name="uo-dump-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-dump-comportamiento"></a>
### Comportamiento

- El mensaje contiene serial como 0xXXXXXXXX, nombre, graphic/type, hue y X/Y/Z. Los campos se leen del modelo local; un objeto faltante da un nombre vacío y campos nulos. El comando no solicita las propiedades más recientes del servidor.

<a name="uo-dump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-dump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="uo-dump-1-instantánea-del-último-objetivo-guión-directo"></a>
#### 1. Instantánea del último objetivo: guión directo

**Parámetros y flujo de ejecución:**

- Un argumento faltante significa LastTarget.

```csharp
UO.Dump();
```

<a name="uo-dump-2-autodisparo-función-de-guión"></a>
#### 2. Autodisparo: función de guión

**Parámetros y flujo de ejecución:**

- Todos los campos son específicos de tu propio personaje.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

<a name="uo-dump-3-instantánea-del-objeto-inspeccionado-clase-de-secuencia-de-comandos"></a>
#### 3. Instantánea del objeto inspeccionado: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La prueba Exists separa un modelo faltante de un objeto con cero campos.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-extendedinfo"></a>
## UO.ExtendedInfo

[Українська](UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-extendedinfo)

<a name="uo-extendedinfo-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ExtendedInfo();
```

Devuelve cuatro campos de la configuración de conexión del cliente actual.

<a name="uo-extendedinfo-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-extendedinfo-valor-devuelto"></a>
### Valor devuelto

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="uo-extendedinfo-comportamiento"></a>
### Comportamiento

- The order of the fields is fixed. ClientPath and CurrentProfilePath are client paths. GameServerAddress y GameServerPort leen la configuración global.GlobalSettings.IP/Puerto: esta es la dirección configurada, sin verificar la sesión real del administrador de pares. La lista no contiene una contraseña y no solicita información al servidor. Son posibles valores en blanco antes de seleccionar un perfil/conexión.

<a name="uo-extendedinfo-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-extendedinfo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extendedinfo-1-campos-de-salida-script-directo"></a>
#### 1. Campos de salida: script directo

**Parámetros y flujo de ejecución:**

- La matriz contiene tipos mixtos, por lo que se utiliza Convert.ToString.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-extendedinfo-2-imprimir-dirección-y-puerto---función-de-script"></a>
#### 2. Imprimir dirección y puerto - función de script

**Parámetros y flujo de ejecución:**

- Los índices 2 y 3 son la dirección y el puerto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="uo-extendedinfo-3-leer-ruta-de-perfil-clase-de-secuencia-de-comandos"></a>
#### 3. Leer ruta de perfil: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Índice 1 — CurrentProfilePath, no ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

---

<a name="uo-getinfo"></a>
## UO.GetInfo

[Українська](UO-Topic-diagnostics-introspection#uo-getinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-getinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-getinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-getinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-getinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-getinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-getinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-getinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

<a name="uo-getinfo-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.GetInfo(object? arg0);
```

Devuelve el nombre del personaje solo para el selector de caracteres exacto.

<a name="uo-getinfo-parámetros"></a>
### Parámetros

- `arg` - string. El valor exacto, que distingue entre mayúsculas y minúsculas, de las llamadas de caracteres GetName("self"); cualquier otro valor no se reconoce.

<a name="uo-getinfo-valor-devuelto"></a>
### Valor devuelto

string — nombre de tu personaje para personaje; literal de cadena UNKNOWN para todos los demás argumentos. Si no hay ningún carácter, el nombre puede estar vacío.

<a name="uo-getinfo-comportamiento"></a>
### Comportamiento

- La comparación StringComparison.Ordinal distingue entre mayúsculas y minúsculas. Sólo se admite el selector de caracteres. El comando no realiza solicitudes de red: lee el nombre del modelo de carácter local. La ventana FillInfoWindow se controla por separado.

<a name="uo-getinfo-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getinfo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="uo-getinfo-1-nombre-del-personaje---guión-directo"></a>
#### 1. Nombre del personaje - guión directo

**Parámetros y flujo de ejecución:**

- El carácter literal exacto dice self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="uo-getinfo-2-otro-caso-función-de-secuencia-de-comandos"></a>
#### 2. Otro caso: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El carácter no coincide y devuelve UNKNOWN.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

<a name="uo-getinfo-3-selector-desconocido-clase-de-script"></a>
#### 3. Selector desconocido: clase de script

**Parámetros y flujo de ejecución:**

- El perfil no es compatible con esta implementación.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

---

<a name="uo-help"></a>
## UO.Help

[Українська](UO-Topic-diagnostics-introspection#uo-help) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-help) · [English](EN-UO-Topic-diagnostics-introspection#uo-help) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-help) · [Français](FR-UO-Topic-diagnostics-introspection#uo-help) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-help) · [Español](ES-UO-Topic-diagnostics-introspection#uo-help) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-help) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-help) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-help)

<a name="uo-help-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Help();
```

<a name="uo-help-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-help-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-help-comportamiento"></a>
### Comportamiento

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

<a name="uo-help-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-help-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="uo-help-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Muestra una pista local sobre C# IDE.

```csharp
UO.Help();
```

<a name="uo-help-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias muestra una línea sobre UO.*, el prefijo de chat configurado y Opciones > C# IDE > Manual vía SystemMessage. No se envía una solicitud de ayuda al servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Help();
    UO.OpenIDE();
    return null;
}
```

<a name="uo-help-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

---

<a name="uo-info"></a>
## UO.Info

[Українська](UO-Topic-diagnostics-introspection#uo-info) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-info) · [English](EN-UO-Topic-diagnostics-introspection#uo-info) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-info) · [Français](FR-UO-Topic-diagnostics-introspection#uo-info) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-info) · [Español](ES-UO-Topic-diagnostics-introspection#uo-info) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-info) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-info) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-info)

<a name="uo-info-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

Muestra información sobre el elemento o carácter cargado: serial, graphic/type, color, coordenadas y propiedades del objeto.

<a name="uo-info-parámetros"></a>
### Parámetros

- `object` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar. En forma sin argumentos, el procedimiento normal utiliza lasttarget; El comando interactivo le solicita que seleccione un objeto con el mouse.

<a name="uo-info-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. El resultado no se puede asignar como serial, graphic/type, cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

<a name="uo-info-comportamiento"></a>
### Comportamiento

- El tipo de objeto determina campos adicionales: el artículo tiene Contenedor, Capa, Cantidad; el personaje tiene HP/Mana/Stamina, notoriedad y otras condiciones. Un objeto inaccesible da un mensaje, no información sobre otro objeto.
- Info se refiere a objetos; InfoGump/InfoGumps - a Windows del servidor, InfoTile - a tierra/estático.

<a name="uo-info-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-info-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Info");
UO.Info();
```

<a name="uo-info-1-información-sobre-usted-del-guión---guión-directo"></a>
#### 1. Información sobre usted del guión - guión directo

**Parámetros y flujo de ejecución:**

- object=self - personaje propio.
- El texto se envía a la revista. Info no tiene una cadena de retorno.

```csharp
UO.Info("self");
```

<a name="uo-info-2-comprobar-objeto-con-nombre-función-de-secuencia-de-comandos"></a>
#### 2. Comprobar objeto con nombre: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- el cofre debe especificarse mediante AddObject; Este es serial del cofre.
- Exists evita solicitar información sobre un objeto perdido.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-info-3-último-objetivo-y-lectura-separada-type---clase-de-escenario"></a>
#### 3. Último objetivo y lectura separada type - clase de escenario

**Parámetros y flujo de ejecución:**

- Info() en este procedimiento selecciona lasttarget.
- GetGraphic devuelve por separado el número graphic/type. Info en sí no devuelve nada.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infocolor"></a>
## UO.InfoColor

[Українська](UO-Topic-diagnostics-introspection#uo-infocolor) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infocolor) · [English](EN-UO-Topic-diagnostics-introspection#uo-infocolor) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infocolor) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infocolor) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infocolor) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infocolor) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infocolor) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infocolor) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infocolor)

<a name="uo-infocolor-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.InfoColor();
void UO.InfoColor(object? arg0);
```

Imprime el objeto hue conocido.

<a name="uo-infocolor-parámetros"></a>
### Parámetros

- `object` - Opcional serial/alias. Sin argumento - puente.LastTarget, no self.

<a name="uo-infocolor-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-infocolor-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias lee el puente.GetColor, formatea 0x desde X4 y sale a través de SystemMessage. Para el valor int utilice GetColor; el resultado de este comando no devuelve hue.
- El color local es legible; el objeto desconocido da el valor GetColor según las reglas del puente (normalmente 0). Un hue nulo por sí solo no prueba la ausencia de un objeto.

<a name="uo-infocolor-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-infocolor-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.InfoColor");
UO.InfoColor();
```

<a name="uo-infocolor-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Imprime el objeto hue conocido.

```csharp
UO.InfoColor();
```

<a name="uo-infocolor-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias lee el puente.GetColor, formatea 0x desde X4 y sale a través de SystemMessage. Para el valor int utilice GetColor; el resultado de este comando no devuelve hue.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoColor("self");
    return null;
}
```

<a name="uo-infocolor-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El color local es legible; el objeto desconocido da el valor GetColor según las reglas del puente (normalmente 0). Un hue nulo por sí solo no prueba la ausencia de un objeto.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.InfoColor("lasttarget");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infogump"></a>
## UO.InfoGump

[Українська](UO-Topic-diagnostics-introspection#uo-infogump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infogump) · [English](EN-UO-Topic-diagnostics-introspection#uo-infogump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infogump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infogump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infogump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infogump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infogump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infogump)

<a name="uo-infogump-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.InfoGump();
void UO.InfoGump(object? arg0);
```

Abre un inspector de texto detallado del servidor gump.

<a name="uo-infogump-parámetros"></a>
### Parámetros

- `gump` - Selector de ventana opcional. int o cadena numérica: primero busca una coincidencia exacta de GumpID/serial y luego el índice con 0. -1 es el gump seleccionado por este script, y si no está, el último en la lista actual. Otros int negativos conservan el bit 32 ID. Este es un selector, a diferencia del estricto GumpIndex en NumGump*.

<a name="uo-infogump-valor-devuelto"></a>
### Valor devuelto

void - no devuelve nada. El resultado no debe interpretarse como una confirmación del servidor o bool.

<a name="uo-infogump-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El inspector muestra serial/GumpID, posición, dimensiones, páginas, botones y su ID de botón, interruptores, campos de entrada y árbol de control. El texto se puede seleccionar y copiar.
- InfoGump sin argumentos usa la última ventana seleccionada. InfoGumps sin argumentos muestra la tabla de índices y ID de todas las ventanas. El argumento de ambos comandos abre un inspector detallado de una ventana.
- Al abrir el inspector detallado, la goma que se está examinando se selecciona para SendGumpSelect(buttonId). Si no hay ventana, se muestra un mensaje; esto no devuelve bool.

<a name="uo-infogump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-infogump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.InfoGump");
UO.InfoGump();
```

<a name="uo-infogump-1-inspector-abierto---guión-directo"></a>
#### 1. Inspector abierto - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos: InfoGump muestra la última ventana seleccionada/, InfoGumps muestra la lista de ventanas.

```csharp
UO.InfoGump();
```

<a name="uo-infogump-2-explorar-id-específico---función-de-script"></a>
#### 2. Explorar ID específico - función de script

**Parámetros y flujo de ejecución:**

- 0x87654321 es un ejemplo de ID con el bit más significativo. Se compara exactamente y no se reemplaza con la última ventana.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGump(0x87654321);
    return null;
}
```

<a name="uo-infogump-3-ver-la-lista-luego-una-ventana-específica---clase-de-script"></a>
#### 3. Ver la lista, luego una ventana específica - clase de script

**Parámetros y flujo de ejecución:**

- La primera llamada muestra la lista. Luego se lee el GumpID de la primera ventana y se abre el inspector detallado; si ID son iguales, se seleccionará la primera coincidencia.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infogumps"></a>
## UO.InfoGumps

[Українська](UO-Topic-diagnostics-introspection#uo-infogumps) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infogumps) · [English](EN-UO-Topic-diagnostics-introspection#uo-infogumps) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infogumps) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infogumps) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infogumps) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infogumps) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogumps) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infogumps) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infogumps)

<a name="uo-infogumps-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

Sin argumento, abre una lista de servidores activos; con un argumento: un inspector detallado del gump seleccionado.

<a name="uo-infogumps-parámetros"></a>
### Parámetros

- `gump` - Selector de ventana opcional. int o cadena numérica: primero busca una coincidencia exacta de GumpID/serial y luego el índice con 0. -1 es el gump seleccionado por este script, y si no está, el último en la lista actual. Otros int negativos conservan el bit 32 ID. Este es un selector, a diferencia del estricto GumpIndex en NumGump*.

<a name="uo-infogumps-valor-devuelto"></a>
### Valor devuelto

void - no devuelve nada. El resultado no debe interpretarse como una confirmación del servidor o bool.

<a name="uo-infogumps-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El inspector muestra serial/GumpID, posición, dimensiones, páginas, botones y su ID de botón, interruptores, campos de entrada y árbol de control. El texto se puede seleccionar y copiar.
- InfoGump sin argumentos usa la última ventana seleccionada. InfoGumps sin argumentos muestra la tabla de índices y ID de todas las ventanas. El argumento de ambos comandos abre un inspector detallado de una ventana.
- Al abrir el inspector detallado, la goma que se está examinando se selecciona para SendGumpSelect(buttonId). Si no hay ventana, se muestra un mensaje; esto no devuelve bool.

<a name="uo-infogumps-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-infogumps-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.InfoGumps");
UO.InfoGumps();
```

<a name="uo-infogumps-1-inspector-abierto---guión-directo"></a>
#### 1. Inspector abierto - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos: InfoGump muestra la última ventana seleccionada/, InfoGumps muestra la lista de ventanas.

```csharp
UO.InfoGumps();
```

<a name="uo-infogumps-2-explorar-id-específico---función-de-script"></a>
#### 2. Explorar ID específico - función de script

**Parámetros y flujo de ejecución:**

- 0x87654321 es un ejemplo de ID con el bit más significativo. Se compara exactamente y no se reemplaza con la última ventana.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

<a name="uo-infogumps-3-ver-la-lista-luego-una-ventana-específica---clase-de-script"></a>
#### 3. Ver la lista, luego una ventana específica - clase de script

**Parámetros y flujo de ejecución:**

- La primera llamada muestra la lista. Luego se lee el GumpID de la primera ventana y se abre el inspector detallado; si ID son iguales, se seleccionará la primera coincidencia.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infotile"></a>
## UO.InfoTile

[Українська](UO-Topic-diagnostics-introspection#uo-infotile) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infotile) · [English](EN-UO-Topic-diagnostics-introspection#uo-infotile) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infotile) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infotile) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infotile) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infotile) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infotile) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infotile) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infotile)

<a name="uo-infotile-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Muestra información sobre el objeto terrestre/estático del mapa actual.

<a name="uo-infotile-parámetros"></a>
### Parámetros

- `x` — Coordenada mundial X. En forma de un argumento, Y se toma del carácter.
- `y` — Coordenada mundial Y. Dos argumentos especifican X/Y; Este comando no tiene parámetros Z ni de mapa.

<a name="uo-infotile-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. El resultado no se puede asignar como serial, graphic/type, cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

<a name="uo-infotile-comportamiento"></a>
### Comportamiento

- Un comando interactivo sin argumentos abre el alcance de tierra/estático; La selección de elemento o personaje es rechazada. El mosaico seleccionado se muestra en la ventana y en el diario.
- Un script normal sin argumentos lee el X/Y del personaje sin alcance. Las formas de coordenadas buscan específicamente el terreno de la celda especificada: no seleccionan una capa Z estática.
- En el modo comando, el terreno encontrado también se muestra en la ventana. En un script normal, la información se envía al registro. Para leer registros estáticos en una matriz, use GetStaticTileData/GetWorldCell.
- El mapa debe estar cargado. Si no hay terreno, no se devuelve ningún objeto; se muestra un mensaje.

<a name="uo-infotile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-infotile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.InfoTile");
UO.InfoTile();
```

<a name="uo-infotile-1-el-suelo-bajo-el-personaje---guión-directo"></a>
#### 1. El suelo bajo el personaje - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; en el procedimiento, X/Y se toma del carácter.
- Esta es una salida de información, no una matriz o número de capa.

```csharp
UO.InfoTile();
```

<a name="uo-infotile-2-una-celda-dada-es-una-función-de-script"></a>
#### 2. Una celda dada es una función de script

**Parámetros y flujo de ejecución:**

- x=1445, y=1690 — celda de la tarjeta actual.
- El comando describe el terreno de esta celda; para un objeto estático necesita una selección interactiva o API leer estático.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

<a name="uo-infotile-3-celda-vecina-a-lo-largo-de-x---clase-de-escenario"></a>
#### 3. Celda vecina a lo largo de X - clase de escenario

**Parámetros y flujo de ejecución:**

- Sólo se transmite x; Y sigue siendo la coordenada del personaje.
- La altura y el mapa no se especifican como argumentos.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```

---

<a name="uo-version"></a>
## UO.Version

[Українська](UO-Topic-diagnostics-introspection#uo-version) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-version) · [English](EN-UO-Topic-diagnostics-introspection#uo-version) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-version) · [Français](FR-UO-Topic-diagnostics-introspection#uo-version) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-version) · [Español](ES-UO-Topic-diagnostics-introspection#uo-version) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-version) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-version) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-version)

<a name="uo-version-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Version();
```

Imprime el nombre y la versión de ejecución del producto.

<a name="uo-version-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-version-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-version-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias emite puente.RuntimeProductName y puente.RuntimeProductVersion a través de SystemMessage. Esta es una cadena de registro, no el número de versión devuelto.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

<a name="uo-version-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-version-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="uo-version-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Imprime el nombre y la versión de ejecución del producto.

```csharp
UO.Version();
```

<a name="uo-version-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias emite puente.RuntimeProductName y puente.RuntimeProductVersion a través de SystemMessage. Esta es una cadena de registro, no el número de versión devuelto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="uo-version-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```
