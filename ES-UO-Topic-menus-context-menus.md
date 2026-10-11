[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Menús y menús contextuales

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Menús antiguos, menús contextuales y entrada de texto. Estos son mecanismos separados; tome el número de elemento de la respuesta del menú deseado.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| AutoMenu | [UO.AutoMenu](ES-UO-Topic-menus-context-menus#uo-automenu) |
| WaitMenu | [UO.WaitMenu](ES-UO-Topic-menus-context-menus#uo-waitmenu) |
| Menu Hooks | [UO.MenuHookPresent](ES-UO-Topic-menus-context-menus#uo-menuhookpresent) · [UO.CancelAllMenuHooks](ES-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) |
| Elementos del menú | [UO.GetMenuItems](ES-UO-Topic-menus-context-menus#uo-getmenuitems) · [UO.GetMenuItemsEx](ES-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [UO.GetLastMenuItems](ES-UO-Topic-menus-context-menus#uo-getlastmenuitems) |
| CancelMenu | [UO.CancelMenu](ES-UO-Topic-menus-context-menus#uo-cancelmenu) |
| Context Menu | [UO.GetContextMenu](ES-UO-Topic-menus-context-menus#uo-getcontextmenu) · [UO.ClearContextMenu](ES-UO-Topic-menus-context-menus#uo-clearcontextmenu) |
| RequestContextMenu | [UO.RequestContextMenu](ES-UO-Topic-menus-context-menus#uo-requestcontextmenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](ES-UO-Topic-menus-context-menus#uo-setcontextmenuhook) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Menús

[UO.AutoMenu](ES-UO-Topic-menus-context-menus#uo-automenu) · [UO.WaitMenu](ES-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.GetMenuItems](ES-UO-Topic-menus-context-menus#uo-getmenuitems) · [UO.GetMenuItemsEx](ES-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [UO.GetLastMenuItems](ES-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [UO.MenuHookPresent](ES-UO-Topic-menus-context-menus#uo-menuhookpresent) · [UO.MenuPresent](ES-UO-Topic-menus-context-menus#uo-menupresent) · [UO.CancelAllMenuHooks](ES-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [UO.CancelMenu](ES-UO-Topic-menus-context-menus#uo-cancelmenu) · [UO.CloseMenu](ES-UO-Topic-menus-context-menus#uo-closemenu) · [UO.WaitingForMenu](ES-UO-Topic-menus-context-menus#uo-waitingformenu) · [UO.WaitingMenu](ES-UO-Topic-menus-context-menus#uo-waitingmenu)

### Menú contextual

[UO.GetContextMenu](ES-UO-Topic-menus-context-menus#uo-getcontextmenu) · [UO.RequestContextMenu](ES-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [UO.SetContextMenuHook](ES-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [UO.ClearContextMenu](ES-UO-Topic-menus-context-menus#uo-clearcontextmenu)

### Entrada de texto

[UO.WaitTextEntry](ES-UO-Topic-menus-context-menus#uo-waittextentry) · [UO.ConsoleEntryReply](ES-UO-Topic-menus-context-menus#uo-consoleentryreply) · [UO.ConsoleEntryUnicodeReply](ES-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.RequestContextMenu

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-menus-context-menus#uo-requestcontextmenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-menus-context-menus#uo-waitmenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```

## Referencia completa de comandos

---

<a name="uo-automenu"></a>
## UO.AutoMenu

[Українська](UO-Topic-menus-context-menus#uo-automenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-automenu) · [English](EN-UO-Topic-menus-context-menus#uo-automenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-automenu) · [Français](FR-UO-Topic-menus-context-menus#uo-automenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-automenu) · [Español](ES-UO-Topic-menus-context-menus#uo-automenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-automenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-automenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-automenu)

<a name="uo-automenu-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Registra un enlace de menú persistente: cuando aparece un menú de servidor con un título adecuado, el cliente selecciona el elemento apropiado. La llamada no abre el menú y no lo espera de forma síncrona.

<a name="uo-automenu-parámetros"></a>
### Parámetros

- `prompt`: subcadena del título del menú del servidor.
- `choice`: subcadena de la firma del elemento del menú.

<a name="uo-automenu-valor-devuelto"></a>
### Valor devuelto

`void`. La llamada solo registra un gancho y no informa si se encontró el menú o si el elemento se seleccionó exitosamente.

<a name="uo-automenu-comportamiento"></a>
### Comportamiento

- Cada vez que se actualiza el cliente, el gancho busca un menú del servidor que aún no se ha cerrado y cuyo título contiene `prompt`. Si se encuentra un elemento cuya firma contiene `choice`, el cliente lo selecciona. El gancho permanece registrado después de la selección, por lo que funcionará en menús coincidentes posteriores. Puedes quitar los ganchos usando `UO.CancelMenu()`.

<a name="uo-automenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-automenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-1-espere-un-menú-con-el-título-elegir-material-y-seleccione-el-elemento-con-el-texto-cobre---guión-directo"></a>
#### 1. Espere un menú con el título "Elegir material" y seleccione el elemento con el texto "Cobre". - guión directo

**Parámetros y flujo de ejecución:**

- Espere un menú con el título "Elegir material" y seleccione el elemento con el texto "Cobre".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-2-las-subcadenas-se-comparan-sin-distinguir-entre-mayúsculas-y-minúsculas-el-gancho-también-afecta-a-los-menús-coincidentes-posteriores---función-de-guión"></a>
#### 2. Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; El gancho también afecta a los menús coincidentes posteriores. - función de guión

**Parámetros y flujo de ejecución:**

- Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; El gancho también afecta a los menús coincidentes posteriores.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

<a name="uo-automenu-3-registre-un-enlace-mientras-dure-esta-tarea-y-luego-elimine-todos-los-enlaces-para-este-cliente---clase-de-guión"></a>
#### 3. Registre un enlace mientras dure esta tarea y luego elimine todos los enlaces para este cliente. - clase de guión

**Parámetros y flujo de ejecución:**

- Registre un enlace mientras dure esta tarea y luego elimine todos los enlaces para este cliente.
- Se pueden realizar otras acciones del script antes de que aparezca el menú.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```

---

<a name="uo-cancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Українська](UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Русский](RU-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [English](EN-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Français](FR-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Italiano](IT-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Español](ES-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [日本語](JA-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [한국어](KO-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

<a name="uo-cancelallmenuhooks-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.CancelAllMenuHooks();
```

Elimina todos los enlaces automáticos registrados de los menús antiguos del servidor cliente.

<a name="uo-cancelallmenuhooks-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-cancelallmenuhooks-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-cancelallmenuhooks-comportamiento"></a>
### Comportamiento

- Llama al administrador ClearMenuHooks. Se eliminan las reglas de selección únicas y persistentes, incluidas AutoMenu y WaitMenu. Este comando no cierra los menús ya abiertos; CloseMenu se utiliza para esto.

<a name="uo-cancelallmenuhooks-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-cancelallmenuhooks-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-1-eliminar-todos-los-ganchos-script-directo"></a>
#### 1. Eliminar todos los ganchos: script directo

**Parámetros y flujo de ejecución:**

- La eliminación se aplica a todo el conjunto de enlaces del menú del cliente.

```csharp
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-2-restringir-acción-automenu---función-de-script"></a>
#### 2. Restringir acción AutoMenu - función de script

**Parámetros y flujo de ejecución:**

- El anzuelo se retira inmediatamente; Los menús futuros coincidentes ya no se seleccionan automáticamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="uo-cancelallmenuhooks-3-detener-la-selección-automática-y-cerrar-el-menú---clase-de-script"></a>
#### 3. Detener la selección automática y cerrar el menú - clase de script

**Parámetros y flujo de ejecución:**

- El primer comando elimina los ganchos; el segundo cancela por separado los menús antiguos abiertos.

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

---

<a name="uo-cancelmenu"></a>
## UO.CancelMenu

[Українська](UO-Topic-menus-context-menus#uo-cancelmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-cancelmenu) · [English](EN-UO-Topic-menus-context-menus#uo-cancelmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-cancelmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-cancelmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-cancelmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-cancelmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-cancelmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-cancelmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-cancelmenu)

<a name="uo-cancelmenu-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.CancelMenu();
```

Elimina todos los enlaces automáticos registrados de los menús antiguos del servidor cliente.

<a name="uo-cancelmenu-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-cancelmenu-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-cancelmenu-comportamiento"></a>
### Comportamiento

- Llama al administrador ClearMenuHooks. Se eliminan las reglas de selección únicas y persistentes, incluidas AutoMenu y WaitMenu. Este comando no cierra los menús ya abiertos; CloseMenu se utiliza para esto.

<a name="uo-cancelmenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-cancelmenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

<a name="uo-cancelmenu-1-eliminar-todos-los-ganchos-script-directo"></a>
#### 1. Eliminar todos los ganchos: script directo

**Parámetros y flujo de ejecución:**

- La eliminación se aplica a todo el conjunto de enlaces del menú del cliente.

```csharp
UO.CancelMenu();
```

<a name="uo-cancelmenu-2-restringir-acción-automenu---función-de-script"></a>
#### 2. Restringir acción AutoMenu - función de script

**Parámetros y flujo de ejecución:**

- El anzuelo se retira inmediatamente; Los menús futuros coincidentes ya no se seleccionan automáticamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

<a name="uo-cancelmenu-3-detener-la-selección-automática-y-cerrar-el-menú---clase-de-script"></a>
#### 3. Detener la selección automática y cerrar el menú - clase de script

**Parámetros y flujo de ejecución:**

- El primer comando elimina los ganchos; el segundo cancela por separado los menús antiguos abiertos.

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
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```

---

<a name="uo-clearcontextmenu"></a>
## UO.ClearContextMenu

[Українська](UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-clearcontextmenu)

<a name="uo-clearcontextmenu-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ClearContextMenu();
```

Elimina el modelo de menú contextual local actual.

<a name="uo-clearcontextmenu-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-clearcontextmenu-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-clearcontextmenu-comportamiento"></a>
### Comportamiento

- Llama a Dispose en ServerMenus.Context si hay un modelo; Es posible que aparezca un nuevo menú del servidor después de la siguiente solicitud. Este no es CloseMenu.

<a name="uo-clearcontextmenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clearcontextmenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina el modelo de menú contextual local actual.

```csharp
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Elimine el menú contextual local después de leer la instantánea.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="uo-clearcontextmenu-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

---

<a name="uo-closemenu"></a>
## UO.CloseMenu

[Українська](UO-Topic-menus-context-menus#uo-closemenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-closemenu) · [English](EN-UO-Topic-menus-context-menus#uo-closemenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-closemenu) · [Français](FR-UO-Topic-menus-context-menus#uo-closemenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-closemenu) · [Español](ES-UO-Topic-menus-context-menus#uo-closemenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-closemenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-closemenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-closemenu)

<a name="uo-closemenu-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.CloseMenu();
```

Cancela todos los menús del servidor antiguo activo mediante CancelForYoko.

<a name="uo-closemenu-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-closemenu-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-closemenu-comportamiento"></a>
### Comportamiento

- Itera a través de la instantánea ServerMenus y descarta cada modelo. No elimina los enlaces de menú automáticos y no cierra ventanas de interfaz/gump arbitrarias.

<a name="uo-closemenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-closemenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="uo-closemenu-1-cancelar-menús-abiertos---script-directo"></a>
#### 1. Cancelar menús abiertos - script directo

**Parámetros y flujo de ejecución:**

- La cancelación se aplica a los menús antiguos de MenuGump/servidor.

```csharp
UO.CloseMenu();
```

<a name="uo-closemenu-2-quitar-ganchos-y-cancelar-menú---función-de-script"></a>
#### 2. Quitar ganchos y cancelar menú - función de script

**Parámetros y flujo de ejecución:**

- La selección automática y los menús abiertos se manejan mediante comandos separados.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="uo-closemenu-3-cancelar-después-de-la-vista-clase-de-secuencia-de-comandos"></a>
#### 3. Cancelar después de la vista: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se guarda una instantánea de la lista en elementos incluso después de cancelar el menú.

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-consoleentryreply"></a>
## UO.ConsoleEntryReply

[Українська](UO-Topic-menus-context-menus#uo-consoleentryreply) · [Русский](RU-UO-Topic-menus-context-menus#uo-consoleentryreply) · [English](EN-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Français](FR-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Italiano](IT-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Español](ES-UO-Topic-menus-context-menus#uo-consoleentryreply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryreply) · [日本語](JA-UO-Topic-menus-context-menus#uo-consoleentryreply) · [한국어](KO-UO-Topic-menus-context-menus#uo-consoleentryreply)

<a name="uo-consoleentryreply-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ConsoleEntryReply(object? arg0);
```

Responde con texto al mensaje del servidor activo a través de MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryreply-parámetros"></a>
### Parámetros

- `Text`: el valor que se convertirá en una cadena. Se envía una cadena vacía como respuesta vacía.

<a name="uo-consoleentryreply-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-consoleentryreply-comportamiento"></a>
### Comportamiento

- Ambos equipos se dirigen a ReplyServerPrompt. El tipo de paquete ASCII/Unicode se selecciona según el estado del mensaje del servidor guardado; El nombre del comando no fuerza una codificación separada. Si no hay ningún mensaje activo, el administrador no envía una respuesta.

<a name="uo-consoleentryreply-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-consoleentryreply-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-1-respuesta-al-mensaje-guión-directo"></a>
#### 1. Respuesta al mensaje: guión directo

**Parámetros y flujo de ejecución:**

- El envío se refiere a la solicitud de entrada del servidor actual.

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-2-respuesta-vacía-función-de-script"></a>
#### 2. Respuesta vacía: función de script

**Parámetros y flujo de ejecución:**

- El texto vacío se envía al administrador como respuesta vacía.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="uo-consoleentryreply-3-respuesta-de-variable---clase-de-script"></a>
#### 3. Respuesta de variable - clase de script

**Parámetros y flujo de ejecución:**

- El nombre de la variable no afecta el formato de solicitud del servidor seleccionado.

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

---

<a name="uo-consoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Українська](UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Русский](RU-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [English](EN-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Français](FR-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Italiano](IT-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Español](ES-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [日本語](JA-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [한국어](KO-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

<a name="uo-consoleentryunicodereply-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ConsoleEntryUnicodeReply(object? arg0);
```

Responde con texto al mensaje del servidor activo a través de MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryunicodereply-parámetros"></a>
### Parámetros

- `Text`: el valor que se convertirá en una cadena. Se envía una cadena vacía como respuesta vacía.

<a name="uo-consoleentryunicodereply-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-consoleentryunicodereply-comportamiento"></a>
### Comportamiento

- Ambos equipos se dirigen a ReplyServerPrompt. El tipo de paquete ASCII/Unicode se selecciona según el estado del mensaje del servidor guardado; El nombre del comando no fuerza una codificación separada. Si no hay ningún mensaje activo, el administrador no envía una respuesta.

<a name="uo-consoleentryunicodereply-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-consoleentryunicodereply-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-1-respuesta-al-mensaje-guión-directo"></a>
#### 1. Respuesta al mensaje: guión directo

**Parámetros y flujo de ejecución:**

- El envío se refiere a la solicitud de entrada del servidor actual.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-2-respuesta-vacía-función-de-script"></a>
#### 2. Respuesta vacía: función de script

**Parámetros y flujo de ejecución:**

- El texto vacío se envía al administrador como respuesta vacía.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="uo-consoleentryunicodereply-3-respuesta-de-variable---clase-de-script"></a>
#### 3. Respuesta de variable - clase de script

**Parámetros y flujo de ejecución:**

- El nombre de la variable no afecta el formato de solicitud del servidor seleccionado.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

---

<a name="uo-getcontextmenu"></a>
## UO.GetContextMenu

[Українська](UO-Topic-menus-context-menus#uo-getcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-getcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-getcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-getcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-getcontextmenu)

<a name="uo-getcontextmenu-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetContextMenu();
```

Lee las cadenas de elementos del modelo de menú contextual actual.

<a name="uo-getcontextmenu-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getcontextmenu-valor-devuelto"></a>
### Valor devuelto

Matriz de cadenas de ServerMenus.Context.GetYokoItems(); si no hay modelo, una matriz vacía.

<a name="uo-getcontextmenu-comportamiento"></a>
### Comportamiento

- No envía RequestContextMenu y no espera una respuesta del servidor. Para obtener un nuevo menú, primero solicítalo por separado y espera a que aparezca el modelo. ClearContextMenu elimina el modelo después de leerlo.

<a name="uo-getcontextmenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getcontextmenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetContextMenu();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontextmenu-1-leer-menú-actual---guión-directo"></a>
#### 1. Leer menú actual - guión directo

**Parámetros y flujo de ejecución:**

- Se lee el modelo existente.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontextmenu-2-solicitar-y-leer-más-tarde-función-de-secuencia-de-comandos"></a>
#### 2. Solicitar y leer más tarde: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 500 ms: pausa de ejemplo, no garantiza una respuesta del servidor; una matriz vacía es aceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getcontextmenu-3-instantánea-antes-de-la-limpieza-clase-de-secuencia-de-comandos"></a>
#### 3. Instantánea antes de la limpieza: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz guardada no desaparece después de borrar el modelo de menú.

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getlastmenuitems"></a>
## UO.GetLastMenuItems

[Українська](UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [English](EN-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uo-getlastmenuitems)

<a name="uo-getlastmenuitems-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetLastMenuItems();
```

Lee los elementos del menú del servidor antiguo ya abierto.

<a name="uo-getlastmenuitems-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getlastmenuitems-valor-devuelto"></a>
### Valor devuelto

Conjunto de cuerdas. Líneas de nombre/descripción del artículo GetYokoItems. La falta de un menú adecuado da como resultado una matriz vacía.

<a name="uo-getlastmenuitems-comportamiento"></a>
### Comportamiento

- Se selecciona el último menú de fotos ServerMenus. El comando no abre el menú, no coloca un gancho y no selecciona un elemento. Este no es un menú contextual ni un servidor normal.
- El orden corresponde a los puntos del modelo. La lista es una instantánea; Los cambios de menú posteriores no actualizan la matriz guardada.

<a name="uo-getlastmenuitems-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getlastmenuitems-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetLastMenuItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlastmenuitems-1-mostrar-todos-los-elementos-guión-directo"></a>
#### 1. Mostrar todos los elementos: guión directo

**Parámetros y flujo de ejecución:**

- Una matriz vacía es segura para bucles.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlastmenuitems-2-el-primer-punto-es-la-función-del-script"></a>
#### 2. El primer punto es la función del script.

**Parámetros y flujo de ejecución:**

- El índice 0 se lee sólo después de comprobar el tamaño.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlastmenuitems-3-guardar-instantánea-antes-de-cerrar-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar instantánea antes de cerrar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz permanece disponible después de cancelar el menú del servidor.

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
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getmenuitems"></a>
## UO.GetMenuItems

[Українська](UO-Topic-menus-context-menus#uo-getmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uo-getmenuitems) · [English](EN-UO-Topic-menus-context-menus#uo-getmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uo-getmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uo-getmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uo-getmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uo-getmenuitems)

<a name="uo-getmenuitems-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetMenuItems(object? arg0);
```

Lee los elementos del menú del servidor antiguo ya abierto.

<a name="uo-getmenuitems-parámetros"></a>
### Parámetros

- `Caption` — Subcadena del título del menú del servidor antiguo; buscar OrdinalIgnoreCase. Una línea vacía coincide con cualquier encabezado.

<a name="uo-getmenuitems-valor-devuelto"></a>
### Valor devuelto

Conjunto de cuerdas. Líneas de nombre/descripción del artículo GetYokoItems. La falta de un menú adecuado da como resultado una matriz vacía.

<a name="uo-getmenuitems-comportamiento"></a>
### Comportamiento

- Se selecciona el último menú no eliminado con la subcadena de título coincidente. El comando no abre el menú, no coloca un gancho y no selecciona un elemento. Este no es un menú contextual ni un servidor normal.
- El orden corresponde a los puntos del modelo. La lista es una instantánea; Los cambios de menú posteriores no actualizan la matriz guardada.

<a name="uo-getmenuitems-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmenuitems-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetMenuItems("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitems-1-mostrar-todos-los-elementos-guión-directo"></a>
#### 1. Mostrar todos los elementos: guión directo

**Parámetros y flujo de ejecución:**

- Una matriz vacía es segura para bucles.

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitems-2-el-primer-punto-es-la-función-del-script"></a>
#### 2. El primer punto es la función del script.

**Parámetros y flujo de ejecución:**

- El índice 0 se lee sólo después de comprobar el tamaño.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitems-3-guardar-instantánea-antes-de-cerrar-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar instantánea antes de cerrar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz permanece disponible después de cancelar el menú del servidor.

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
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getmenuitemsex"></a>
## UO.GetMenuItemsEx

[Українська](UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Русский](RU-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [English](EN-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Français](FR-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Español](ES-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [日本語](JA-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [한국어](KO-UO-Topic-menus-context-menus#uo-getmenuitemsex)

<a name="uo-getmenuitemsex-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetMenuItemsEx(object? arg0);
```

Lee los elementos del menú del servidor antiguo ya abierto.

<a name="uo-getmenuitemsex-parámetros"></a>
### Parámetros

- `Caption` — Subcadena del título del menú del servidor antiguo; buscar OrdinalIgnoreCase. Una línea vacía coincide con cualquier encabezado.

<a name="uo-getmenuitemsex-valor-devuelto"></a>
### Valor devuelto

Conjunto de cuerdas. Cadenas graphicHex|hueHex|índice|nombre, por ejemplo 0x0001|0x0000|1|elección. La falta de un menú adecuado da como resultado una matriz vacía.

<a name="uo-getmenuitemsex-comportamiento"></a>
### Comportamiento

- Se selecciona el último menú no eliminado con la subcadena de título coincidente. El comando no abre el menú, no coloca un gancho y no selecciona un elemento. Este no es un menú contextual ni un servidor normal.
- El orden corresponde a los puntos del modelo. La lista es una instantánea; Los cambios de menú posteriores no actualizan la matriz guardada.

<a name="uo-getmenuitemsex-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmenuitemsex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetMenuItemsEx("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitemsex-1-mostrar-todos-los-elementos-guión-directo"></a>
#### 1. Mostrar todos los elementos: guión directo

**Parámetros y flujo de ejecución:**

- Una matriz vacía es segura para bucles.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitemsex-2-el-primer-punto-es-la-función-del-script"></a>
#### 2. El primer punto es la función del script.

**Parámetros y flujo de ejecución:**

- El índice 0 se lee sólo después de comprobar el tamaño.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitemsex-3-guardar-instantánea-antes-de-cerrar-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar instantánea antes de cerrar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz permanece disponible después de cancelar el menú del servidor.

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-menuhookpresent"></a>
## UO.MenuHookPresent

[Українська](UO-Topic-menus-context-menus#uo-menuhookpresent) · [Русский](RU-UO-Topic-menus-context-menus#uo-menuhookpresent) · [English](EN-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Français](FR-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Italiano](IT-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Español](ES-UO-Topic-menus-context-menus#uo-menuhookpresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-menuhookpresent) · [日本語](JA-UO-Topic-menus-context-menus#uo-menuhookpresent) · [한국어](KO-UO-Topic-menus-context-menus#uo-menuhookpresent)

<a name="uo-menuhookpresent-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.MenuHookPresent();
```

Lee la presencia de ganchos de menú registrados.

<a name="uo-menuhookpresent-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-menuhookpresent-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 - _manager.HasMenuHooks, 0 - sin ganchos. Es posible que aún falte el menú en sí.

<a name="uo-menuhookpresent-comportamiento"></a>
### Comportamiento

- Lee la presencia de ganchos de menú registrados. No espera un menú, no comprueba el servidor y no consume un gancho.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="uo-menuhookpresent-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-menuhookpresent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menuhookpresent-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee la presencia de ganchos de menú registrados.

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="uo-menuhookpresent-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Lee la presencia de ganchos de menú registrados. No espera un menú, no comprueba el servidor y no consume un gancho.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
```

<a name="uo-menuhookpresent-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-menupresent"></a>
## UO.MenuPresent

[Українська](UO-Topic-menus-context-menus#uo-menupresent) · [Русский](RU-UO-Topic-menus-context-menus#uo-menupresent) · [English](EN-UO-Topic-menus-context-menus#uo-menupresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-menupresent) · [Français](FR-UO-Topic-menus-context-menus#uo-menupresent) · [Italiano](IT-UO-Topic-menus-context-menus#uo-menupresent) · [Español](ES-UO-Topic-menus-context-menus#uo-menupresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-menupresent) · [日本語](JA-UO-Topic-menus-context-menus#uo-menupresent) · [한국어](KO-UO-Topic-menus-context-menus#uo-menupresent)

<a name="uo-menupresent-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.MenuPresent();
```

MenuPresent llama directamente a WaitingMenu.

<a name="uo-menupresent-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-menupresent-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 - hay un menú de servidor, 0 - no.

<a name="uo-menupresent-comportamiento"></a>
### Comportamiento

- MenuPresent llama directamente a WaitingMenu. No marca GetGumpsCount, menús contextuales ni ganchos registrados.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="uo-menupresent-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-menupresent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menupresent-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- MenuPresent llama directamente a WaitingMenu.

```csharp
UO.Print(UO.MenuPresent());
```

<a name="uo-menupresent-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- MenuPresent llama directamente a WaitingMenu. No marca GetGumpsCount, menús contextuales ni ganchos registrados.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-menupresent-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-requestcontextmenu"></a>
## UO.RequestContextMenu

[Українська](UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-requestcontextmenu)

<a name="uo-requestcontextmenu-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.RequestContextMenu(object? arg0);
```

Solicita el menú contextual del objeto.

<a name="uo-requestcontextmenu-parámetros"></a>
### Parámetros

- `id` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.

<a name="uo-requestcontextmenu-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-requestcontextmenu-comportamiento"></a>
### Comportamiento

- Llamadas de puente GameActions.OpenPopupMenu. La respuesta se guarda por separado y se lee GetContextMenu; El comando no selecciona la barra de menú.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

<a name="uo-requestcontextmenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-requestcontextmenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="uo-requestcontextmenu-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita el menú contextual del objeto.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Llamadas de puente GameActions.OpenPopupMenu. La respuesta se guarda por separado y se lee GetContextMenu; El comando no selecciona la barra de menú.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setcontextmenuhook"></a>
## UO.SetContextMenuHook

[Українська](UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Русский](RU-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [English](EN-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Français](FR-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Italiano](IT-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Español](ES-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [日本語](JA-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [한국어](KO-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

<a name="uo-setcontextmenuhook-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Registra una selección única de un elemento del menú contextual.

<a name="uo-setcontextmenuhook-parámetros"></a>
### Parámetros

- `MenuID` — Serie del objeto de menú, reducida a uint; 0 se adapta a cualquier serial. Esto no es un servidor gump ID.
- `EntryNumber` — Índice de punto cero; un valor negativo desactiva el enlace de contexto pendiente. 0..GetArrayLength(UO.GetContextMenu())-1.

<a name="uo-setcontextmenuhook-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-setcontextmenuhook-comportamiento"></a>
### Comportamiento

- Bridge pasa datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks espera un menú contextual coincidente existente.
- Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este configurador no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

<a name="uo-setcontextmenuhook-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-setcontextmenuhook-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Registra una selección única de un elemento del menú contextual.

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge pasa datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks espera un menú contextual coincidente existente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="uo-setcontextmenuhook-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este configurador no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

---

<a name="uo-waitmenu"></a>
## UO.WaitMenu

[Українська](UO-Topic-menus-context-menus#uo-waitmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitmenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitmenu)

<a name="uo-waitmenu-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Registra hasta tres ganchos de menú de un solo uso.

<a name="uo-waitmenu-parámetros"></a>
### Parámetros

- `prompt`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `MenuCaption`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `prompt1`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `prompt2`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `prompt3`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `choice` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.
- `ElementCaption` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.
- `choice1` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.
- `choice2` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.
- `choice3` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.

<a name="uo-waitmenu-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-waitmenu-comportamiento"></a>
### Comportamiento

- Cada par se pasa a _manager.AddMenuHook(mensaje, elección, false). Los formularios registrados son argumentos 2/4/6. false indica gancho desechable; AutoMenu/dos argumentos VendorMenu usa un gancho constante.
- No bloquea el script hasta que aparece el menú. El gerente consume el gancho cuando el menú es adecuado; el resultado de la ejecución por parte del servidor no se devuelve. Para un menú use WaitingMenu, para ganchos - MenuHookPresent.
- Para formularios de menú/opción, el administrador selecciona el primer menú cuyo título contiene mensajes, sin distinguir entre mayúsculas y minúsculas; SessionMenu selecciona el primer elemento cuyo nombre contiene opciones, y tampoco distingue entre mayúsculas y minúsculas. El texto en blanco es adecuado para cualquier persona; El texto numérico es un fragmento del nombre, no un índice. Una selección exitosa envía una respuesta y cierra el menú local. Un enlace único se elimina sólo después de una selección exitosa; queda un gancho permanente.

<a name="uo-waitmenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waitmenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Registra hasta tres ganchos de menú de un solo uso.

```csharp
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Cada par se pasa a _manager.AddMenuHook(mensaje, elección, false). Los formularios registrados son argumentos 2/4/6. false indica gancho desechable; AutoMenu/dos argumentos VendorMenu usa un gancho constante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

<a name="uo-waitmenu-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No bloquea el script hasta que aparece el menú. El gerente consume el gancho cuando el menú es adecuado; el resultado de la ejecución por parte del servidor no se devuelve. Para un menú use WaitingMenu, para ganchos - MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```

---

<a name="uo-waittextentry"></a>
## UO.WaitTextEntry

[Українська](UO-Topic-menus-context-menus#uo-waittextentry) · [Русский](RU-UO-Topic-menus-context-menus#uo-waittextentry) · [English](EN-UO-Topic-menus-context-menus#uo-waittextentry) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waittextentry) · [Français](FR-UO-Topic-menus-context-menus#uo-waittextentry) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waittextentry) · [Español](ES-UO-Topic-menus-context-menus#uo-waittextentry) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waittextentry) · [日本語](JA-UO-Topic-menus-context-menus#uo-waittextentry) · [한국어](KO-UO-Topic-menus-context-menus#uo-waittextentry)

<a name="uo-waittextentry-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTextEntry(object? arg0);
```

Intenta escribir texto en la entrada de texto del gump actual.

<a name="uo-waittextentry-parámetros"></a>
### Parámetros

- `Value` — Texto a través de ToString; guardado como transmitido.

<a name="uo-waittextentry-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-waittextentry-comportamiento"></a>
### Comportamiento

- ExecuteClientApiCompatibility llama a SetGumpValue(-1, "entrada de texto", -1, Texto(0)). key=-1 no es un índice nulo normal: la escritura solo es posible si un campo existente se asigna a dicho ID en la implementación de gump.
- No espera a un futuro gump, no abre un mensaje y no registra un gancho. Si no hay ningún campo coincidente, SetGumpValue muestra un mensaje. Para un campo conocido, utilice SetGump con un ID/index explícito.

<a name="uo-waittextentry-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittextentry-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTextEntry");
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Intenta escribir texto en la entrada de texto del gump actual.

```csharp
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteClientApiCompatibility llama a SetGumpValue(-1, "entrada de texto", -1, Texto(0)). key=-1 no es un índice nulo normal: la escritura solo es posible si un campo existente se asigna a dicho ID en la implementación de gump.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittextentry-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No espera a un futuro gump, no abre un mensaje y no registra un gancho. Si no hay ningún campo coincidente, SetGumpValue muestra un mensaje. Para un campo conocido, utilice SetGump con un ID/index explícito.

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```

---

<a name="uo-waitingformenu"></a>
## UO.WaitingForMenu

[Українська](UO-Topic-menus-context-menus#uo-waitingformenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitingformenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitingformenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitingformenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitingformenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitingformenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitingformenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitingformenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitingformenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitingformenu)

<a name="uo-waitingformenu-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

El número requerido de apariciones del menú del servidor es limitado.

<a name="uo-waitingformenu-parámetros"></a>
### Parámetros

- `delay`: tiempo de espera int en milisegundos, negativo se convierte en 0. Incluso con 0 se realiza una verificación.
- `delayValue`: tiempo de espera int en milisegundos, negativo se convierte en 0. Incluso con 0 se realiza una verificación.
- `menuCount` — Número opcional de apariciones, mínimo 1; el valor predeterminado es 1. Este no es el número de elementos del menú.
- `menuCountValue` — Número opcional de apariciones, mínimo 1; el valor predeterminado es 1. Este no es el número de elementos del menú.
- `blockMenu`: un número opcional distinto de cero cierra el menú cuando se cumple la condición; 0 lo deja.
- `blockMenuValue`: un número opcional distinto de cero cierra el menú cuando se cumple la condición; 0 lo deja.
- `menuName` - Título exacto opcional, distingue entre mayúsculas y minúsculas; vacío lo permite cualquiera.
- `menuNameValue` - Título exacto opcional, distingue entre mayúsculas y minúsculas; vacío lo permite cualquiera.
- `skillOrSerial` - Último argumento opcional: TriggerWaitAction puede usar la habilidad nombrada o el objeto llamado serial primero. De forma predeterminada, 0 no es ninguna acción.

<a name="uo-waitingformenu-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 - se notan al menos menuCount apariciones diferentes y la última tiene el título deseado; 0 - tiempo de espera. El menú existente se puede contar inmediatamente.

<a name="uo-waitingformenu-comportamiento"></a>
### Comportamiento

- Después de TriggerWaitAction se lee GetLastMenuIdentity; la nueva identidad aumenta el contador. Una identidad vacía restablece la memoria de la anterior, por lo que el mismo menú se puede volver a contar después de cerrar/reabrir.
- El límite de conteo se verifica solo con una nueva identidad. Si y coincide, blockMenu cierra el menú. Entre controles UO.Wait a 25 ms; el encabezado lo verifica el ordinal, no la subcadena.

<a name="uo-waitingformenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waitingformenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.WaitingForMenu(3000);
UO.Print("WaitingForMenu: " + Convert.ToString(result));
```

<a name="uo-waitingformenu-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- El número requerido de apariciones del menú del servidor es limitado.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

<a name="uo-waitingformenu-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Después de TriggerWaitAction se lee GetLastMenuIdentity; la nueva identidad aumenta el contador. Una identidad vacía restablece la memoria de la anterior, por lo que el mismo menú se puede volver a contar después de cerrar/reabrir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

<a name="uo-waitingformenu-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El límite de conteo se verifica solo con una nueva identidad. Si y coincide, blockMenu cierra el menú. Entre controles UO.Wait a 25 ms; el encabezado lo verifica el ordinal, no la subcadena.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waitingmenu"></a>
## UO.WaitingMenu

[Українська](UO-Topic-menus-context-menus#uo-waitingmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitingmenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitingmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitingmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitingmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitingmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitingmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitingmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitingmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitingmenu)

<a name="uo-waitingmenu-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.WaitingMenu();
```

Lee _world.ServerMenus.Snapshot().Length != 0.

<a name="uo-waitingmenu-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-waitingmenu-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 - ServerMenus tiene al menos un menú, 0 - no. Esto es tener un menú, no esperar un guión.

<a name="uo-waitingmenu-comportamiento"></a>
### Comportamiento

- Lee _world.ServerMenus.Snapshot().Length != 0. Los menús del servidor heredado están separados de los menús contextuales y del servidor normal.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="uo-waitingmenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waitingmenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.WaitingMenu();
UO.Print("WaitingMenu: " + Convert.ToString(result));
```

<a name="uo-waitingmenu-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

<a name="uo-waitingmenu-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Lee _world.ServerMenus.Snapshot().Length != 0. Los menús del servidor heredado están separados de los menús contextuales y del servidor normal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitingmenu-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
