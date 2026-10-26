[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Localización

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Recuperar texto cliloc localizado e información de codificación. Los nombres de los comandos API no se traducen al cambiar el idioma.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Cliloc | [UO.GetCliloc](ES-UO-Topic-localization#uogetcliloc-1) |
| Cliloc by ID | [UO.GetClilocByID](ES-UO-Topic-localization#uogetclilocbyid-1) |
| Codepage | [UO.GetUserCodepage](ES-UO-Topic-localization#uogetusercodepage) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Localización

[UO.GetCliloc](ES-UO-Topic-localization#uogetcliloc-1) · [UO.GetClilocByID](ES-UO-Topic-localization#uogetclilocbyid-1) · [UO.GetUserCodepage](ES-UO-Topic-localization#uogetusercodepage)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetCliloc

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-localization#uogetcliloc-1)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-localization#uogetclilocbyid-1)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

## Referencia completa de comandos

---

<a name="uo-getcliloc"></a>
## UO.GetCliloc

[Українська](UO-Topic-localization#uogetcliloc-1) · [Русский](RU-UO-Topic-localization#uogetcliloc-1) · [English](EN-UO-Topic-localization#uogetcliloc-1) · [Deutsch](DE-UO-Topic-localization#uogetcliloc-1) · [Français](FR-UO-Topic-localization#uogetcliloc-1) · [Italiano](IT-UO-Topic-localization#uogetcliloc-1) · [Español](ES-UO-Topic-localization#uogetcliloc-1) · [繁體中文](ZH-TW-UO-Topic-localization#uogetcliloc-1) · [日本語](JA-UO-Topic-localization#uogetcliloc-1) · [한국어](KO-UO-Topic-localization#uogetcliloc-1)

<a name="uo-getcliloc-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetCliloc(object? objID);
```

Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.

<a name="uo-getcliloc-parámetros"></a>
### Parámetros

- `objID`: objeto serial/ID obligatorio, no type ni cliloc. Acepta int, cadena decimal/hexadecimal, self, backpack, lasttarget, buscar elemento o nombre AddObject. 0 significa sin objeto.

<a name="uo-getcliloc-valor-devuelto"></a>
### Valor devuelto

string: nombre y texto de las propiedades, separados por avance de línea, o solo la parte que no está vacía. Cadena vacía si ObjID=0 o si no se reciben propiedades. Este es un texto ya preparado; numérico ID cliloc y los parámetros son devueltos por GetTooltipRec.

<a name="uo-getcliloc-comportamiento"></a>
### Comportamiento

- Si la entrada ya existe en OPL, su texto se devuelve inmediatamente. Si no hay entrada, se envía una solicitud de propiedad y se espera una respuesta hasta 200 ms con una verificación cada 10 ms. Una pausa no garantiza una respuesta.
- Necesitamos un objeto accesible y soporte para propiedades por parte del servidor. Un resultado vacío no es prueba de la ausencia del objeto: use Exists solo.
- El texto puede contener marcas del servidor. No analice propiedades numéricas por posición de línea; use GetTooltipRec para esto.

<a name="uo-getcliloc-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getcliloc-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetCliloc("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcliloc-1-propiedades-de-un-artículo-en-una-mochila---guión-directo"></a>
#### 1. Propiedades de un artículo en una mochila - guión directo

**Parámetros y flujo de ejecución:**

- FindType: oro 0x0EED, cualquier hue=-1, contenido directo backpack. ObjID=elemento - encontrado serial.
- El resultado del getter es el texto, no la cantidad de oro. Para cantidad, utilice FindCount(artículo).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcliloc-2-manejar-sin-respuesta-función-de-secuencia-de-comandos"></a>
#### 2. Manejar sin respuesta: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- ObjID=lasttarget debe apuntar al objeto deseado.
- Una cadena vacía se procesa por separado; No es necesario repetir automáticamente la solicitud en un bucle sin fin.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetCliloc("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcliloc-3-guardar-texto-hasta-la-siguiente-acción---clase-de-script"></a>
#### 3. Guardar texto hasta la siguiente acción - clase de script

**Parámetros y flujo de ejecución:**

- id y save son variables separadas: el ID único del objeto y una instantánea de su texto.
- guardado no cambiará automáticamente si las propiedades en el servidor cambian más adelante.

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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetCliloc(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcliloc-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getcliloc-uogetclilocobjid--uogetclilocany"></a>
#### `UO.GetCliloc(objID)` — `UO.GetCliloc(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c73e33b424a5fa35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](ES-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getclilocbyid"></a>
## UO.GetClilocByID

[Українська](UO-Topic-localization#uogetclilocbyid-1) · [Русский](RU-UO-Topic-localization#uogetclilocbyid-1) · [English](EN-UO-Topic-localization#uogetclilocbyid-1) · [Deutsch](DE-UO-Topic-localization#uogetclilocbyid-1) · [Français](FR-UO-Topic-localization#uogetclilocbyid-1) · [Italiano](IT-UO-Topic-localization#uogetclilocbyid-1) · [Español](ES-UO-Topic-localization#uogetclilocbyid-1) · [繁體中文](ZH-TW-UO-Topic-localization#uogetclilocbyid-1) · [日本語](JA-UO-Topic-localization#uogetclilocbyid-1) · [한국어](KO-UO-Topic-localization#uogetclilocbyid-1)

<a name="uo-getclilocbyid-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetClilocByID(object? clilocID, object? @params);
```

Traduce la plantilla cliloc de los archivos del juego y sustituye los parámetros pasados.

<a name="uo-getclilocbyid-parámetros"></a>
### Parámetros

- `clilocID` - Obligatorio int - ID de un mensaje localizado, no serial de un objeto y no graphic. Por ejemplo, el número de la fila [0] del resultado GetTooltipRec.
- `params` — Matriz obligatoria<string> de sustituciones en orden ~1_...~, ~2_...~. Se permite un valor escalar: se convierte en una matriz de una cadena. Para una plantilla sin parámetros, puede pasar una cadena vacía. El elemento #number hace referencia a otro cliloc. Los elementos se convierten en cadenas; Es preferible pasar cadenas explícitamente.

<a name="uo-getclilocbyid-valor-devuelto"></a>
### Valor devuelto

string: plantilla traducida con sustituciones de Params. Si no hay ningún cargador cliloc, se devuelve una cadena vacía. Si se desconoce ID, el ClilocLoader cargado devuelve el texto de diagnóstico MegaCliloc: falta con este número y parámetros sustituidos. No devuelve cliloc ID ni un signo de éxito.

<a name="uo-getclilocbyid-comportamiento"></a>
### Comportamiento

- Para las propiedades del objeto, primero GetTooltipRec(ObjID): el número de mensaje y el objeto son diferentes ID. Para obtener texto listo para usar de todas las propiedades, use GetTooltip(ObjID).

<a name="uo-getclilocbyid-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getclilocbyid-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetClilocByID(1042971, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getclilocbyid-1-plantilla-sin-comodines---script-directo"></a>
#### 1. Plantilla sin comodines - script directo

**Parámetros y flujo de ejecución:**

- ClilocID=1042971 — número de ejemplo; reemplázalo con lo que necesites. Params es una cadena vacía que se pasa como un único valor vacío.
- Para un patrón sin marcadores comodín, un parámetro vacío no cambia el texto. Si la plantilla espera datos, pase una matriz como en el siguiente ejemplo.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

<a name="uo-getclilocbyid-2-pasar-dos-valores-función-de-script"></a>
#### 2. Pasar dos valores: función de script

**Parámetros y flujo de ejecución:**

- ClilocID=1042971 es un ejemplo de plantilla. args[0] y args[1] ocupan las posiciones del primer y segundo parámetro.
- La declaración de la variable de índice [1] crea dos elementos: 0 a 1. Utilice la plantilla ID, que espera los parámetros adecuados.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

<a name="uo-getclilocbyid-3-traducir-la-primera-propiedad-inmobiliaria---clase-de-script"></a>
#### 3. Traducir la primera propiedad inmobiliaria - clase de script

**Parámetros y flujo de ejecución:**

- El primer argumento son las propiedades clilocID; el segundo es su conjunto de Params ya preparado.
- Se comprueba la presencia de al menos un registro. Todos los parámetros se reciben del servidor y se transmiten junto con su ID.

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getclilocbyid-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getclilocbyid-uogetclilocbyidclilocid-params--uogetclilocbyidanyany"></a>
#### `UO.GetClilocByID(clilocID, params)` — `UO.GetClilocByID(Any,Any)`

**Parámetros:** `clilocID` (Any), `params` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-95f80075846420fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`](ES-Runtime-Helpers-D#helper-d453afc01b0c4f48): `bridge.GetClilocById(Arg(0), StringArrayArg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`](ES-Runtime-Helpers-F#helper-f89f9eff6553a20c): `StringArrayArg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getclilocbyid":

                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getusercodepage"></a>
## UO.GetUserCodepage

[Українська](UO-Topic-localization#uogetusercodepage) · [Русский](RU-UO-Topic-localization#uogetusercodepage) · [English](EN-UO-Topic-localization#uogetusercodepage) · [Deutsch](DE-UO-Topic-localization#uogetusercodepage) · [Français](FR-UO-Topic-localization#uogetusercodepage) · [Italiano](IT-UO-Topic-localization#uogetusercodepage) · [Español](ES-UO-Topic-localization#uogetusercodepage) · [繁體中文](ZH-TW-UO-Topic-localization#uogetusercodepage) · [日本語](JA-UO-Topic-localization#uogetusercodepage) · [한국어](KO-UO-Topic-localization#uogetusercodepage)

<a name="uo-getusercodepage-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetUserCodepage();
```

Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil.

<a name="uo-getusercodepage-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getusercodepage-valor-devuelto"></a>
### Valor devuelto

int — Codificación.Predeterminada.CodePage del proceso actual. Esta es la codificación .NET, no la codificación de voz seleccionada UO.

<a name="uo-getusercodepage-comportamiento"></a>
### Comportamiento

- Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil. El valor depende del entorno .NET; no se puede considerar Windows garantizado ANSI.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="uo-getusercodepage-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getusercodepage-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetUserCodepage();
UO.Print("GetUserCodepage: " + Convert.ToString(result));
```

<a name="uo-getusercodepage-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil.

```csharp
UO.Print(UO.GetUserCodepage());
```

<a name="uo-getusercodepage-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil. El valor depende del entorno .NET; no se puede considerar Windows garantizado ANSI.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getusercodepage-3-función-auxiliar-completa-clase-de-script"></a>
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
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getusercodepage-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getusercodepage-uogetusercodepage--uogetusercodepage"></a>
#### `UO.GetUserCodepage()` — `UO.GetUserCodepage()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`](ES-Runtime-Helpers-5#helper-5ad8f0934b2d1581).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
