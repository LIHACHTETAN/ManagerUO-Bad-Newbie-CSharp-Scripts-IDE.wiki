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
int UO.ApiNameExists(object? name);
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
return  RunScenario();
 object? RunScenario()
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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apinameexists-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-apinameexists-uoapinameexistsname--uoapinameexistsstring"></a>
#### `UO.ApiNameExists(name)` — `UO.ApiNameExists(String)`

**Parámetros:** `name` (String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiNameExists`](ES-Runtime-Helpers-0#helper-0b04464a550f85ad).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](ES-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-apiparameterexists"></a>
## UO.ApiParameterExists

[Українська](UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

<a name="uo-apiparameterexists-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.ApiParameterExists(object? name);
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
return  RunScenario();
 object? RunScenario()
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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apiparameterexists-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-apiparameterexists-uoapiparameterexistsname--uoapiparameterexistsstring"></a>
#### `UO.ApiParameterExists(name)` — `UO.ApiParameterExists(String)`

**Parámetros:** `name` (String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`](ES-Runtime-Helpers-5#helper-5a06539c0d471ef3).
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](ES-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-apisignatureexists"></a>
## UO.ApiSignatureExists

[Українська](UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

<a name="uo-apisignatureexists-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.ApiSignatureExists(object? name, object? argumentCount);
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
return  RunScenario();
 object? RunScenario()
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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apisignatureexists-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-apisignatureexists-uoapisignatureexistsname-argumentcount--uoapisignatureexistsstringinteger"></a>
#### `UO.ApiSignatureExists(name, argumentCount)` — `UO.ApiSignatureExists(String,Integer)`

**Parámetros:** `name` (String), `argumentCount` (Integer)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`](ES-Runtime-Helpers-3#helper-300ad5ea123b474b).
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](ES-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](ES-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientinfo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-clientinfo-uoclientinfo--uoclientinfo"></a>
#### `UO.ClientInfo()` — `UO.ClientInfo()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f163501b231ae31c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](ES-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](ES-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](ES-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dump"></a>
## UO.Dump

[Українська](UO-Topic-diagnostics-introspection#uo-dump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-dump) · [English](EN-UO-Topic-diagnostics-introspection#uo-dump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-dump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-dump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-dump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-dump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-dump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-dump)

<a name="uo-dump-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Dump();
void UO.Dump(object? @object);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dump-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-dump-uodump--uodump"></a>
#### `UO.Dump()` — `UO.Dump()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ES-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ES-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a name="uo-dump-uodumpobject--uodumpany"></a>
#### `UO.Dump(object)` — `UO.Dump(Any)`

**Parámetros:** `object` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ES-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ES-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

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
return  RunScenario();
 object? RunScenario()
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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-extendedinfo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
#### `UO.ExtendedInfo()` — `UO.ExtendedInfo()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-6a2694280753a353).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](ES-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](ES-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](ES-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](ES-Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getinfo"></a>
## UO.GetInfo

[Українська](UO-Topic-diagnostics-introspection#uo-getinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-getinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-getinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-getinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-getinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-getinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-getinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-getinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

<a name="uo-getinfo-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.GetInfo(object? arg);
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
return  RunScenario();
 object? RunScenario()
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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getinfo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getinfo-uogetinfoarg--uogetinfostring"></a>
#### `UO.GetInfo(arg)` — `UO.GetInfo(String)`

**Parámetros:** `arg` (String)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetInfo`](ES-Runtime-Helpers-F#helper-f4bc12154782bfdc).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](ES-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private string GetInfo(string arg)

        {

            if (arg.Equals("character", StringComparison.Ordinal))

                return GetName("self");



            return "UNKNOWN";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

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
return  RunScenario();
 object? RunScenario()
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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-help-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-help-uohelp--uohelp"></a>
#### `UO.Help()` — `UO.Help()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-F#helper-f515f9c3254e6c2f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-info"></a>
## UO.Info

## Firmas C#

```csharp
string UO.Info();
string UO.Info(object? serial);
string UO.Info(object? type, object? x, object? y);
string UO.Info(object? type, object? x, object? y, object? z);
```

### Comportamiento y resultado

Las consultas Info devuelven datos al script y, con la ventana del juego conectada, abren además una tabla con campos y valores separados, divisores, selección, Ctrl+C y desplazamiento. Sin renderizador no crean controles gráficos. Solo se muestran datos disponibles en el cliente.

Info inspecciona objetos o personajes; InfoTile terreno y estáticos; InfoGump una ventana del servidor; InfoGumps todas las ventanas activas. Sin argumentos Info e InfoTile solicitan un objetivo gráfico. Sin ventana indique serial o coordenadas; el texto sin argumentos es la solicitud de objetivo.

### Parámetros

- `serial` — Serial del objeto o alias guardado.
- `type` — ID gráfico; -1 admite cualquier tipo en esa posición.
- `x` — Coordenada X del mundo.
- `y` — Coordenada Y del mundo.
- `z` — Altura Z; la forma corta utiliza 0.

Configure el prefijo en C# Scripts IDE; # es un ejemplo. Separe parámetros con espacios y use comillas para un solo texto. id significa serial, type significa graphic. xy x y [z] elige el primer objeto cargado en el punto; type solo el primer resultado. El tercer argumento de InfoTile(x,y,map) es el mapa, no Z.

### Comandos del chat

```text
#info
#UO.Info id 0x40001234
#info type 0x0EED
#info xy 1450 1690
#info type 0x0EED xy 1450 1690 0
```

### Ejemplos C# completos

Cada bloque es un .csx completo. Sustituya serials, tipos y coordenadas de ejemplo. El orden y los argumentos C# con nombre siguen la firma.

### 1

```csharp
string report = UO.Info(0x40001234);
UO.Print(report);
```

### 2

```csharp
string InspectSelf() => UO.Info("self");
UO.Print(InspectSelf());
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
{
    string report = UO.Info(serial);
    UO.Print(report);
}
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.Info(0x40001234);
        api.Print(report);
    }
}
```

### Llamadas internas

```text
CSharpGameApi.Info
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Info
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-info-firmas-de-c"></a>
<a name="uo-info-parámetros"></a>
<a name="uo-info-valor-devuelto"></a>
<a name="uo-info-comportamiento"></a>
<a name="uo-info-scripts-independientes-de-c"></a>
<a name="uo-info-ejemplo-sencillo"></a>
<a name="uo-info-1-información-sobre-usted-del-guión---guión-directo"></a>
<a name="uo-info-2-comprobar-objeto-con-nombre-función-de-secuencia-de-comandos"></a>
<a name="uo-info-3-último-objetivo-y-lectura-separada-type---clase-de-escenario"></a>
<a name="uo-info-implementación-del-comando"></a>
<a name="uo-info-uoinfo--uoinfo"></a>
<a name="uo-info-uoinfoobject--uoinfoany"></a>

---

<a name="uo-infocolor"></a>
## UO.InfoColor

## Firmas C#

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

### Comportamiento y resultado

Las consultas Info devuelven datos al script y, con la ventana del juego conectada, abren además una tabla con campos y valores separados, divisores, selección, Ctrl+C y desplazamiento. Sin renderizador no crean controles gráficos. Solo se muestran datos disponibles en el cliente.

Info inspecciona objetos o personajes; InfoTile terreno y estáticos; InfoGump una ventana del servidor; InfoGumps todas las ventanas activas. Sin argumentos Info e InfoTile solicitan un objetivo gráfico. Sin ventana indique serial o coordenadas; el texto sin argumentos es la solicitud de objetivo.

### Parámetros

- `serial` — Serial del objeto o alias guardado.

Configure el prefijo en C# Scripts IDE; # es un ejemplo. Separe parámetros con espacios y use comillas para un solo texto. id significa serial, type significa graphic. xy x y [z] elige el primer objeto cargado en el punto; type solo el primer resultado. El tercer argumento de InfoTile(x,y,map) es el mapa, no Z.

### Comandos del chat

```text
#infocolor 0x40001234
```

### Ejemplos C# completos

Cada bloque es un .csx completo. Sustituya serials, tipos y coordenadas de ejemplo. El orden y los argumentos C# con nombre siguen la firma.

### 1

```csharp
UO.Print(UO.InfoColor(0x40001234));
```

### 2

```csharp
string report = UO.InfoColor();
UO.Print(report);
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Print(UO.InfoColor(serial));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoColor(0x40001234));
    }
}
```

### Llamadas internas

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infocolor-firmas-de-c"></a>
<a name="uo-infocolor-parámetros"></a>
<a name="uo-infocolor-valor-devuelto"></a>
<a name="uo-infocolor-comportamiento"></a>
<a name="uo-infocolor-scripts-independientes-de-c"></a>
<a name="uo-infocolor-ejemplo-sencillo"></a>
<a name="uo-infocolor-1-llamada-directa---guión-directo"></a>
<a name="uo-infocolor-2-opción-explícita-función-de-script"></a>
<a name="uo-infocolor-3-función-auxiliar-completa-clase-de-script"></a>
<a name="uo-infocolor-implementación-del-comando"></a>
<a name="uo-infocolor-uoinfocolor--uoinfocolor"></a>
<a name="uo-infocolor-uoinfocolorobject--uoinfocolorany"></a>

---

<a name="uo-infogump"></a>
## UO.InfoGump

## Firmas C#

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

### Comportamiento y resultado

Las consultas Info devuelven datos al script y, con la ventana del juego conectada, abren además una tabla con campos y valores separados, divisores, selección, Ctrl+C y desplazamiento. Sin renderizador no crean controles gráficos. Solo se muestran datos disponibles en el cliente.

InfoGump() e InfoGump last / Info Gump Last Gump leen la última ventana activa del servidor. Un ID selecciona una ventana concreta. El inspector no reemplaza al último gump del servidor. InfoGumps devuelve la lista y la muestra cuando hay renderizador.

### Parámetros

- `gump` — ID o índice de ventana del servidor; -1 elige la última activa.

Configure el prefijo en C# Scripts IDE; # es un ejemplo. Separe parámetros con espacios y use comillas para un solo texto. id significa serial, type significa graphic. xy x y [z] elige el primer objeto cargado en el punto; type solo el primer resultado. El tercer argumento de InfoTile(x,y,map) es el mapa, no Z.

### Comandos del chat

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

### Ejemplos C# completos

Cada bloque es un .csx completo. Sustituya serials, tipos y coordenadas de ejemplo. El orden y los argumentos C# con nombre siguen la firma.

### 1

```csharp
string report = UO.InfoGump();
UO.Print(report);
```

### 2

```csharp
UO.Print(UO.InfoGump(0x12345678));
```

### 3

```csharp
string ReadLatestWindow() => UO.InfoGump();
UO.Print(ReadLatestWindow());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.InfoGump();
        api.Print(report);
    }
}
```

### Llamadas internas

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infogump-firmas-de-c"></a>
<a name="uo-infogump-parámetros"></a>
<a name="uo-infogump-valor-devuelto"></a>
<a name="uo-infogump-comportamiento"></a>
<a name="uo-infogump-scripts-independientes-de-c"></a>
<a name="uo-infogump-ejemplo-sencillo"></a>
<a name="uo-infogump-1-inspector-abierto---guión-directo"></a>
<a name="uo-infogump-2-explorar-id-específico---función-de-script"></a>
<a name="uo-infogump-3-ver-la-lista-luego-una-ventana-específica---clase-de-script"></a>
<a name="uo-infogump-implementación-del-comando"></a>
<a name="uo-infogump-uoinfogump--uoinfogump"></a>
<a name="uo-infogump-uoinfogumpgump--uoinfogumpany"></a>

---

<a name="uo-infogumps"></a>
## UO.InfoGumps

## Firmas C#

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

### Comportamiento y resultado

Las consultas Info devuelven datos al script y, con la ventana del juego conectada, abren además una tabla con campos y valores separados, divisores, selección, Ctrl+C y desplazamiento. Sin renderizador no crean controles gráficos. Solo se muestran datos disponibles en el cliente.

InfoGump() e InfoGump last / Info Gump Last Gump leen la última ventana activa del servidor. Un ID selecciona una ventana concreta. El inspector no reemplaza al último gump del servidor. InfoGumps devuelve la lista y la muestra cuando hay renderizador.

### Parámetros

- `gump` — ID o índice de ventana del servidor; -1 elige la última activa.

Configure el prefijo en C# Scripts IDE; # es un ejemplo. Separe parámetros con espacios y use comillas para un solo texto. id significa serial, type significa graphic. xy x y [z] elige el primer objeto cargado en el punto; type solo el primer resultado. El tercer argumento de InfoTile(x,y,map) es el mapa, no Z.

### Comandos del chat

```text
#infogumps
```

### Ejemplos C# completos

Cada bloque es un .csx completo. Sustituya serials, tipos y coordenadas de ejemplo. El orden y los argumentos C# con nombre siguen la firma.

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

### Llamadas internas

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infogumps-firmas-de-c"></a>
<a name="uo-infogumps-parámetros"></a>
<a name="uo-infogumps-valor-devuelto"></a>
<a name="uo-infogumps-comportamiento"></a>
<a name="uo-infogumps-scripts-independientes-de-c"></a>
<a name="uo-infogumps-ejemplo-sencillo"></a>
<a name="uo-infogumps-1-inspector-abierto---guión-directo"></a>
<a name="uo-infogumps-2-explorar-id-específico---función-de-script"></a>
<a name="uo-infogumps-3-ver-la-lista-luego-una-ventana-específica---clase-de-script"></a>
<a name="uo-infogumps-implementación-del-comando"></a>
<a name="uo-infogumps-uoinfogumps--uoinfogumps"></a>
<a name="uo-infogumps-uoinfogumpsgump--uoinfogumpsany"></a>

---

<a name="uo-infotile"></a>
## UO.InfoTile

## Firmas C#

```csharp
string UO.InfoTile();
string UO.InfoTile(object? x);
string UO.InfoTile(object? x, object? y);
string UO.InfoTile(object? x, object? y, object? map);
string UO.InfoTile(object? type, object? x, object? y, object? z);
string UO.InfoTile(object? type, object? x, object? y, object? z, object? map);
```

### Comportamiento y resultado

Las consultas Info devuelven datos al script y, con la ventana del juego conectada, abren además una tabla con campos y valores separados, divisores, selección, Ctrl+C y desplazamiento. Sin renderizador no crean controles gráficos. Solo se muestran datos disponibles en el cliente.

Info inspecciona objetos o personajes; InfoTile terreno y estáticos; InfoGump una ventana del servidor; InfoGumps todas las ventanas activas. Sin argumentos Info e InfoTile solicitan un objetivo gráfico. Sin ventana indique serial o coordenadas; el texto sin argumentos es la solicitud de objetivo.

### Parámetros

- `map` — Número de mapa; si se omite utiliza el actual.
- `type` — ID gráfico; -1 admite cualquier tipo en esa posición.
- `x` — Coordenada X del mundo.
- `y` — Coordenada Y del mundo.
- `z` — Altura Z; la forma corta utiliza 0.

Configure el prefijo en C# Scripts IDE; # es un ejemplo. Separe parámetros con espacios y use comillas para un solo texto. id significa serial, type significa graphic. xy x y [z] elige el primer objeto cargado en el punto; type solo el primer resultado. El tercer argumento de InfoTile(x,y,map) es el mapa, no Z.

### Comandos del chat

```text
#infotile
#info tile xy 1450 1690
#infotile 1450 1690 0
#infotile type 0x0EED 1450 1690 0 0
```

### Ejemplos C# completos

Cada bloque es un .csx completo. Sustituya serials, tipos y coordenadas de ejemplo. El orden y los argumentos C# con nombre siguen la firma.

### 1

```csharp
UO.Print(UO.InfoTile(1450, 1690));
```

### 2

```csharp
string report = UO.InfoTile(1450, 1690, 0);
UO.Print(report);
```

### 3

```csharp
UO.Print(UO.InfoTile(0x0EED, 1450, 1690, 0, 0));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoTile(1450, 1690));
    }
}
```

### Llamadas internas

```text
CSharpGameApi.InfoTile
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoTile
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infotile-firmas-de-c"></a>
<a name="uo-infotile-parámetros"></a>
<a name="uo-infotile-valor-devuelto"></a>
<a name="uo-infotile-comportamiento"></a>
<a name="uo-infotile-scripts-independientes-de-c"></a>
<a name="uo-infotile-ejemplo-sencillo"></a>
<a name="uo-infotile-1-el-suelo-bajo-el-personaje---guión-directo"></a>
<a name="uo-infotile-2-una-celda-dada-es-una-función-de-script"></a>
<a name="uo-infotile-3-celda-vecina-a-lo-largo-de-x---clase-de-escenario"></a>
<a name="uo-infotile-implementación-del-comando"></a>
<a name="uo-infotile-uoinfotile--uoinfotile"></a>
<a name="uo-infotile-uoinfotilex--uoinfotileany"></a>
<a name="uo-infotile-uoinfotilex-y--uoinfotileanyany"></a>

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
return  RunScenario();
 object? RunScenario()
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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-version-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-version-uoversion--uoversion"></a>
#### `UO.Version()` — `UO.Version()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-00ae4218cfb47a48).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](ES-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](ES-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
