# Comandos UO 4

<a name="entry-api-uo-click"></a>

[Українська](UO-Commands-04#entry-api-uo-click) · [Русский](RU-UO-Commands-04#entry-api-uo-click) · [English](EN-UO-Commands-03#entry-api-uo-click) · [Deutsch](DE-UO-Commands-04#entry-api-uo-click) · [Français](FR-UO-Commands-04#entry-api-uo-click) · [Italiano](IT-UO-Commands-04#entry-api-uo-click) · [Español](ES-UO-Commands-04#entry-api-uo-click) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-click) · [日本語](JA-UO-Commands-04#entry-api-uo-click) · [한국어](KO-UO-Commands-04#entry-api-uo-click)

<a name="entry-api-uo-click-uoclick"></a>
## UO.Click

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-click-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Click(object? name);
```

Envía un solo clic en un objeto a través de GameActions.SingleClick.

<a name="entry-api-uo-click-parámetros"></a>
### Parámetros

- `name` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

<a name="entry-api-uo-click-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-click-comportamiento"></a>
### Comportamiento

- Click resuelve el enlace a través de ObjectChecked. ClickOnObject primero usa Arg para serial y llama a Click(int). Esta es una solicitud de firma/información del artículo, no DoubleClick o uso del artículo. La respuesta del servidor llega de forma asincrónica.

<a name="entry-api-uo-click-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-click-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="entry-api-uo-click-1-haga-clic-en-el-personaje---guión-directo"></a>
#### 1. Haga clic en el personaje - guión directo

**Parámetros y flujo de ejecución:**

- Se envía un solo clic a self.

```csharp
UO.Click("self");
```

<a name="entry-api-uo-click-2-haga-clic-en-el-último-objetivo-función-de-secuencia-de-comandos"></a>
#### 2. Haga clic en el último objetivo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Antes de enviar, se comprueba la existencia local del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-click-3-harán-clic-en-la-mochila---clase-de-guión"></a>
#### 3. Harán clic en la mochila - clase de guión

**Parámetros y flujo de ejecución:**

- Un solo clic en una mochila no la abre como si se hiciera doble clic en ella.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-click-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-click-uoclickname--uoclickany"></a>
#### `UO.Click(name)` — `UO.Click(Any)`

**Parámetros:** `name` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](ES-Runtime-Helpers-4#helper-49dc839cfccb5dba).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](ES-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](ES-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clickonobject"></a>

[Українська](UO-Commands-04#entry-api-uo-clickonobject) · [Русский](RU-UO-Commands-04#entry-api-uo-clickonobject) · [English](EN-UO-Commands-03#entry-api-uo-clickonobject) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clickonobject) · [Français](FR-UO-Commands-04#entry-api-uo-clickonobject) · [Italiano](IT-UO-Commands-04#entry-api-uo-clickonobject) · [Español](ES-UO-Commands-04#entry-api-uo-clickonobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clickonobject) · [日本語](JA-UO-Commands-04#entry-api-uo-clickonobject) · [한국어](KO-UO-Commands-04#entry-api-uo-clickonobject)

<a name="entry-api-uo-clickonobject-uoclickonobject"></a>
## UO.ClickOnObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clickonobject-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClickOnObject(object? objID);
```

Envía un solo clic en un objeto a través de GameActions.SingleClick.

<a name="entry-api-uo-clickonobject-parámetros"></a>
### Parámetros

- `objID` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

<a name="entry-api-uo-clickonobject-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-clickonobject-comportamiento"></a>
### Comportamiento

- Click resuelve el enlace a través de ObjectChecked. ClickOnObject primero usa Arg para serial y llama a Click(int). Esta es una solicitud de firma/información del artículo, no DoubleClick o uso del artículo. La respuesta del servidor llega de forma asincrónica.

<a name="entry-api-uo-clickonobject-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clickonobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-1-haga-clic-en-el-personaje---guión-directo"></a>
#### 1. Haga clic en el personaje - guión directo

**Parámetros y flujo de ejecución:**

- Se envía un solo clic a self.

```csharp
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-2-haga-clic-en-el-último-objetivo-función-de-secuencia-de-comandos"></a>
#### 2. Haga clic en el último objetivo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Antes de enviar, se comprueba la existencia local del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clickonobject-3-harán-clic-en-la-mochila---clase-de-guión"></a>
#### 3. Harán clic en la mochila - clase de guión

**Parámetros y flujo de ejecución:**

- Un solo clic en una mochila no la abre como si se hiciera doble clic en ella.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clickonobject-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clickonobject-uoclickonobjectobjid--uoclickonobjectany"></a>
#### `UO.ClickOnObject(objID)` — `UO.ClickOnObject(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-e06e1aab57c89ed6).
- [`InjectionScript.Runtime.InjectionApiUO.Click`](ES-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienthide"></a>

[Українська](UO-Commands-04#entry-api-uo-clienthide) · [Русский](RU-UO-Commands-04#entry-api-uo-clienthide) · [English](EN-UO-Commands-03#entry-api-uo-clienthide) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienthide) · [Français](FR-UO-Commands-04#entry-api-uo-clienthide) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienthide) · [Español](ES-UO-Commands-04#entry-api-uo-clienthide) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienthide) · [日本語](JA-UO-Commands-04#entry-api-uo-clienthide) · [한국어](KO-UO-Commands-04#entry-api-uo-clienthide)

<a name="entry-api-uo-clienthide-uoclienthide"></a>
## UO.ClientHide

Hide oculta localmente un objeto cargado sin usar Hiding. Resend/Resync cancela esta ocultación y restaura el estado de dibujo anterior, incluso tras varios Hide. Los datos y el indicador Hidden del servidor no cambian.


[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clienthide-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.ClientHide(object? objID);
```

Oculta serial un artículo cargado u otro personaje solo en la pantalla ClassicUO, incluidos contenedores, muñecos de papel y artículos equipados.

<a name="entry-api-uo-clienthide-parámetros"></a>
### Parámetros

- `objID` — Serie del objeto cargado específico: int o cadena hexadecimal/decimal. Esto no es graphic/type. Para un nombre guardado, use GetSerial(nombre). El parámetro es obligatorio; la vista no aparece.

<a name="entry-api-uo-clienthide-valor-devuelto"></a>
### Valor devuelto

int 1 después de transmitir el comando del puente. El resultado histórico no confirma la presencia del objeto: incluso para un puente serial o self desconocido genera un error y el tiempo de ejecución devuelve 1. No utilice este valor como prueba para ocultarse correctamente. Los metadatos de compatibilidad muestran object?.

<a name="entry-api-uo-clienthide-comportamiento"></a>
### Comportamiento

- Se requiere exactamente un argumento. Para seleccionar con el mouse, use UO.Hide().
- Hide(serial) actúa inmediatamente sobre un objeto cargado conocido. Pase serial de una pila/elemento específico en lugar de graphic/type. La pila seleccionada se oculta por completo, independientemente de la Cantidad.
- El artículo permanece en el contenedor: la cantidad, el propietario, el contenido y el estado del servidor no cambian. FindType/GetContent todavía puede encontrarlo. Ocultar no es un filtro de búsqueda, transferencia, eliminación, habilidad de ocultación o invisibilidad del lado del servidor.
- El contenedor normal, la ventana de comercio y la cuadrícula de botín no dibujan el elemento oculto y no aceptan clics/arrastres sobre él. La bandera persiste cuando la ventana se reconstruye y se vuelve a abrir mientras el mismo objeto cargado está en uso.
- El objeto equipado desaparece del muñeco de papel, de la ranura pequeña y de la imagen del personaje. Permanece equipado: la capa, armadura y estado en el servidor no cambian. La bata oculta ya no se superpone a la ropa interior. La imagen del personaje en el administrador se actualiza usando la misma bandera; la lista del equipo real permanece disponible.
- Hide no oculta su propio carácter, terreno y estática. El inexistente serial da un mensaje. Ocultar la bolsa en sí no cierra la ventana de contenido que ya está abierta, ni oculta automáticamente cada elemento incluido.
- No hay ningún comando Mostrar por separado en el API actual. Ocultar pertenece a la instancia del objeto cargado: eliminarlo del mundo del cliente y cargarlo nuevamente (por ejemplo, al volver a conectarse) restablece la bandera. Simplemente cerrar/abrir un cofre no es una forma garantizada de devolver un artículo.

<a name="entry-api-uo-clienthide-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clienthide-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienthide-1-ocultar-elemento-por-id-conocido---script-directo"></a>
#### 1. Ocultar elemento por ID conocido - script directo

**Parámetros y flujo de ejecución:**

- ObjID es un elemento específico, no su type. Desaparece del display permaneciendo en su contenedor.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-2-ocultar-pila-encontrada-función-de-secuencia-de-comandos"></a>
#### 2. Ocultar pila encontrada: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- FindType busca graphic 0x0EED de cualquier color en backpack. El serial devuelto se transmite a ClientHide; toda la pila está completamente oculta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-3-usar-objeto-con-nombre-clase-de-secuencia-de-comandos"></a>
#### 3. Usar objeto con nombre: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- GetSerial resuelve el nombre de la decoración previamente guardada. Primero se debe cargar el artículo, como abrir su contenedor.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienthide-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-7c38c5d10758ead5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](ES-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientinfo"></a>

[Українська](UO-Commands-04#entry-api-uo-clientinfo) · [Русский](RU-UO-Commands-04#entry-api-uo-clientinfo) · [English](EN-UO-Commands-03#entry-api-uo-clientinfo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientinfo) · [Français](FR-UO-Commands-04#entry-api-uo-clientinfo) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientinfo) · [Español](ES-UO-Commands-04#entry-api-uo-clientinfo) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientinfo) · [日本語](JA-UO-Commands-04#entry-api-uo-clientinfo) · [한국어](KO-UO-Commands-04#entry-api-uo-clientinfo)

<a name="entry-api-uo-clientinfo-uoclientinfo"></a>
## UO.ClientInfo

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clientinfo-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.ClientInfo();
```

Lee información breve sobre el cliente en ejecución.

<a name="entry-api-uo-clientinfo-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clientinfo-valor-devuelto"></a>
### Valor devuelto

Matriz de tres string: [0] - nombre del producto, [1] - versión del cliente en ejecución, [2] - directorio del cliente. Los índices comienzan con 0. Esta no es la cadena JSON ni es un diccionario.

<a name="entry-api-uo-clientinfo-comportamiento"></a>
### Comportamiento

- Los datos se leen de RuntimeProductName, RuntimeProductVersion y ClientPath. El comando no cambia nada y no envía nada al servidor.
- Utilice ArrayLength antes de indexar en una función auxiliar general. No confunda la información del cliente con las estadísticas del personaje o la versión del servidor.
- Lee información sobre el cliente ClassicUO actual.

<a name="entry-api-uo-clientinfo-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clientinfo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clientinfo-1-leer-los-tres-campos-guión-directo"></a>
#### 1. Leer los tres campos: guión directo

**Parámetros y flujo de ejecución:**

- 0 - producto, 1 - versión, 2 - catálogo. El valor de la versión se toma al inicio; en el ejemplo no está arreglado.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="entry-api-uo-clientinfo-2-bucle-a-través-de-la-matriz---función-de-script"></a>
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

<a name="entry-api-uo-clientinfo-3-función-completa-de-recuperación-de-firma-del-cliente-clase-de-secuencia-de-comandos"></a>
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
<a name="entry-api-uo-clientinfo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clientinfo-uoclientinfo--uoclientinfo"></a>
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


<a name="entry-api-uo-clientmarkchar"></a>

[Українська](UO-Commands-04#entry-api-uo-clientmarkchar) · [Русский](RU-UO-Commands-04#entry-api-uo-clientmarkchar) · [English](EN-UO-Commands-03#entry-api-uo-clientmarkchar) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientmarkchar) · [Français](FR-UO-Commands-04#entry-api-uo-clientmarkchar) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientmarkchar) · [Español](ES-UO-Commands-04#entry-api-uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientmarkchar) · [日本語](JA-UO-Commands-04#entry-api-uo-clientmarkchar) · [한국어](KO-UO-Commands-04#entry-api-uo-clientmarkchar)

<a name="entry-api-uo-clientmarkchar-uoclientmarkchar"></a>
## UO.ClientMarkChar

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clientmarkchar-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

Actualiza las etiquetas del cliente LastTarget y/o LastAttack.

<a name="entry-api-uo-clientmarkchar-parámetros"></a>
### Parámetros

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 - ambos. Otros valores imprimen un error.
- `id` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

<a name="entry-api-uo-clientmarkchar-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-clientmarkchar-comportamiento"></a>
### Comportamiento

- ClientMarkChar modifica los objetivos guardados sin enviar un ataque ni responder al objetivo del servidor. Los comandos posteriores pueden usar la nueva etiqueta.

<a name="entry-api-uo-clientmarkchar-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clientmarkchar-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="entry-api-uo-clientmarkchar-1-actualización-lasttarget---script-directo"></a>
#### 1. Actualización LastTarget - script directo

**Parámetros y flujo de ejecución:**

- El objetivo guardado se convierte en tu propio personaje.

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="entry-api-uo-clientmarkchar-2-actualizar-ambas-etiquetas---función-de-script"></a>
#### 2. Actualizar ambas etiquetas - función de script

**Parámetros y flujo de ejecución:**

- El último destino se utiliza para ambas etiquetas de cliente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientmarkchar-3-acción-incorrecta-clase-de-secuencia-de-comandos"></a>
#### 3. Acción incorrecta: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Cero no forma parte del conjunto de acciones y genera un mensaje de error.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientmarkchar-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**Parámetros:** `actionIndex` (Any), `id` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](ES-Runtime-Helpers-C#helper-c93867236dc9ea37).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](ES-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientpath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientpath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientpath) · [English](EN-UO-Commands-03#entry-api-uo-clientpath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientpath) · [Français](FR-UO-Commands-04#entry-api-uo-clientpath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientpath) · [Español](ES-UO-Commands-04#entry-api-uo-clientpath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientpath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientpath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientpath)

<a name="entry-api-uo-clientpath-uoclientpath"></a>
## UO.ClientPath

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clientpath-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.ClientPath();
```

Devuelve el directorio de instalación/ejecutable del cliente.

<a name="entry-api-uo-clientpath-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clientpath-valor-devuelto"></a>
### Valor devuelto

string: ruta al directorio. No es bool, ni una matriz, ni ID. Una ruta vacía significa que el valor no está disponible; no lo use como su carpeta de trabajo actual predeterminada.

<a name="entry-api-uo-clientpath-comportamiento"></a>
### Comportamiento

- Lea CUOEnviroment.ExecutablePath. Esta no es una ruta de conducción, una lista de puntos de referencia, una carpeta de secuencias de comandos ni una ruta a los datos del juego.
- El comando solo lee la ruta, no abre, crea ni guarda nada. No se debe asumir el delimitador final; el ejemplo auxiliar lo agrega si es necesario.
- El nombre es el nombre del juego/cliente API y se escribe con UO. ClientPath devuelve el directorio del cliente, ClientProfilePath devuelve el directorio del perfil activo.

<a name="entry-api-uo-clientpath-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clientpath-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientpath-1-ruta-de-lectura-guión-directo"></a>
#### 1. Ruta de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. carpeta - cadena; un valor vacío se procesa por separado.

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-2-comparar-la-carpeta-del-cliente-con-la-carpeta-del-perfil-función-de-secuencia-de-comandos"></a>
#### 2. Comparar la carpeta del cliente con la carpeta del perfil: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Estas carpetas tienen diferentes propósitos. El script genera ambas líneas sin cambiar la configuración o el perfil.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-3-función-completa-para-construir-la-ruta-a-su-archivo---clase-de-script"></a>
#### 3. Función completa para construir la ruta a su archivo - clase de script

**Parámetros y flujo de ejecución:**

- ChildPath se muestra en su totalidad: la carpeta es el directorio resultante, la hoja es el nombre del archivo. Esta es una concatenación de cadenas para un nombre determinado, no un normalizador de ruta universal.
- El archivo no se crea ni se lee; Primero puedes comprobar la cadena resultante.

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
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientpath-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**Parámetros:** Sin parámetros.

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-cd6115196f08b7e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](ES-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprint"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprint) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprint) · [English](EN-UO-Commands-03#entry-api-uo-clientprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprint) · [Français](FR-UO-Commands-04#entry-api-uo-clientprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprint) · [Español](ES-UO-Commands-04#entry-api-uo-clientprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprint) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprint) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprint)

<a name="entry-api-uo-clientprint-uoclientprint"></a>
## UO.ClientPrint

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clientprint-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClientPrint(object? text);
```

Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.

<a name="entry-api-uo-clientprint-parámetros"></a>
### Parámetros

<a name="entry-api-uo-clientprint-valor-devuelto"></a>
### Valor devuelto

Una llamada a un método con un tipo de retorno `void` se escribe como una declaración independiente C#; el resultado no se puede asignar ni comprobar. Completar la declaración no constituye una confirmación por parte del servidor del juego.

<a name="entry-api-uo-clientprint-comportamiento"></a>
### Comportamiento

- El mensaje va al área inferior izquierda de la ventana del juego y al registro local. Hay una copia disponible en la salida IDE. En el registro general del manager, habilita el filtro de mensajes de script: la entrada está disponible sin la ventana del juego. El filtro de mensajes del sistema del servidor no selecciona dichos registros. El paquete de voz de la red no se envía. Para la inscripción sobre la cabeza hay UO.CharPrint.
- `UO.Print` agrega una nueva entrada al registro de mensajes del juego: primero lea o guarde la cadena/resultado de búsqueda deseado, luego registre el mensaje de diagnóstico. En un bucle rápido, registre mensajes cuando se produzcan cambios en lugar de cada iteración.
- Se utiliza el color de los mensajes del sistema de este tiempo de ejecución de script: inicialmente 0x0440, cambiado UO.ConColor. Esta es una entrada local; el nombre del comando no significa enviarlo al servidor.
- [UO.Print](ES-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](ES-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](ES-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](ES-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-clientprint-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clientprint-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente sin valor de retorno (`void`). El texto del mensaje aparece directamente en la llamada.

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="entry-api-uo-clientprint-1-breve-reportaje---guión-directo"></a>
#### 1. Breve reportaje - guión directo

**Parámetros y flujo de ejecución:**

- procesado=12: número de demostración de elementos ya procesados. Convert.ToString lo convierte en una cadena. Este ejemplo sólo informa un número; no transfiere los objetos en sí.

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-clientprint-2-advertencia-de-sobrecarga-función-de-secuencia-de-comandos"></a>
#### 2. Advertencia de sobrecarga: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se leen el peso y el máximo del personaje. Un máximo cero/desconocido no se considera una sobrecarga. Si el peso >= máximo, se imprime una línea y termina Principal; Los artículos no se desechan.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprint-3-informar-únicamente-de-cambios-de-peso-clase-de-secuencia-de-comandos"></a>
#### 3. Informar únicamente de cambios de peso: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Main recuerda el peso, espera 1000 milisegundos y llama al ReportWeight completamente declarado. El asistente imprime solo si el peso ha cambiado y devuelve el nuevo peso para la siguiente verificación. No crea por sí solo un bucle infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprint-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**Parámetros:** `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-fb3378221a657d3f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprintex"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprintex) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprintex) · [English](EN-UO-Commands-03#entry-api-uo-clientprintex) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprintex) · [Français](FR-UO-Commands-04#entry-api-uo-clientprintex) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprintex) · [Español](ES-UO-Commands-04#entry-api-uo-clientprintex) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprintex) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprintex) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprintex)

<a name="entry-api-uo-clientprintex-uoclientprintex"></a>
## UO.ClientPrintEx

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clientprintex-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

Crea una inscripción visible solo para usted sobre el objeto cargado: por ejemplo, una marca del objetivo seleccionado o una advertencia sobre su personaje. Este no es el discurso del personaje ni el mensaje en la parte inferior de la ventana del juego.

<a name="entry-api-uo-clientprintex-parámetros"></a>
### Parámetros

- `senderID` es la serie del objeto, no graphic/type o una coordenada. UO.CharPrint en forma de tres argumentos también comprende self, lasttarget y los nombres de objetos almacenados. Para SenderID en UO.ClientPrintEx use un número, como UO.Hex2Int(UO.GetSerial("self")); Los alias de cadena no se resuelven como objetos allí.
- `color` es UO hue, no RGB. Se toman los bits 16 menos significativos del número; 0x0044 es un ejemplo. -1 se convierte en 0xFFFF en lugar de significar "cualquier color". El color ConColor no se utiliza aquí.
- `font`: número de fuente UO, no el tamaño en puntos ni el nombre de fuente de Windows. El número está limitado al rango 0..255; La disponibilidad de una fuente específica depende de los archivos del juego. En el ejemplo, 3 es el número de fuente normal.

<a name="entry-api-uo-clientprintex-valor-devuelto"></a>
### Valor devuelto

Una llamada a un método con un tipo de retorno `void` se escribe como una declaración independiente C#; el resultado no se puede asignar ni comprobar. Completar la declaración no constituye una confirmación por parte del servidor del juego.

<a name="entry-api-uo-clientprintex-comportamiento"></a>
### Comportamiento

- El objeto debe existir en el mundo cargado y no debe eliminarse; El texto vacío o el objetivo faltante no se dibujan. El comando no descarga el objeto del servidor. El servidor y otros jugadores no reciben este mensaje. Sin la ventana del juego, la inscripción no se puede ver en el mundo; no reemplaza el syslog del administrador.
- UO.CharPrint(color, msg) selecciona su personaje. UO.CharPrint(id, color, msg) selecciona el objeto especificado. Ambos formularios utilizan la fuente 3. UO.ClientPrintEx requiere los cuatro argumentos en el orden ID del remitente, Color, Fuente, Texto.
- El número de fuente es UO, no el tamaño en puntos ni el nombre de fuente de Windows. El número está limitado al rango 0..255; La disponibilidad de una fuente específica depende de los archivos del juego. En el ejemplo, 3 es el número de fuente normal.
- GetSerial devuelve una cadena hexadecimal. Hex2Int lo convierte en un int antes de compararlo con el número 0; la cadena "0x00000000" no se puede marcar como el número 0.
- [UO.Print](ES-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](ES-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](ES-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](ES-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-clientprintex-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clientprintex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-1-uoclientprintex---1---guión-directo"></a>
#### 1. UO.ClientPrintEx - 1 - guión directo

**Parámetros y flujo de ejecución:**

- La primera forma CharPrint coloca Listo encima de su carácter. ClientPrintEx lo recibe serial a través de UO.Hex2Int(UO.GetSerial("self")) y pasa explícitamente la fuente a 3. La inscripción no incluye ningún modo de juego.
- GetSerial devuelve una cadena hexadecimal. Hex2Int lo convierte en un int antes de compararlo con el número 0; la cadena "0x00000000" no se puede marcar como el número 0.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-2-uoclientprintex--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.ClientPrintEx — 2 — función de secuencia de comandos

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
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprintex-3-uoclientprintex---3---clase-de-escenario"></a>
#### 3. UO.ClientPrintEx - 3 - clase de escenario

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
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprintex-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**Parámetros:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-70cefee220f133ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](ES-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprofilepath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprofilepath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprofilepath) · [English](EN-UO-Commands-04#entry-api-uo-clientprofilepath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprofilepath) · [Français](FR-UO-Commands-04#entry-api-uo-clientprofilepath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprofilepath) · [Español](ES-UO-Commands-04#entry-api-uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprofilepath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprofilepath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprofilepath)

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath"></a>
## UO.ClientProfilePath

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clientprofilepath-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.ClientProfilePath();
```

Devuelve el directorio del perfil del cliente actual.

<a name="entry-api-uo-clientprofilepath-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clientprofilepath-valor-devuelto"></a>
### Valor devuelto

string: ruta al directorio. No es bool, ni una matriz, ni ID. Una ruta vacía significa que el valor no está disponible; no lo use como su carpeta de trabajo actual predeterminada.

<a name="entry-api-uo-clientprofilepath-comportamiento"></a>
### Comportamiento

- Leer ProfileManager.ProfilePath; si el perfil aún no se ha seleccionado, se devuelve una cadena vacía. La llamada en sí no crea un perfil y no transfiere configuraciones.
- El comando solo lee la ruta, no abre, crea ni guarda nada. No se debe asumir el delimitador final; el ejemplo auxiliar lo agrega si es necesario.
- El nombre es el nombre del juego/cliente API y se escribe con UO. ClientPath devuelve el directorio del cliente, ClientProfilePath devuelve el directorio del perfil activo.

<a name="entry-api-uo-clientprofilepath-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clientprofilepath-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientprofilepath-1-ruta-de-lectura-guión-directo"></a>
#### 1. Ruta de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. carpeta - cadena; un valor vacío se procesa por separado.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-2-comparar-la-carpeta-del-cliente-con-la-carpeta-del-perfil-función-de-secuencia-de-comandos"></a>
#### 2. Comparar la carpeta del cliente con la carpeta del perfil: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Estas carpetas tienen diferentes propósitos. El script genera ambas líneas sin cambiar la configuración o el perfil.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-3-función-completa-para-construir-la-ruta-a-su-archivo---clase-de-script"></a>
#### 3. Función completa para construir la ruta a su archivo - clase de script

**Parámetros y flujo de ejecución:**

- ChildPath se muestra en su totalidad: la carpeta es el directorio resultante, la hoja es el nombre del archivo. Esta es una concatenación de cadenas para un nombre determinado, no un normalizador de ruta universal.
- El archivo no se crea ni se lee; Primero puedes comprobar la cadena resultante.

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprofilepath-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**Parámetros:** Sin parámetros.

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a7ddadfc918f28b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](ES-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientrequestobjecttarget"></a>

[Українська](UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequestobjecttarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequestobjecttarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequestobjecttarget)

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget"></a>
## UO.ClientRequestObjectTarget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clientrequestobjecttarget-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClientRequestObjectTarget();
```

Abre una mira local para seleccionar manualmente un elemento o personaje.

<a name="entry-api-uo-clientrequestobjecttarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clientrequestobjecttarget-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="entry-api-uo-clientrequestobjecttarget-comportamiento"></a>
### Comportamiento

- Se restablece el resultado anterior de este tiempo de ejecución. El comando regresa inmediatamente, sin esperar un clic.
- El resultado se lee ClientTargetResponse después de WaitForClientTargetResponse o ClientTargetResponsePresent.
- Al detener un procedimiento en ejecución se elimina el alcance que le pertenece en el marco más cercano. Si otra solicitud ya ha reemplazado el cursor, cancelarla no se ve afectada.
- Una cruz de interfaz de cliente no se puede utilizar simultáneamente para dos selecciones manuales independientes. No inicie una nueva solicitud hasta que la anterior haya sido procesada.

<a name="entry-api-uo-clientrequestobjecttarget-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clientrequestobjecttarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClientRequestObjectTarget");
UO.ClientRequestObjectTarget();
```

<a name="entry-api-uo-clientrequestobjecttarget-1-selecciona-un-elemento-o-personaje---guión-directo"></a>
#### 1. Selecciona un elemento o personaje - guión directo

**Parámetros y flujo de ejecución:**

- 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el resultado anterior.
- Una matriz de cinco campos indica el objeto seleccionado. el resultado[0] es serial, no type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequestobjecttarget-2-cancelar-es-una-respuesta-pero-no-un-objeto-función-de-script"></a>
#### 2. Cancelar es una respuesta, pero no un objeto: función de script

**Parámetros y flujo de ejecución:**

- CancelTarget cancela la selección local; la devolución de llamada devuelve un resultado vacío.
- ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceda al resultado[0] sin verificar la longitud.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequestobjecttarget-3-seleccione-el-objeto-y-guarde-la-referencia-con-nombre-clase-de-secuencia-de-comandos"></a>
#### 3. Seleccione el objeto y guarde la referencia con nombre: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La respuesta contiene cinco campos; serial está en el resultado[0]. El tiempo de espera y la cancelación no producen un serial utilizable.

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequestobjecttarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget--uoclientrequestobjecttarget"></a>
#### `UO.ClientRequestObjectTarget()` — `UO.ClientRequestObjectTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-80310dd9ab0dcfee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](ES-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientrequesttiletarget"></a>

[Українська](UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequesttiletarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequesttiletarget)

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clientrequesttiletarget-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ClientRequestTileTarget();
```

Abre una mira local para seleccionar manualmente un punto/mosaico u objeto.

<a name="entry-api-uo-clientrequesttiletarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clientrequesttiletarget-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="entry-api-uo-clientrequesttiletarget-comportamiento"></a>
### Comportamiento

- Se restablece el resultado anterior de este tiempo de ejecución. El comando regresa inmediatamente, sin esperar un clic.
- El resultado se lee ClientTargetResponse después de WaitForClientTargetResponse o ClientTargetResponsePresent.
- Al detener un procedimiento en ejecución se elimina el alcance que le pertenece en el marco más cercano. Si otra solicitud ya ha reemplazado el cursor, cancelarla no se ve afectada.
- Una cruz de interfaz de cliente no se puede utilizar simultáneamente para dos selecciones manuales independientes. No inicie una nueva solicitud hasta que la anterior haya sido procesada.

<a name="entry-api-uo-clientrequesttiletarget-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clientrequesttiletarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="entry-api-uo-clientrequesttiletarget-1-leer-las-coordenadas-del-mosaico-seleccionado---guión-directo"></a>
#### 1. Leer las coordenadas del mosaico seleccionado - guión directo

**Parámetros y flujo de ejecución:**

- resultado[1] - graphic, resultado[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial tiene un resultado[0] igual a 0.
- El tipo, las coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta matriz.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequesttiletarget-2-guarde-las-coordenadas-de-la-celda-seleccionada---función-de-script"></a>
#### 2. Guarde las coordenadas de la celda seleccionada - función de script

**Parámetros y flujo de ejecución:**

- Para la celda, X/Y/Z están en los campos 2/3/4. Cadenas de tiendas globales; graphic y serial no reemplazan las coordenadas aquí.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

<a name="entry-api-uo-clientrequesttiletarget-3-abortar-la-selección-de-celda-local---clase-de-script"></a>
#### 3. Abortar la selección de celda local - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget anula el cursor local. La presencia de una devolución de llamada después de la cancelación no significa la presencia de una selección exitosa.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequesttiletarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget--uoclientrequesttiletarget"></a>
#### `UO.ClientRequestTileTarget()` — `UO.ClientRequestTileTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-d4ab0f2e13bebcc3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](ES-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponse"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponse) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponse) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienttargetresponse) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponse) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponse)

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse"></a>
## UO.ClientTargetResponse

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clienttargetresponse-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.ClientTargetResponse();
```

Copia el resultado del último ClientRequest* local a una matriz.

<a name="entry-api-uo-clienttargetresponse-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clienttargetresponse-valor-devuelto"></a>
### Valor devuelto

Conjunto de cinco int: [0]=serial objeto (0 cerca del suelo/estático), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Se devuelve una matriz vacía antes de la selección, después de restablecerla mediante una nueva solicitud o tras una cancelación o selección inapropiada. Falta hue, mapa, índice de capa estática y atributo terrestre/estático. Este no es un objeto con campos con nombre.

<a name="entry-api-uo-clienttargetresponse-comportamiento"></a>
### Comportamiento

- La lectura no consume el resultado: se puede volver a leer. El nuevo ClientRequest* lo reemplaza.
- Siempre marque ArrayLength(resultado)=5 antes de acceder a los índices.

<a name="entry-api-uo-clienttargetresponse-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clienttargetresponse-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponse-1-selecciona-un-elemento-o-personaje---guión-directo"></a>
#### 1. Selecciona un elemento o personaje - guión directo

**Parámetros y flujo de ejecución:**

- 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el resultado anterior.
- Una matriz de cinco campos indica el objeto seleccionado. el resultado[0] es serial, no type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-2-leer-las-coordenadas-del-mosaico-seleccionado---función-de-script"></a>
#### 2. Leer las coordenadas del mosaico seleccionado - función de script

**Parámetros y flujo de ejecución:**

- resultado[1] - graphic, resultado[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial tiene un resultado[0] igual a 0.
- El tipo, las coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta matriz.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-3-cancelar-es-una-respuesta-pero-no-un-objeto---clase-de-script"></a>
#### 3. Cancelar es una respuesta, pero no un objeto - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget cancela la selección local; la devolución de llamada devuelve un resultado vacío.
- ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceda al resultado[0] sin verificar la longitud.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponse-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse--uoclienttargetresponse"></a>
#### `UO.ClientTargetResponse()` — `UO.ClientTargetResponse()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-3c581e99cee5b27f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](ES-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponsepresent"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponsepresent)

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent"></a>
## UO.ClientTargetResponsePresent

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-clienttargetresponsepresent-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Comprueba si se recibió una respuesta a la última solicitud de selección local.

<a name="entry-api-uo-clienttargetresponsepresent-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-clienttargetresponsepresent-valor-devuelto"></a>
### Valor devuelto

int 1: la devolución de llamada ya respondió, incluida la cancelación; 0: la nueva selección aún no se ha completado. El valor 1 no garantiza la existencia del objeto: cuando se cancela, ClientTargetResponse devuelve un Array vacío.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-clienttargetresponsepresent-comportamiento"></a>
### Comportamiento

- No indica la presencia de una vista del servidor y no describe la cola WaitTarget.
- Leer el resultado no borra este indicador; se restablece con el siguiente ClientRequest*.

<a name="entry-api-uo-clienttargetresponsepresent-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-clienttargetresponsepresent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ClientTargetResponsePresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponsepresent-1-cancelar-es-una-respuesta-pero-no-un-objeto-guión-sencillo"></a>
#### 1. Cancelar es una respuesta, pero no un objeto: guión sencillo

**Parámetros y flujo de ejecución:**

- CancelTarget cancela la selección local; la devolución de llamada devuelve un resultado vacío.
- ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceda al resultado[0] sin verificar la longitud.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponsepresent-2-verificar-la-preparación-después-de-seleccionar-un-objeto---función-de-script"></a>
#### 2. Verificar la preparación después de seleccionar un objeto - función de script

**Parámetros y flujo de ejecución:**

- Se comprueba tanto la preparación de la respuesta como su contenido. El signo 1 no es un objeto serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

<a name="entry-api-uo-clienttargetresponsepresent-3-encuesta-de-preparación-para-la-selección-de-celdas-clase-de-secuencia-de-comandos"></a>
#### 3. Encuesta de preparación para la selección de celdas: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El sondeo está limitado a cinco segundos. Si no hay respuesta, el cursor se cancela; Los campos X/Y/Z se leen solo a partir de la respuesta completa.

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponsepresent-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent--uoclienttargetresponsepresent"></a>
#### `UO.ClientTargetResponsePresent()` — `UO.ClientTargetResponsePresent()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-03a6165886209873).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](ES-Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientgump"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientgump) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientgump) · [English](EN-UO-Commands-04#entry-api-uo-closeclientgump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientgump) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientgump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientgump) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientgump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientgump) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientgump) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientgump)

<a name="entry-api-uo-closeclientgump-uocloseclientgump"></a>
## UO.CloseClientGump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-closeclientgump-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CloseClientGump(object? id);
```

Elimina los gumps del servidor local cuyo ServerSerial coincide con el ID pasado.

<a name="entry-api-uo-closeclientgump-parámetros"></a>
### Parámetros

- `id` es un gump ID int/numérico en comparación con ServerSerial. Este no es un índice de lista ni una publicación serial local.

<a name="entry-api-uo-closeclientgump-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-closeclientgump-comportamiento"></a>
### Comportamiento

- Itera a través de ServerGumpsUnsafe, crea una instantánea de todas las coincidencias y llama a Dispose. No envía el botón 0 ni el resultado del formulario al servidor. Si no hay coincidencias, nada cambia.

<a name="entry-api-uo-closeclientgump-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-closeclientgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="entry-api-uo-closeclientgump-1-cierre-el-primer-gump-con-id---guión-directo"></a>
#### 1. Cierre el primer gump con ID - guión directo

**Parámetros y flujo de ejecución:**

- GetGumpID proporciona el servidor ID; CloseClientGump elimina las ventanas locales coincidentes.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientgump-2-id-de-variable---función-de-script"></a>
#### 2. ID de variable - función de script

**Parámetros y flujo de ejecución:**

- Especifique ID del servidor deseado; no se aceptan coincidencias.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="entry-api-uo-closeclientgump-3-volver-a-cerrar---clase-de-secuencia-de-comandos"></a>
#### 3. Volver a cerrar - Clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de la primera eliminación, el segundo cierre generalmente ya no encuentra la ventana.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeclientgump-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-closeclientgump-uocloseclientgumpid--uocloseclientgumpany"></a>
#### `UO.CloseClientGump(id)` — `UO.CloseClientGump(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-85822abf6387f354).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](ES-Runtime-Helpers-F#helper-fe5fbb7fdda432f9): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientuiwindow"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientuiwindow) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientuiwindow) · [English](EN-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientuiwindow)

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindow"></a>
## UO.CloseClientUIWindow

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-closeclientuiwindow-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

Cierra la ventana del cliente local del tipo especificado para un objeto específico. Por ejemplo, puedes quitar el muñeco de papel del personaje, su estado o la ventana de la mochila. El comando no cierra el cliente del juego y no responde a los botones de activación del servidor.

<a name="entry-api-uo-closeclientuiwindow-parámetros"></a>
### Parámetros

- `uiWindowType` — Código de ventana numérico obligatorio: 0 — muñeco de papel (equipo), 1 — estado del personaje, 2 — perfil, 3 — contenedor. Esta es una lista separada de cuatro códigos, no el cuerpo graphic/type ni el ID server gump. Otros números no encuentran la ventana.
- `id` — Serie del objeto al que pertenece la ventana: carácter self/serial para los tipos 0..2, contenedor backpack/serial para el tipo 3. Acepta un número, una cadena hexadecimal o un alias de objeto resoluble. Este no es el número de ventana en la lista InfoGumps. Un alias de objeto desconocido se convierte en 0.

<a name="entry-api-uo-closeclientuiwindow-valor-devuelto"></a>
### Valor devuelto

void - sin valor. La llamada se escribe en una línea aparte, sin var resultado = y sin if UO.CloseClientUIWindow(...). Si no hay ninguna ventana abierta adecuada, no pasa nada; el comando no devuelve true/false.

<a name="entry-api-uo-closeclientuiwindow-comportamiento"></a>
### Comportamiento

- Ambos parámetros son obligatorios. Se comparan tanto la clase de ventana como LocalSerial. Llamar con (3, self) no significa mochila: la mochila requiere backpack.
- La omisión afecta a ventanas de este tipo abiertas, aún no destruidas/serial; todas las ventanas coincidentes se cierran en el hilo del juego. Las ventanas restantes permanecen abiertas.
- La interfaz se cierra, los elementos no se eliminan del contenedor y el personaje no desaparece del mundo. Es seguro repetirlo: si la ventana ya está cerrada, no hay coincidencia.
- Para diálogos del lado del servidor, estudie [UO.CloseSimpleGump](ES-UO-Commands-04#entry-api-uo-closesimplegump) y [UO.NumGumpButton](ES-UO-Commands-19#entry-api-uo-numgumpbutton); los códigos 0..3 de este comando no se aplican allí.

<a name="entry-api-uo-closeclientuiwindow-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-closeclientuiwindow-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-1-quita-tu-muñeca-de-papel---guión-directo"></a>
#### 1. Quita tu muñeca de papel - guión directo

**Parámetros y flujo de ejecución:**

- Sólo se cierra la ventana del equipo de tu personaje; su estado, perfil y mochila siguen siendo ventanas separadas.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-2-cierre-la-ventana-de-la-mochila-después-de-trabajar-con-cosas-función-de-script"></a>
#### 2. Cierre la ventana de la mochila después de trabajar con cosas: función de script

**Parámetros y flujo de ejecución:**

- Si la mochila no fue abierta, la acción no cambiará nada. Este comando no mueve elementos y no devuelve ningún resultado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientuiwindow-3-eliminar-el-estado-y-el-perfil-del-personaje-seleccionado---clase-de-escenario"></a>
#### 3. Eliminar el estado y el perfil del personaje seleccionado - clase de escenario

**Parámetros y flujo de ejecución:**

- 1 - estado, 2 - perfil. La identificación es serial del mobile seleccionado. ASC(texto,0) aquí analiza la cadena serial en un número con un 0 de repuesto. El procedimiento de usuario no promete nada sobre la presencia de una ventana; Ambas llamadas tienen Unidad.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeclientuiwindow-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**Parámetros:** `uiWindowType` (Any), `id` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-90ee0776a55f40f1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](ES-Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closehandle"></a>

[Українська](UO-Commands-05#entry-api-uo-closehandle) · [Русский](RU-UO-Commands-05#entry-api-uo-closehandle) · [English](EN-UO-Commands-04#entry-api-uo-closehandle) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closehandle) · [Français](FR-UO-Commands-04#entry-api-uo-closehandle) · [Italiano](IT-UO-Commands-04#entry-api-uo-closehandle) · [Español](ES-UO-Commands-04#entry-api-uo-closehandle) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closehandle) · [日本語](JA-UO-Commands-04#entry-api-uo-closehandle) · [한국어](KO-UO-Commands-04#entry-api-uo-closehandle)

<a name="entry-api-uo-closehandle-uoclosehandle"></a>
## UO.CloseHandle

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-closehandle-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CloseHandle();
```

Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.

<a name="entry-api-uo-closehandle-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-closehandle-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-closehandle-comportamiento"></a>
### Comportamiento

- CloseUO se envía al mismo puente.CloseHandle. La salida se ejecuta en el hilo del juego; si falta Client.Game, no hay ninguna acción. El comando no es apagar un gump separado.

<a name="entry-api-uo-closehandle-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-closehandle-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-1-terminar-cliente---script-directo"></a>
#### 1. Terminar cliente - Script directo

**Parámetros y flujo de ejecución:**

- La llamada solicita la finalización de la aplicación del cliente.

```csharp
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-2-condición-de-terminación-explícita-función-de-script"></a>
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
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closehandle-3-procedimiento-de-finalización-clase-de-script"></a>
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
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closehandle-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](ES-Runtime-Helpers-C#helper-cd31cbfe4370e6c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](ES-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closemenu"></a>

[Українська](UO-Commands-05#entry-api-uo-closemenu) · [Русский](RU-UO-Commands-05#entry-api-uo-closemenu) · [English](EN-UO-Commands-04#entry-api-uo-closemenu) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closemenu) · [Français](FR-UO-Commands-04#entry-api-uo-closemenu) · [Italiano](IT-UO-Commands-04#entry-api-uo-closemenu) · [Español](ES-UO-Commands-04#entry-api-uo-closemenu) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closemenu) · [日本語](JA-UO-Commands-04#entry-api-uo-closemenu) · [한국어](KO-UO-Commands-04#entry-api-uo-closemenu)

<a name="entry-api-uo-closemenu-uoclosemenu"></a>
## UO.CloseMenu

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-closemenu-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CloseMenu();
```

Cancela todos los menús del servidor antiguo activo mediante CancelForBadNewbie.

<a name="entry-api-uo-closemenu-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-closemenu-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-closemenu-comportamiento"></a>
### Comportamiento

- Itera a través de la instantánea ServerMenus y descarta cada modelo. No elimina los enlaces de menú automáticos y no cierra ventanas de interfaz/gump arbitrarias.

<a name="entry-api-uo-closemenu-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-closemenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-1-cancelar-menús-abiertos---script-directo"></a>
#### 1. Cancelar menús abiertos - script directo

**Parámetros y flujo de ejecución:**

- La cancelación se aplica a los menús antiguos de MenuGump/servidor.

```csharp
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-2-quitar-ganchos-y-cancelar-menú---función-de-script"></a>
#### 2. Quitar ganchos y cancelar menú - función de script

**Parámetros y flujo de ejecución:**

- La selección automática y los menús abiertos se manejan mediante comandos separados.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="entry-api-uo-closemenu-3-cancelar-después-de-la-vista-clase-de-secuencia-de-comandos"></a>
#### 3. Cancelar después de la vista: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se guarda una instantánea de la lista en elementos incluso después de cancelar el menú.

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closemenu-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-closemenu-uoclosemenu--uoclosemenu"></a>
#### `UO.CloseMenu()` — `UO.CloseMenu()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-2101e20177ad39a6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](ES-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closesimplegump"></a>

[Українська](UO-Commands-05#entry-api-uo-closesimplegump) · [Русский](RU-UO-Commands-05#entry-api-uo-closesimplegump) · [English](EN-UO-Commands-04#entry-api-uo-closesimplegump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closesimplegump) · [Français](FR-UO-Commands-04#entry-api-uo-closesimplegump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closesimplegump) · [Español](ES-UO-Commands-04#entry-api-uo-closesimplegump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closesimplegump) · [日本語](JA-UO-Commands-04#entry-api-uo-closesimplegump) · [한국어](KO-UO-Commands-04#entry-api-uo-closesimplegump)

<a name="entry-api-uo-closesimplegump-uoclosesimplegump"></a>
## UO.CloseSimpleGump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-closesimplegump-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

Cierra localmente un servidor gump que puede cerrarse mediante un índice estricto.

<a name="entry-api-uo-closesimplegump-parámetros"></a>
### Parámetros

- `gumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="entry-api-uo-closesimplegump-valor-devuelto"></a>
### Valor devuelto

void - no devuelve nada. El resultado no debe interpretarse como una confirmación del servidor o bool.

<a name="entry-api-uo-closesimplegump-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Índice no válido y NoClose no cambian nada. El comando no envía la respuesta del botón al servidor. Para esta respuesta, utilice SendGumpSelect.
- El cierre modifica la lista y los índices. Para un cierre masivo, recorra la lista desde el último índice hasta el primero.

<a name="entry-api-uo-closesimplegump-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-closesimplegump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-1-cerrar-la-primera-ventana---guión-directo"></a>
#### 1. Cerrar la primera ventana - guión directo

**Parámetros y flujo de ejecución:**

- 0 es un índice, no ID. Si la ventana prohíbe cerrarse, permanece abierta.

```csharp
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-2-cerrar-todas-las-ventanas-habilitadas---función-de-script"></a>
#### 2. Cerrar todas las ventanas habilitadas - función de script

**Parámetros y flujo de ejecución:**

- El recorrido inverso reduce el impacto de los cambios de índice posteriores al cierre. Al abrir nuevas ventanas en paralelo, consulte la lista nuevamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closesimplegump-3-guardar-información-antes-de-cerrar---clase-de-script"></a>
#### 3. Guardar información antes de cerrar - clase de script

**Parámetros y flujo de ejecución:**

- info[1] - GumpID guardado. La acción no devuelve nada, por lo que el resultado no se asigna a la variable.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closesimplegump-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**Parámetros:** `gumpIndex` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-306d12871cfc2393).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](ES-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeuo"></a>

[Українська](UO-Commands-05#entry-api-uo-closeuo) · [Русский](RU-UO-Commands-05#entry-api-uo-closeuo) · [English](EN-UO-Commands-04#entry-api-uo-closeuo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeuo) · [Français](FR-UO-Commands-04#entry-api-uo-closeuo) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeuo) · [Español](ES-UO-Commands-04#entry-api-uo-closeuo) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeuo) · [日本語](JA-UO-Commands-04#entry-api-uo-closeuo) · [한국어](KO-UO-Commands-04#entry-api-uo-closeuo)

<a name="entry-api-uo-closeuo-uocloseuo"></a>
## UO.CloseUO

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-closeuo-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.CloseUO();
```

Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.

<a name="entry-api-uo-closeuo-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-closeuo-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-closeuo-comportamiento"></a>
### Comportamiento

- CloseUO se envía al mismo puente.CloseHandle. La salida se ejecuta en el hilo del juego; si falta Client.Game, no hay ninguna acción. El comando no es apagar un gump separado.

<a name="entry-api-uo-closeuo-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-closeuo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-1-terminar-cliente---script-directo"></a>
#### 1. Terminar cliente - Script directo

**Parámetros y flujo de ejecución:**

- La llamada solicita la finalización de la aplicación del cliente.

```csharp
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-2-condición-de-terminación-explícita-función-de-script"></a>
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

<a name="entry-api-uo-closeuo-3-procedimiento-de-finalización-clase-de-script"></a>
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
<a name="entry-api-uo-closeuo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-closeuo-uocloseuo--uocloseuo"></a>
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


<a name="entry-api-uo-coldresist"></a>

[Українська](UO-Commands-05#entry-api-uo-coldresist) · [Русский](RU-UO-Commands-05#entry-api-uo-coldresist) · [English](EN-UO-Commands-04#entry-api-uo-coldresist) · [Deutsch](DE-UO-Commands-04#entry-api-uo-coldresist) · [Français](FR-UO-Commands-04#entry-api-uo-coldresist) · [Italiano](IT-UO-Commands-04#entry-api-uo-coldresist) · [Español](ES-UO-Commands-04#entry-api-uo-coldresist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-coldresist) · [日本語](JA-UO-Commands-04#entry-api-uo-coldresist) · [한국어](KO-UO-Commands-04#entry-api-uo-coldresist)

<a name="entry-api-uo-coldresist-uocoldresist"></a>
## UO.ColdResist

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-coldresist-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.ColdResist();
```

Lee el campo de resistencia del personaje actual: frío.

<a name="entry-api-uo-coldresist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-coldresist-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="entry-api-uo-coldresist-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.ColdResistance si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Los campos elementales vienen en formato extendido CharacterStatus (0x11), type >= 4. El comando en sí no verifica la época del servidor. El estado compacto/antiguo sin estos campos deja el caché anterior; El nuevo jugador es inicialmente 0. La resistencia al veneno no es una bandera Poisoned; Tampoco es una habilidad de resistencia a hechizos.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-coldresist-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-coldresist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.ColdResist();
UO.Print("ColdResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-coldresist-1-imprimir-valor-guardado---script-directo"></a>
#### 1. Imprimir valor guardado - script directo

**Parámetros y flujo de ejecución:**

- El valor almacena el resultado de una llamada. Convertir.ToString formatea el número del registro. No hay argumentos: puedes leer tu propio personaje.

```csharp
var value = UO.ColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-coldresist-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- Entre antes y después hay UO.Wait(500) milisegundos; la diferencia puede ser negativa. Es posible que se pierdan actualizaciones provisionales. La pausa se refiere al ejemplo, no al retraso API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ColdResist();
    await Delay(500);
    var after = UO.ColdResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-coldresist-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ColdResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-coldresist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-coldresist-uocoldresist--uocoldresist"></a>
#### `UO.ColdResist()` — `UO.ColdResist()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-54c7b278180982ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](ES-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-colorprint"></a>

[Українська](UO-Commands-05#entry-api-uo-colorprint) · [Русский](RU-UO-Commands-05#entry-api-uo-colorprint) · [English](EN-UO-Commands-04#entry-api-uo-colorprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-colorprint) · [Français](FR-UO-Commands-04#entry-api-uo-colorprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-colorprint) · [Español](ES-UO-Commands-04#entry-api-uo-colorprint) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-colorprint) · [日本語](JA-UO-Commands-04#entry-api-uo-colorprint) · [한국어](KO-UO-Commands-04#entry-api-uo-colorprint)

<a name="entry-api-uo-colorprint-uocolorprint"></a>
## UO.ColorPrint

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-colorprint-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ColorPrint(object? color, object? msg);
```

Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.

<a name="entry-api-uo-colorprint-parámetros"></a>
### Parámetros

- `color` - UO hue, no RGB. Número o cadena hexadecimal; el puente utiliza los bits bajos 16. No confundir con graphic/type. 0x0044 en el ejemplo es el hue seleccionado. Sin color se utiliza hue 0x03B2. UO.Print(text, color) acepta texto primero; UO.ColorPrint(color, text) – color primero.

<a name="entry-api-uo-colorprint-valor-devuelto"></a>
### Valor devuelto

Una llamada a un método con un tipo de retorno `void` se escribe como una declaración independiente C#; el resultado no se puede asignar ni comprobar. Completar la declaración no constituye una confirmación por parte del servidor del juego.

<a name="entry-api-uo-colorprint-comportamiento"></a>
### Comportamiento

- El mensaje va al área inferior izquierda de la ventana del juego y al registro local. Hay una copia disponible en la salida IDE. En el registro general del manager, habilita el filtro de mensajes de script: la entrada está disponible sin la ventana del juego. El filtro de mensajes del sistema del servidor no selecciona dichos registros. El paquete de voz de la red no se envía. Para la inscripción sobre la cabeza hay UO.CharPrint.
- `UO.Print` agrega una nueva entrada al registro de mensajes del juego: primero lea o guarde la cadena/resultado de búsqueda deseado, luego registre el mensaje de diagnóstico. En un bucle rápido, registre mensajes cuando se produzcan cambios en lugar de cada iteración.
- Sin color, se utiliza hue 0x03B2. UO.Print(text, color) acepta texto primero; UO.ColorPrint(color, text) – color primero.
- [UO.Print](ES-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](ES-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](ES-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](ES-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-colorprint-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-colorprint-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente sin valor de retorno (`void`). El texto del mensaje aparece directamente en la llamada.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="entry-api-uo-colorprint-1-breve-reportaje---guión-directo"></a>
#### 1. Breve reportaje - guión directo

**Parámetros y flujo de ejecución:**

- procesado=12: número de demostración de elementos ya procesados. Convert.ToString lo convierte en una cadena. Este ejemplo sólo informa un número; no transfiere los objetos en sí.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-colorprint-2-advertencia-de-sobrecarga-función-de-secuencia-de-comandos"></a>
#### 2. Advertencia de sobrecarga: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se leen el peso y el máximo del personaje. Un máximo cero/desconocido no se considera una sobrecarga. Si el peso >= máximo, se imprime una línea y termina Principal; Los artículos no se desechan.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-colorprint-3-informar-únicamente-de-cambios-de-peso-clase-de-secuencia-de-comandos"></a>
#### 3. Informar únicamente de cambios de peso: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Main recuerda el peso, espera 1000 milisegundos y llama al ReportWeight completamente declarado. El asistente imprime solo si el peso ha cambiado y devuelve el nuevo peso para la siguiente verificación. No crea por sí solo un bucle infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-colorprint-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**Parámetros:** `color` (Any), `msg` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](ES-Runtime-Helpers-5#helper-5728cbe63315896a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ES-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-commandprefix"></a>

<a name="entry-api-uo-commandprefix-uo-commandprefix"></a>
<a name="entry-api-uo-commandprefix-uocommandprefix"></a>
## UO.CommandPrefix

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-commandprefix)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix)

<a name="entry-api-uo-commandprefix-uo-commandprefix-signatures"></a>
<a name="entry-api-uo-commandprefix-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-purpose"></a>
<a name="entry-api-uo-commandprefix-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — prefijo de órdenes del chat.

<a name="entry-api-uo-commandprefix-uo-commandprefix-parameters"></a>
<a name="entry-api-uo-commandprefix-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `string` | Entre 1 y 8 caracteres, no solo espacios y sin CR/LF/TAB. El nuevo prefijo se usa en la siguiente entrada del chat. |

Sin parámetros. → getter.

<a name="entry-api-uo-commandprefix-uo-commandprefix-returns"></a>
<a name="entry-api-uo-commandprefix-valor-devuelto"></a>
### Valor devuelto

`string` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `","`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-ownership"></a>
<a name="entry-api-uo-commandprefix-ámbito"></a>
### Ámbito

Este es un ajuste compartido del host para el personaje o sesión actual. Es una excepción explícita a los ajustes locales de ejecución; el script y el chat modifican la misma configuración validada.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-commandprefix-uo-commandprefix-behavior"></a>
<a name="entry-api-uo-commandprefix-comportamiento-real"></a>
### Comportamiento real

El prefijo elige el analizador existente del chat. Cambiarlo no envía palabras al servidor ni convierte texto corriente en código C#.

`Profile.CommandPrefix → BadNewbieInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-examples"></a>
<a name="entry-api-uo-commandprefix-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-chat"></a>
<a name="entry-api-uo-commandprefix-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-related"></a>
<a name="entry-api-uo-commandprefix-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)


<a name="entry-api-uo-concolor"></a>

[Українська](UO-Commands-05#entry-api-uo-concolor) · [Русский](RU-UO-Commands-05#entry-api-uo-concolor) · [English](EN-UO-Commands-04#entry-api-uo-concolor) · [Deutsch](DE-UO-Commands-04#entry-api-uo-concolor) · [Français](FR-UO-Commands-04#entry-api-uo-concolor) · [Italiano](IT-UO-Commands-04#entry-api-uo-concolor) · [Español](ES-UO-Commands-04#entry-api-uo-concolor) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-concolor) · [日本語](JA-UO-Commands-05#entry-api-uo-concolor) · [한국어](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-concolor-uoconcolor"></a>
## UO.ConColor

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-concolor-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ConColor(object? color);
```

Establece UO hue para mensajes del sistema posteriores de este tiempo de ejecución de script.

<a name="entry-api-uo-concolor-parámetros"></a>
### Parámetros

- `color` - UO hue, no RGB. Número o cadena hexadecimal; el puente utiliza los bits 16 bajos. No confundir con graphic/type. 0x0044 en el ejemplo es el hue seleccionado.

<a name="entry-api-uo-concolor-valor-devuelto"></a>
### Valor devuelto

Una llamada a un método con un tipo de retorno `void` se escribe como una declaración independiente C#; el resultado no se puede asignar ni comprobar. Completar la declaración no constituye una confirmación por parte del servidor del juego.

<a name="entry-api-uo-concolor-comportamiento"></a>
### Comportamiento

- Afecta a los siguientes UO.ClientPrint, UO.AddToJournal y UO.AddToSystemJournal. No cambia el color de las líneas anteriores, no cambia el perfil SpeechHue y no cambia el color de UO.Print sin un argumento de color. El antiguo captador de color no está aquí: almacene el hue regular seleccionado en su variable.
- [UO.Print](ES-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](ES-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](ES-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](ES-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-concolor-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-concolor-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="entry-api-uo-concolor-1-uoconcolor---1---guión-directo"></a>
#### 1. UO.ConColor - 1 - guión directo

**Parámetros y flujo de ejecución:**

- 0x0044 se convierte en el color de la siguiente línea del sistema. ConColor por sí solo no imprime nada.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="entry-api-uo-concolor-2-uoconcolor--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.ConColor — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El Print normal conserva su color 0x03B2 y el AddToJournal usa el 0x0044 especificado. Ambos mensajes son locales.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="entry-api-uo-concolor-3-uoconcolor---3---clase-de-escenario"></a>
#### 3. UO.ConColor - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- usualHue=0x0440 es claramente el color normal seleccionado, no el valor anterior leído. El intento utiliza el temporal 0x0035; `finally` devuelve usualHue, luego la siguiente línea se imprime nuevamente en color normal.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-concolor-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**Parámetros:** `color` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](ES-Runtime-Helpers-8#helper-893dcbb12d3c5ddf).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-confirmtrade"></a>

[Українська](UO-Commands-05#entry-api-uo-confirmtrade) · [Русский](RU-UO-Commands-05#entry-api-uo-confirmtrade) · [English](EN-UO-Commands-04#entry-api-uo-confirmtrade) · [Deutsch](DE-UO-Commands-04#entry-api-uo-confirmtrade) · [Français](FR-UO-Commands-04#entry-api-uo-confirmtrade) · [Italiano](IT-UO-Commands-04#entry-api-uo-confirmtrade) · [Español](ES-UO-Commands-04#entry-api-uo-confirmtrade) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-confirmtrade) · [日本語](JA-UO-Commands-05#entry-api-uo-confirmtrade) · [한국어](KO-UO-Commands-04#entry-api-uo-confirmtrade)

<a name="entry-api-uo-confirmtrade-uoconfirmtrade"></a>
## UO.ConfirmTrade

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-confirmtrade-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.ConfirmTrade(object? tradeNum);
```

Establece el indicador de consentimiento personalizado en el intercambio seleccionado.

<a name="entry-api-uo-confirmtrade-parámetros"></a>
### Parámetros

- `tradeNum` — Entero: número de ventana actual de 1 a TradeCount(). 0 y valores negativos no están permitidos. Esto no es serial.

<a name="entry-api-uo-confirmtrade-valor-devuelto"></a>
### Valor devuelto

int: 1 (condición cumplida): se encuentra la ventana y su propio acuerdo está activado (o ya se ha activado); 0 (condición no cumplida): sin ventana. No confirma la transferencia de artículos por parte del servidor. Llamar nuevamente no elimina el consentimiento.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-confirmtrade-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-confirmtrade-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-confirmtrade-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ConfirmTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-confirmtrade-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- La llamada se realiza una vez, el resultado se almacena en valor/resultado. 0 es el primer índice, 1 es el primer número (consulte la sintaxis de este comando). HEX muestra el serial numérico; Convertir.ToString: número o cadena.

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-confirmtrade-2-otros-scripts-y-opciones-función-de-script"></a>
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
        var result = UO.ConfirmTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-confirmtrade-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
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

        return UO.ConfirmTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-confirmtrade-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-confirmtrade-uoconfirmtradetradenum--uoconfirmtradeany"></a>
#### `UO.ConfirmTrade(tradeNum)` — `UO.ConfirmTrade(Any)`

**Parámetros:** `tradeNum` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-0fe7128190519bb8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`](ES-Runtime-Helpers-6#helper-62e3ccc8649eaeef): `bridge.ConfirmTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "confirmtrade": return new InjectionValue(bridge.ConfirmTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-connectedtime"></a>

[Українська](UO-Commands-05#entry-api-uo-connectedtime) · [Русский](RU-UO-Commands-05#entry-api-uo-connectedtime) · [English](EN-UO-Commands-04#entry-api-uo-connectedtime) · [Deutsch](DE-UO-Commands-04#entry-api-uo-connectedtime) · [Français](FR-UO-Commands-04#entry-api-uo-connectedtime) · [Italiano](IT-UO-Commands-04#entry-api-uo-connectedtime) · [Español](ES-UO-Commands-04#entry-api-uo-connectedtime) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-connectedtime) · [日本語](JA-UO-Commands-05#entry-api-uo-connectedtime) · [한국어](KO-UO-Commands-04#entry-api-uo-connectedtime)

<a name="entry-api-uo-connectedtime-uoconnectedtime"></a>
## UO.ConnectedTime

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-connectedtime-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.ConnectedTime();
```

Devuelve el sello del calendario de la última entrada exitosa del personaje al mundo. Le ayuda a comprender si la conexión ha cambiado mientras espera o hace una pausa antes de continuar con la misma tarea.

<a name="entry-api-uo-connectedtime-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-connectedtime-valor-devuelto"></a>
### Valor devuelto

double: número de días desde 1899-12-30, parte fraccionaria - hora del día (OLE fecha de automatización). 0 significa que el propietario de esta sesión aún no ha ingresado al mundo. Después de la desconexión se conserva la última marca de entrada. No es bool ni la duración en segundos.

<a name="entry-api-uo-connectedtime-comportamiento"></a>
### Comportamiento

- No hay argumentos. El historial es común para scripts del mismo propietario de sesión: inicio tardío, pausa y cierre IDE no cambian las marcas. Un nuevo proceso de sesión inicia una nueva historia; no es un registro de todas las conexiones.
- Un intento fallido de inicio de sesión sin que el personaje aparezca en el mundo no se considera un inicio de sesión exitoso. Las comprobaciones repetidas fuera de línea no cambian el tiempo de apagado. Para el estado actual, utilice UO.Connected() en lugar de una fecha distinta de cero.
- Los relojes se toman del reloj local de la computadora. La diferencia multiplicada por 86400 da segundos calendario; Cambiar el reloj/zona horaria puede distorsionar los resultados. Para tiempos de espera, use Timer() monótono. Las llamadas individuales no forman una instantánea atómica; la misma marca no es una conexión ID única.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

<a name="entry-api-uo-connectedtime-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-connectedtime-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-connectedtime-1-solicite-la-primera-entrada-guión-directo"></a>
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

<a name="entry-api-uo-connectedtime-2-restablecer-el-objetivo-esperado-después-de-un-nuevo-inicio-de-sesión-función-de-script"></a>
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

<a name="entry-api-uo-connectedtime-3-pruebe-la-conexión-antes-de-continuar-clase-de-secuencia-de-comandos"></a>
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
<a name="entry-api-uo-connectedtime-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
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


<a name="entry-api-uo-consoleentryreply"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleentryreply) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleentryreply) · [English](EN-UO-Commands-04#entry-api-uo-consoleentryreply) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleentryreply) · [Français](FR-UO-Commands-04#entry-api-uo-consoleentryreply) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleentryreply) · [Español](ES-UO-Commands-04#entry-api-uo-consoleentryreply) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryreply) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleentryreply) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleentryreply)

<a name="entry-api-uo-consoleentryreply-uoconsoleentryreply"></a>
## UO.ConsoleEntryReply

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-consoleentryreply-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ConsoleEntryReply(object? text);
```

Responde con texto al mensaje del servidor activo a través de MessageManager.SendServerPromptResponse.

<a name="entry-api-uo-consoleentryreply-parámetros"></a>
### Parámetros

- `text`: el valor que se convertirá en una cadena. Se envía una cadena vacía como respuesta vacía.

<a name="entry-api-uo-consoleentryreply-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-consoleentryreply-comportamiento"></a>
### Comportamiento

- Ambos equipos se dirigen a ReplyServerPrompt. El tipo de paquete ASCII/Unicode se selecciona según el estado del mensaje del servidor guardado; El nombre del comando no fuerza una codificación separada. Si no hay ningún mensaje activo, el administrador no envía una respuesta.

<a name="entry-api-uo-consoleentryreply-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-consoleentryreply-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="entry-api-uo-consoleentryreply-1-respuesta-al-mensaje-guión-directo"></a>
#### 1. Respuesta al mensaje: guión directo

**Parámetros y flujo de ejecución:**

- El envío se refiere a la solicitud de entrada del servidor actual.

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="entry-api-uo-consoleentryreply-2-respuesta-vacía-función-de-script"></a>
#### 2. Respuesta vacía: función de script

**Parámetros y flujo de ejecución:**

- El texto vacío se envía al administrador como respuesta vacía.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="entry-api-uo-consoleentryreply-3-respuesta-de-variable---clase-de-script"></a>
#### 3. Respuesta de variable - clase de script

**Parámetros y flujo de ejecución:**

- El nombre de la variable no afecta el formato de solicitud del servidor seleccionado.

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleentryreply-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-consoleentryreply-uoconsoleentryreplytext--uoconsoleentryreplyany"></a>
#### `UO.ConsoleEntryReply(text)` — `UO.ConsoleEntryReply(Any)`

**Parámetros:** `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b4d790a925d5619c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](ES-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleentryunicodereply"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [English](EN-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Français](FR-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Español](ES-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleentryunicodereply)

<a name="entry-api-uo-consoleentryunicodereply-uoconsoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-consoleentryunicodereply-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ConsoleEntryUnicodeReply(object? text);
```

Responde con texto al mensaje del servidor activo a través de MessageManager.SendServerPromptResponse.

<a name="entry-api-uo-consoleentryunicodereply-parámetros"></a>
### Parámetros

- `text`: el valor que se convertirá en una cadena. Se envía una cadena vacía como respuesta vacía.

<a name="entry-api-uo-consoleentryunicodereply-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-consoleentryunicodereply-comportamiento"></a>
### Comportamiento

- Ambos equipos se dirigen a ReplyServerPrompt. El tipo de paquete ASCII/Unicode se selecciona según el estado del mensaje del servidor guardado; El nombre del comando no fuerza una codificación separada. Si no hay ningún mensaje activo, el administrador no envía una respuesta.

<a name="entry-api-uo-consoleentryunicodereply-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-consoleentryunicodereply-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="entry-api-uo-consoleentryunicodereply-1-respuesta-al-mensaje-guión-directo"></a>
#### 1. Respuesta al mensaje: guión directo

**Parámetros y flujo de ejecución:**

- El envío se refiere a la solicitud de entrada del servidor actual.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="entry-api-uo-consoleentryunicodereply-2-respuesta-vacía-función-de-script"></a>
#### 2. Respuesta vacía: función de script

**Parámetros y flujo de ejecución:**

- El texto vacío se envía al administrador como respuesta vacía.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="entry-api-uo-consoleentryunicodereply-3-respuesta-de-variable---clase-de-script"></a>
#### 3. Respuesta de variable - clase de script

**Parámetros y flujo de ejecución:**

- El nombre de la variable no afecta el formato de solicitud del servidor seleccionado.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleentryunicodereply-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-consoleentryunicodereply-uoconsoleentryunicodereplytext--uoconsoleentryunicodereplyany"></a>
#### `UO.ConsoleEntryUnicodeReply(text)` — `UO.ConsoleEntryUnicodeReply(Any)`

**Parámetros:** `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c42afa26aa1b7747).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](ES-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleprint"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleprint) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleprint) · [English](EN-UO-Commands-04#entry-api-uo-consoleprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleprint) · [Français](FR-UO-Commands-04#entry-api-uo-consoleprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleprint) · [Español](ES-UO-Commands-04#entry-api-uo-consoleprint) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleprint) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleprint) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleprint)

<a name="entry-api-uo-consoleprint-uoconsoleprint"></a>
## UO.ConsolePrint

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-consoleprint-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ConsolePrint(object? msg);
```

Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.

<a name="entry-api-uo-consoleprint-parámetros"></a>
### Parámetros

<a name="entry-api-uo-consoleprint-valor-devuelto"></a>
### Valor devuelto

Una llamada a un método con un tipo de retorno `void` se escribe como una declaración independiente C#; el resultado no se puede asignar ni comprobar. Completar la declaración no constituye una confirmación por parte del servidor del juego.

<a name="entry-api-uo-consoleprint-comportamiento"></a>
### Comportamiento

- El mensaje va al área inferior izquierda de la ventana del juego y al registro local. Hay una copia disponible en la salida IDE. En el registro general del manager, habilita el filtro de mensajes de script: la entrada está disponible sin la ventana del juego. El filtro de mensajes del sistema del servidor no selecciona dichos registros. El paquete de voz de la red no se envía. Para la inscripción sobre la cabeza hay UO.CharPrint.
- `UO.Print` agrega una nueva entrada al registro de mensajes del juego: primero lea o guarde la cadena/resultado de búsqueda deseado, luego registre el mensaje de diagnóstico. En un bucle rápido, registre mensajes cuando se produzcan cambios en lugar de cada iteración.
- Sin color, se utiliza hue 0x03B2. UO.Print(text, color) acepta texto primero; UO.ColorPrint(color, text) – color primero.
- A pesar de que el nombre dice Consola, esta es la misma salida del juego local, no una terminal de Windows separada.
- [UO.Print](ES-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](ES-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](ES-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](ES-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-consoleprint-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-consoleprint-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente sin valor de retorno (`void`). El texto del mensaje aparece directamente en la llamada.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="entry-api-uo-consoleprint-1-breve-reportaje---guión-directo"></a>
#### 1. Breve reportaje - guión directo

**Parámetros y flujo de ejecución:**

- procesado=12: número de demostración de elementos ya procesados. Convert.ToString lo convierte en una cadena. Este ejemplo sólo informa un número; no transfiere los objetos en sí.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-consoleprint-2-advertencia-de-sobrecarga-función-de-secuencia-de-comandos"></a>
#### 2. Advertencia de sobrecarga: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se leen el peso y el máximo del personaje. Un máximo cero/desconocido no se considera una sobrecarga. Si el peso >= máximo, se imprime una línea y termina Principal; Los artículos no se desechan.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-consoleprint-3-informar-únicamente-de-cambios-de-peso-clase-de-secuencia-de-comandos"></a>
#### 3. Informar únicamente de cambios de peso: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Main recuerda el peso, espera 1000 milisegundos y llama al ReportWeight completamente declarado. El asistente imprime solo si el peso ha cambiado y devuelve el nuevo peso para la siguiente verificación. No crea por sí solo un bucle infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleprint-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**Parámetros:** `msg` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](ES-Runtime-Helpers-2#helper-22d94c2148dcd0f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ES-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-containerof"></a>

[Українська](UO-Commands-05#entry-api-uo-containerof) · [Русский](RU-UO-Commands-05#entry-api-uo-containerof) · [English](EN-UO-Commands-04#entry-api-uo-containerof) · [Deutsch](DE-UO-Commands-04#entry-api-uo-containerof) · [Français](FR-UO-Commands-04#entry-api-uo-containerof) · [Italiano](IT-UO-Commands-04#entry-api-uo-containerof) · [Español](ES-UO-Commands-04#entry-api-uo-containerof) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-containerof) · [日本語](JA-UO-Commands-05#entry-api-uo-containerof) · [한국어](KO-UO-Commands-04#entry-api-uo-containerof)

<a name="entry-api-uo-containerof-uocontainerof"></a>
## UO.ContainerOf

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-containerof-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.ContainerOf(object? name);
```

Lee el padre inmediato del elemento.

<a name="entry-api-uo-containerof-parámetros"></a>
### Parámetros

- `name` — Serie/ID de un objeto específico: int, cadena decimal/hexadecimal o alias de conjunto self, backpack, lasttarget, lastobject o nombre AddObject. Esto no es graphic/type.

<a name="entry-api-uo-containerof-valor-devuelto"></a>
### Valor devuelto

string de la forma "0x40001234" - serial del propietario del contenedor/carácter. Para un elemento en el suelo, es "0x00000000" o "0xFFFFFFFF". Para nombre/objeto desconocido o móvil: "0x00000000". No es el graphic del contenedor, ni el ID del elemento en sí, ni el propietario raíz de la bolsa anidada.

<a name="entry-api-uo-containerof-comportamiento"></a>
### Comportamiento

- Se lee el campo Contenedor de un elemento local, sin recorrido recursivo ni llamada al servidor. Marque Exists antes de interpretar un resultado nulo. Ground utiliza dos representaciones válidas.

<a name="entry-api-uo-containerof-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-containerof-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.ContainerOf("backpack");
UO.Print("ContainerOf: " + Convert.ToString(result));
```

<a name="entry-api-uo-containerof-1-descubra-el-contenedor-de-un-artículo-guión-directo"></a>
#### 1. Descubra el contenedor de un artículo: guión directo

**Parámetros y flujo de ejecución:**

- El elemento es serial de la pila encontrada. type=0x0EED se transmite únicamente por FindType.
- padre denota la mochila real, no el carácter que contiene la mochila.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-containerof-2-descubra-el-propietario-de-la-mochila---función-de-script"></a>
#### 2. Descubra el propietario de la mochila - función de script

**Parámetros y flujo de ejecución:**

- El argumento es la propia mochila.
- El padre de la mochila equipada será el serial del personaje.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-containerof-3-verificar-elemento-en-el-terreno---clase-de-script"></a>
#### 3. Verificar elemento en el terreno - Clase de script

**Parámetros y flujo de ejecución:**

- GetContent("ground") proporciona ID elementos fuera de los contenedores.
- Ambas representaciones de la tierra son válidas. Un padre nulo sin Exists no es suficiente para inferir la posición de un objeto.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-containerof-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-containerof-uocontainerofname--uocontainerofany"></a>
#### `UO.ContainerOf(name)` — `UO.ContainerOf(Any)`

**Parámetros:** `name` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ContainerOf`](ES-Runtime-Helpers-4#helper-41e73c232bfdd3f0).
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](ES-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string ContainerOf(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

            {

                var containerId = bridge.ContainerOf(id);

                if (containerId < 0)

                    return "0xFFFFFFFF";



                return $"0x{containerId:X8}";

            }



            return "0x00000000";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-containeroff"></a>

[Українська](UO-Commands-05#entry-api-uo-containeroff) · [Русский](RU-UO-Commands-05#entry-api-uo-containeroff) · [English](EN-UO-Commands-04#entry-api-uo-containeroff) · [Deutsch](DE-UO-Commands-04#entry-api-uo-containeroff) · [Français](FR-UO-Commands-04#entry-api-uo-containeroff) · [Italiano](IT-UO-Commands-04#entry-api-uo-containeroff) · [Español](ES-UO-Commands-04#entry-api-uo-containeroff) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-containeroff) · [日本語](JA-UO-Commands-05#entry-api-uo-containeroff) · [한국어](KO-UO-Commands-04#entry-api-uo-containeroff)

<a name="entry-api-uo-containeroff-uocontaineroff"></a>
## UO.ContainerOff

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-containeroff-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ContainerOff();
```

Restablece el contenedor de tiempo de ejecución de recepción designado.

<a name="entry-api-uo-containeroff-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-containeroff-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-containeroff-comportamiento"></a>
### Comportamiento

- Llama a UnsetReceivingContainer y escribe Estado.ReceivingContainer=0. Las siguientes operaciones de Grab sin una asignación explícita utilizan la mochila, si hay una disponible. Los artículos no se mueven y la ventana del contenedor no se cierra.

<a name="entry-api-uo-containeroff-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-containeroff-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ContainerOff");
UO.ContainerOff();
```

<a name="entry-api-uo-containeroff-1-restablecer-asignación-guión-directo"></a>
#### 1. Restablecer asignación: guión directo

**Parámetros y flujo de ejecución:**

- El estado ReceivingContainer se convierte en 0.

```csharp
UO.ContainerOff();
```

<a name="entry-api-uo-containeroff-2-restablecer-después-de-la-asignación---función-de-script"></a>
#### 2. Restablecer después de la asignación - función de script

**Parámetros y flujo de ejecución:**

- La asignación está borrada; la acción no mueve el contenido.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

<a name="entry-api-uo-containeroff-3-restablecer---clase-de-secuencia-de-comandos"></a>
#### 3. Restablecer - Clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El estado nulo permite un reinicio repetido.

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-containeroff-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-containeroff-uocontaineroff--uocontaineroff"></a>
#### `UO.ContainerOff()` — `UO.ContainerOff()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ES-Runtime-Helpers-6#helper-6e1579df57826268).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](ES-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-convertintegertoflags"></a>

[Українська](UO-Commands-05#entry-api-uo-convertintegertoflags) · [Русский](RU-UO-Commands-05#entry-api-uo-convertintegertoflags) · [English](EN-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Deutsch](DE-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Français](FR-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Italiano](IT-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Español](ES-UO-Commands-04#entry-api-uo-convertintegertoflags) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-convertintegertoflags) · [日本語](JA-UO-Commands-05#entry-api-uo-convertintegertoflags) · [한국어](KO-UO-Commands-05#entry-api-uo-convertintegertoflags)

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflags"></a>
## UO.ConvertIntegerToFlags

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-convertintegertoflags-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.ConvertIntegerToFlags(object? group, object? value);
```

Analiza una máscara numérica de indicadores de mosaicos en una matriz de nombres de enumeración TileFlag.

<a name="entry-api-uo-convertintegertoflags-parámetros"></a>
### Parámetros

- `group` - int: solo 1 o 2 habilitan la conversión; cualquier otro valor da como resultado una matriz vacía.
- `value`: una máscara que Arg convierte en un int de bit 32 con signo, luego el puente conduce a ulong. Para indicadores de bits 64 altos, este formulario no conserva la máscara completa.

<a name="entry-api-uo-convertintegertoflags-valor-devuelto"></a>
### Valor devuelto

Matriz de cadenas denominadas distintas de cero TileFlag cuyos bits están completamente presentes en la máscara. La máscara 0 produce una matriz vacía.

<a name="entry-api-uo-convertintegertoflags-comportamiento"></a>
### Comportamiento

- Los grupos 1 y 2 usan el mismo Enum.GetValues<TileFlag> en lugar de directorios diferentes. Esta es una transformación de máscara local; Tiledata no se solicita.
- El registro API usa object?, pero el despachador Arg(1) envía int. El signo negativo int se extiende cuando se transmite a ulong. GetTileFlags también devuelve solo los bits 32 bajos con la firma int: este par compatible no proporciona el contrato completo de datos de mosaico de 64 bits.

<a name="entry-api-uo-convertintegertoflags-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-convertintegertoflags-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ConvertIntegerToFlags(1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-convertintegertoflags-1-máscara-nula---guión-directo"></a>
#### 1. Máscara nula - guión directo

**Parámetros y flujo de ejecución:**

- No hay ningún indicador distinto de cero en la máscara 0.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-2-máscara-de-bits-bajos-función-de-secuencia-de-comandos"></a>
#### 2. Máscara de bits bajos: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz contiene los nombres reales TileFlag de la máscara seleccionada.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-3-grupo-no-válido-clase-de-secuencia-de-comandos"></a>
#### 3. Grupo no válido: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Este comando no acepta el grupo 0 y devuelve una matriz vacía.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-convertintegertoflags-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflagsgroup-value--uoconvertintegertoflagsanyany"></a>
#### `UO.ConvertIntegerToFlags(group, value)` — `UO.ConvertIntegerToFlags(Any,Any)`

**Parámetros:** `group` (Any), `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-065d99dba11b5a67).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](ES-Runtime-Helpers-4#helper-4f3ffd1ca16b0ca3): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-count"></a>

[Українська](UO-Commands-05#entry-api-uo-count) · [Русский](RU-UO-Commands-05#entry-api-uo-count) · [English](EN-UO-Commands-04#entry-api-uo-count) · [Deutsch](DE-UO-Commands-04#entry-api-uo-count) · [Français](FR-UO-Commands-05#entry-api-uo-count) · [Italiano](IT-UO-Commands-04#entry-api-uo-count) · [Español](ES-UO-Commands-04#entry-api-uo-count) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-count) · [日本語](JA-UO-Commands-05#entry-api-uo-count) · [한국어](KO-UO-Commands-05#entry-api-uo-count)

<a name="entry-api-uo-count-uocount"></a>
## UO.Count

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-count-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Count(object? @type);
int UO.Count(object? @type, object? color);
int UO.Count(object? @type, object? color, object? container);
```

Realiza una búsqueda y resume las unidades de los elementos encontrados.

<a name="entry-api-uo-count-parámetros"></a>
### Parámetros

- `type`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.
- `container` - En Count(type,color,contenedor): my o numérico -1 - todos los elementos cuyo propietario raíz es self (incluidos equipos y bolsas anidadas); backpack/serial — el contenido del contenedor especificado es recursivo; UO.Ground(), explícito 0/"0", ground o 1 - elementos y móviles en tierra. En CountEx los numéricos -1 y 0xFFFFFFFF también significan terreno, pero el serial concreto solo significa contenido directo. CountEx toma backpack y nombra AddObject; El nombre desconocido provoca un error en el script. Verifique el serial resultante antes de llamar: un nulo explícito selecciona el terreno en lugar del contenedor que falta.

<a name="entry-api-uo-count-valor-devuelto"></a>
### Valor devuelto

int — suma máxima(1, Cantidad) de elementos encontrados; Cada móvil agrega 1. 0 no hay coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount, FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

<a name="entry-api-uo-count-comportamiento"></a>
### Comportamiento

- Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluidos los móviles coincidentes, pero excluyendo a self.
- Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial) - solo contenido directo. Las restricciones FindDistance/FindVertical se aplican a la tierra; Ignore se aplica a los objetos encontrados.
- El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para el inventario completo.

<a name="entry-api-uo-count-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-count-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="entry-api-uo-count-1-calcular-unidades-de-oro---guión-directo"></a>
#### 1. Calcular unidades de oro - guión directo

**Parámetros y flujo de ejecución:**

- type=0x0EED, color=-1. Área - mochila; considere la diferencia de recursividad Count/CountEx.
- Un pie de 1000 dos unidades = 1000, no 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-count-2-mostrar-unidades-y-número-de-objetos-por-separado-función-de-secuencia-de-comandos"></a>
#### 2. Mostrar unidades y número de objetos por separado: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- FindCount se lee inmediatamente después de Count, antes de otra búsqueda.
- Dos pilas de 50 producen 2 artículos y 100 unidades.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-count-3-continuar-sólo-si-hay-suficiente-cantidad---clase-de-escenario"></a>
#### 3. Continuar sólo si hay suficiente cantidad - clase de escenario

**Parámetros y flujo de ejecución:**

- 100 es el umbral de unidades en este ejemplo.
- Esta es una verificación instantánea, no una reserva de artículos. Las cantidades pueden cambiar entre revisión y transferencia.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-count-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-count-uocounttype--uocountany"></a>
#### `UO.Count(type)` — `UO.Count(Any)`

**Parámetros:** `type` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](ES-Runtime-Helpers-6#helper-65026387df1d63d1).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](ES-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), -1, -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type) 

            => Count(ResolveType(type), -1, -1);
```

<a name="entry-api-uo-count-uocounttype-color--uocountanyany"></a>
#### `UO.Count(type, color)` — `UO.Count(Any,Any)`

**Parámetros:** `type` (Any), `color` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](ES-Runtime-Helpers-8#helper-86286c7d9d442e61).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](ES-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color) 

            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

<a name="entry-api-uo-count-uocounttype-color-container--uocountanyanyany"></a>
#### `UO.Count(type, color, container)` — `UO.Count(Any,Any,Any)`

**Parámetros:** `type` (Any), `color` (Any), `container` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](ES-Runtime-Helpers-3#helper-3a9452d01780895a).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](ES-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](ES-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-countground"></a>

[Українська](UO-Commands-05#entry-api-uo-countground) · [Русский](RU-UO-Commands-05#entry-api-uo-countground) · [English](EN-UO-Commands-04#entry-api-uo-countground) · [Deutsch](DE-UO-Commands-04#entry-api-uo-countground) · [Français](FR-UO-Commands-05#entry-api-uo-countground) · [Italiano](IT-UO-Commands-04#entry-api-uo-countground) · [Español](ES-UO-Commands-04#entry-api-uo-countground) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-countground) · [日本語](JA-UO-Commands-05#entry-api-uo-countground) · [한국어](KO-UO-Commands-05#entry-api-uo-countground)

<a name="entry-api-uo-countground-uocountground"></a>
## UO.CountGround

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-countground-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.CountGround(object? @type);
int UO.CountGround(object? @type, object? color);
```

Realiza una búsqueda y resume las unidades de los elementos encontrados.

<a name="entry-api-uo-countground-parámetros"></a>
### Parámetros

- `type`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.

<a name="entry-api-uo-countground-valor-devuelto"></a>
### Valor devuelto

int — suma máxima(1, Cantidad) de elementos encontrados; Cada móvil agrega 1. 0 no hay coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount, FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

<a name="entry-api-uo-countground-comportamiento"></a>
### Comportamiento

- Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluidos los móviles coincidentes, pero excluyendo a self.
- Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial) - solo contenido directo. Las restricciones FindDistance/FindVertical se aplican a la tierra; Ignore se aplica a los objetos encontrados.
- El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para el inventario completo.

<a name="entry-api-uo-countground-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-countground-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-countground-1-calcular-unidades-de-oro---guión-directo"></a>
#### 1. Calcular unidades de oro - guión directo

**Parámetros y flujo de ejecución:**

- type=0x0EED, color=-1. El área es el terreno al lado del personaje.
- Un pie de 1000 dos unidades = 1000, no 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-countground-2-mostrar-unidades-y-número-de-objetos-por-separado-función-de-secuencia-de-comandos"></a>
#### 2. Mostrar unidades y número de objetos por separado: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- FindCount se lee inmediatamente después de Count, antes de otra búsqueda.
- Dos pilas de 50 producen 2 artículos y 100 unidades.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-countground-3-continuar-sólo-si-hay-suficiente-cantidad---clase-de-escenario"></a>
#### 3. Continuar sólo si hay suficiente cantidad - clase de escenario

**Parámetros y flujo de ejecución:**

- 100 es el umbral de unidades en este ejemplo.
- Esta es una verificación instantánea, no una reserva de artículos. Las cantidades pueden cambiar entre revisión y transferencia.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-countground-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-countground-uocountgroundtype--uocountgroundany"></a>
#### `UO.CountGround(type)` — `UO.CountGround(Any)`

**Parámetros:** `type` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](ES-Runtime-Helpers-E#helper-e0d32a58ab49360d).
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](ES-Runtime-Helpers-E#helper-e87bdd60496176ca): `CountGround(type, new InjectionValue(-1))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-countground-uocountgroundtype-color--uocountgroundanyany"></a>
#### `UO.CountGround(type, color)` — `UO.CountGround(Any,Any)`

**Parámetros:** `type` (Any), `color` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](ES-Runtime-Helpers-E#helper-e87bdd60496176ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](ES-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


