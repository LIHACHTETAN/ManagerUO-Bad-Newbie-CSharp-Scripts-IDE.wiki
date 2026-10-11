[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Ventanas Gump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Leer ventanas del servidor y enviar respuestas: botones, casillas de verificación, botones de opción y campos. La ventana ID, el propietario serial y el índice de ventana abierta no son intercambiables.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| GetGump | [UO.GetGump](ES-UO-Topic-gumps#uo-getgump) |
| GetGumpInfo | [UO.GetGumpInfo](ES-UO-Topic-gumps#uo-getgumpinfo) |
| Gump ID / Serial | [UO.GetGumpID](ES-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](ES-UO-Topic-gumps#uo-getgumpserial) |
| Text Lines | [UO.GetGumpTextLines](ES-UO-Topic-gumps#uo-getgumptextlines) · [UO.GetGumpFullLines](ES-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](ES-UO-Topic-gumps#uo-getgumpshortlines) |
| Buttons | [UO.GetGumpButtonsDescription](ES-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.NumGumpButton](ES-UO-Topic-gumps#uo-numgumpbutton) |
| CheckBox | [UO.NumGumpCheckBox](ES-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.GumpAutoCheckBox](ES-UO-Topic-gumps#uo-gumpautocheckbox) |
| RadioButton | [UO.NumGumpRadiobutton](ES-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.GumpAutoRadiobutton](ES-UO-Topic-gumps#uo-gumpautoradiobutton) |
| TextEntry | [UO.NumGumpTextEntry](ES-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoTextEntry](ES-UO-Topic-gumps#uo-gumpautotextentry) |
| WaitGump | [UO.WaitGump](ES-UO-Topic-gumps#uo-waitgump) |
| SelectGump | [UO.SelectGump](ES-UO-Topic-gumps#uo-selectgump) |
| SendGumpSelect | [UO.SendGumpSelect](ES-UO-Topic-gumps#uo-sendgumpselect) |
| Ignore Encías | [UO.AddGumpIgnoreByID](ES-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](ES-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](ES-UO-Topic-gumps#uo-cleargumpsignore) |
| Close Gump | [UO.IsGumpCanBeClosed](ES-UO-Topic-gumps#uo-isgumpcanbeclosed) · [UO.CloseClientGump](ES-UO-Topic-gumps#uo-closeclientgump) · [UO.CancelGump](ES-UO-Topic-gumps#uo-cancelgump) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Información de goma

[UO.GetGump](ES-UO-Topic-gumps#uo-getgump) · [UO.GetGumpID](ES-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](ES-UO-Topic-gumps#uo-getgumpserial) · [UO.GetGumpCount](ES-UO-Topic-gumps#uo-getgumpcount) · [UO.GetGumpsCount](ES-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](ES-UO-Topic-gumps#uo-getgumpinfo) · [UO.GetGumpButtonsDescription](ES-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.GetGumpFullLines](ES-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](ES-UO-Topic-gumps#uo-getgumpshortlines) · [UO.GetGumpTextLines](ES-UO-Topic-gumps#uo-getgumptextlines) · [UO.GumpObject](ES-UO-Topic-gumps#uo-gumpobject) · [UO.LastGump](ES-UO-Topic-gumps#uo-lastgump) · [UO.IsGump](ES-UO-Topic-gumps#uo-isgump) · [UO.GumpExists](ES-UO-Topic-gumps#uo-gumpexists) · [UO.IsGumpCanBeClosed](ES-UO-Topic-gumps#uo-isgumpcanbeclosed)

### Respuestas

[UO.NumGumpButton](ES-UO-Topic-gumps#uo-numgumpbutton) · [UO.NumGumpCheckBox](ES-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.NumGumpRadiobutton](ES-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.NumGumpTextEntry](ES-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoCheckBox](ES-UO-Topic-gumps#uo-gumpautocheckbox) · [UO.GumpAutoRadiobutton](ES-UO-Topic-gumps#uo-gumpautoradiobutton) · [UO.GumpAutoTextEntry](ES-UO-Topic-gumps#uo-gumpautotextentry) · [UO.WaitGump](ES-UO-Topic-gumps#uo-waitgump) · [UO.WaitGumpCheck](ES-UO-Topic-gumps#uo-waitgumpcheck) · [UO.WaitGumpEntry](ES-UO-Topic-gumps#uo-waitgumpentry) · [UO.SelectGump](ES-UO-Topic-gumps#uo-selectgump) · [UO.SendGumpSelect](ES-UO-Topic-gumps#uo-sendgumpselect) · [UO.SetGump](ES-UO-Topic-gumps#uo-setgump)

### Ignore / Cerrar

[UO.AddGumpIgnoreByID](ES-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](ES-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](ES-UO-Topic-gumps#uo-cleargumpsignore) · [UO.CancelGump](ES-UO-Topic-gumps#uo-cancelgump) · [UO.CloseClientGump](ES-UO-Topic-gumps#uo-closeclientgump)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetGumpInfo

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-gumps#uo-getgumpinfo)

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitGump

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-gumps#uo-waitgump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

## Referencia completa de comandos

---

<a name="uo-addgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[Українська](UO-Topic-gumps#uo-addgumpignorebyid) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyid) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyid) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyid) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyid) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyid) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyid) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyid) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyid)

<a name="uo-addgumpignorebyid-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.AddGumpIgnoreByID(object? arg0);
```

Agrega el gump numérico ID a la lista de excepciones locales utilizada por `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyid-parámetros"></a>
### Parámetros

- `ID` es un gump numérico ID que devuelve `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyid-valor-devuelto"></a>
### Valor devuelto

`void`. Agregar ID no cierra la ventana ni confirma que el servidor la haya procesado.

<a name="uo-addgumpignorebyid-comportamiento"></a>
### Comportamiento

<a name="uo-addgumpignorebyid-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-addgumpignorebyid-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-1-elimina-el-gump-con-id-123-del-resultado-de-uogetgumpinfo---guión-directo"></a>
#### 1. Elimina el gump con ID 123 del resultado de UO.GetGumpInfo. - guión directo

**Parámetros y flujo de ejecución:**

- Elimina el gump con ID 123 del resultado de UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-2-almacene-id-en-una-variable-antes-de-lanzar-la-excepción---función-de-guión"></a>
#### 2. Almacene ID en una variable antes de lanzar la excepción. - función de guión

**Parámetros y flujo de ejecución:**

- Almacene ID en una variable antes de lanzar la excepción.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="uo-addgumpignorebyid-3-agrega-un-poco-de-id-cada-excepción-afecta-a-getgumpinfo---clase-de-guión"></a>
#### 3. Agrega un poco de ID; cada excepción afecta a GetGumpInfo. - clase de guión

**Parámetros y flujo de ejecución:**

- Agrega un poco de ID; cada excepción afecta a GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

---

<a name="uo-addgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[Українська](UO-Topic-gumps#uo-addgumpignorebyserial) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyserial) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyserial) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyserial) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyserial) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyserial) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyserial) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyserial) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyserial)

<a name="uo-addgumpignorebyserial-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.AddGumpIgnoreBySerial(object? arg0);
```

Agrega gump serial a la lista de excepciones locales utilizada por `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyserial-parámetros"></a>
### Parámetros

- `Serial` es un gump numérico serial que devuelve `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyserial-valor-devuelto"></a>
### Valor devuelto

`void`. Agregar serial no cierra la ventana ni confirma que el servidor la haya procesado.

<a name="uo-addgumpignorebyserial-comportamiento"></a>
### Comportamiento

<a name="uo-addgumpignorebyserial-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-addgumpignorebyserial-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-1-elimine-gump-con-el-serial-1073741824-del-resultado-uogetgumpinfo---guión-directo"></a>
#### 1. Elimine gump con el serial 1073741824 del resultado UO.GetGumpInfo. - guión directo

**Parámetros y flujo de ejecución:**

- Elimine gump con el serial 1073741824 del resultado UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-2-pasar-serial-desde-una-variable---función-de-guión"></a>
#### 2. Pasar serial desde una variable. - función de guión

**Parámetros y flujo de ejecución:**

- Pasar serial desde una variable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="uo-addgumpignorebyserial-3-elimine-dos-gomas-serial-de-la-salida-de-getgumpinfo---clase-de-guión"></a>
#### 3. Elimine dos gomas serial de la salida de GetGumpInfo. - clase de guión

**Parámetros y flujo de ejecución:**

- Elimine dos gomas serial de la salida de GetGumpInfo.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

---

<a name="uo-cancelgump"></a>
## UO.CancelGump

[Українська](UO-Topic-gumps#uo-cancelgump) · [Русский](RU-UO-Topic-gumps#uo-cancelgump) · [English](EN-UO-Topic-gumps#uo-cancelgump) · [Deutsch](DE-UO-Topic-gumps#uo-cancelgump) · [Français](FR-UO-Topic-gumps#uo-cancelgump) · [Italiano](IT-UO-Topic-gumps#uo-cancelgump) · [Español](ES-UO-Topic-gumps#uo-cancelgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cancelgump) · [日本語](JA-UO-Topic-gumps#uo-cancelgump) · [한국어](KO-UO-Topic-gumps#uo-cancelgump)

<a name="uo-cancelgump-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

Cierra el servidor seleccionado mediante un solucionador compatible CloseSimpleGump.

<a name="uo-cancelgump-parámetros"></a>
### Parámetros

- `gumpId` - Opcional int/valor numérico. El solucionador primero busca un servidor/local coincidente serial, luego el índice de gump del servidor. Sin argumento, se pasa -1 y se selecciona el último gump.

<a name="uo-cancelgump-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-cancelgump-comportamiento"></a>
### Comportamiento

- Un argumento llamado gumpId no garantiza buscar solo ID. CloseGumpUnsafe para el botón de envío de gump del servidor 0, luego elimina la ventana local. Si no se encuentra gump, no se realiza ninguna acción. Esto no es CancelMenu, ni borra el WaitGump pendiente.

<a name="uo-cancelgump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-cancelgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CancelGump");
UO.CancelGump();
```

<a name="uo-cancelgump-1-cerrar-el-último-golpe---guión-directo"></a>
#### 1. Cerrar el último golpe - guión directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumento selecciona el último servidor disponible.

```csharp
UO.CancelGump();
```

<a name="uo-cancelgump-2-cerrar-gump-mediante-id-conocido---función-de-script"></a>
#### 2. Cerrar gump mediante ID conocido - función de script

**Parámetros y flujo de ejecución:**

- Se utiliza el ID real del primer gump; la lista puede cambiar entre llamadas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cancelgump-3-último-índice-explícito-clase-de-script"></a>
#### 3. Último índice explícito: clase de script

**Parámetros y flujo de ejecución:**

- El valor -1 selecciona explícitamente el último gump en el solucionador.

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
        UO.CancelGump(-1);
        return null;
    }
}
```

---

<a name="uo-cleargumpsignore"></a>
## UO.ClearGumpsIgnore

[Українська](UO-Topic-gumps#uo-cleargumpsignore) · [Русский](RU-UO-Topic-gumps#uo-cleargumpsignore) · [English](EN-UO-Topic-gumps#uo-cleargumpsignore) · [Deutsch](DE-UO-Topic-gumps#uo-cleargumpsignore) · [Français](FR-UO-Topic-gumps#uo-cleargumpsignore) · [Italiano](IT-UO-Topic-gumps#uo-cleargumpsignore) · [Español](ES-UO-Topic-gumps#uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cleargumpsignore) · [日本語](JA-UO-Topic-gumps#uo-cleargumpsignore) · [한국어](KO-UO-Topic-gumps#uo-cleargumpsignore)

<a name="uo-cleargumpsignore-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ClearGumpsIgnore();
```

Borra ambos conjuntos de tiempo de ejecución ignorados de gump ID y gump serial.

<a name="uo-cleargumpsignore-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-cleargumpsignore-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-cleargumpsignore-comportamiento"></a>
### Comportamiento

- No cierra las ventanas. Después de borrar, GetGumpInfo puede volver a devolver una instantánea del gump previamente ignorado.

<a name="uo-cleargumpsignore-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-cleargumpsignore-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Borra ambos conjuntos de tiempo de ejecución ignorados de gump ID y gump serial.

```csharp
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Elimine la regla de ignorar agregada.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="uo-cleargumpsignore-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

---

<a name="uo-closeclientgump"></a>
## UO.CloseClientGump

[Українська](UO-Topic-gumps#uo-closeclientgump) · [Русский](RU-UO-Topic-gumps#uo-closeclientgump) · [English](EN-UO-Topic-gumps#uo-closeclientgump) · [Deutsch](DE-UO-Topic-gumps#uo-closeclientgump) · [Français](FR-UO-Topic-gumps#uo-closeclientgump) · [Italiano](IT-UO-Topic-gumps#uo-closeclientgump) · [Español](ES-UO-Topic-gumps#uo-closeclientgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-closeclientgump) · [日本語](JA-UO-Topic-gumps#uo-closeclientgump) · [한국어](KO-UO-Topic-gumps#uo-closeclientgump)

<a name="uo-closeclientgump-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.CloseClientGump(object? arg0);
```

Elimina los gumps del servidor local cuyo ServerSerial coincide con el ID pasado.

<a name="uo-closeclientgump-parámetros"></a>
### Parámetros

- `ID` es un gump ID int/numérico en comparación con ServerSerial. Este no es un índice de lista ni una publicación serial local.

<a name="uo-closeclientgump-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-closeclientgump-comportamiento"></a>
### Comportamiento

- Itera a través de ServerGumpsUnsafe, crea una instantánea de todas las coincidencias y llama a Dispose. No envía el botón 0 ni el resultado del formulario al servidor. Si no hay coincidencias, nada cambia.

<a name="uo-closeclientgump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-closeclientgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="uo-closeclientgump-1-cierre-el-primer-gump-con-id---guión-directo"></a>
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

<a name="uo-closeclientgump-2-id-de-variable---función-de-script"></a>
#### 2. ID de variable - función de script

**Parámetros y flujo de ejecución:**

- Especifique ID del servidor deseado; no se aceptan coincidencias.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="uo-closeclientgump-3-volver-a-cerrar---clase-de-secuencia-de-comandos"></a>
#### 3. Volver a cerrar - Clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de la primera eliminación, el segundo cierre generalmente ya no encuentra la ventana.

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

---

<a name="uo-getgump"></a>
## UO.GetGump

[Українська](UO-Topic-gumps#uo-getgump) · [Русский](RU-UO-Topic-gumps#uo-getgump) · [English](EN-UO-Topic-gumps#uo-getgump) · [Deutsch](DE-UO-Topic-gumps#uo-getgump) · [Français](FR-UO-Topic-gumps#uo-getgump) · [Italiano](IT-UO-Topic-gumps#uo-getgump) · [Español](ES-UO-Topic-gumps#uo-getgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgump) · [日本語](JA-UO-Topic-gumps#uo-getgump) · [한국어](KO-UO-Topic-gumps#uo-getgump)

<a name="uo-getgump-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetGump(object? arg0);
dynamic UO.GetGump(object? arg0, object? arg1);
dynamic UO.GetGump(object? arg0, object? arg1, object? arg2);
```

Lee un campo del servidor seleccionado. Le permite configurar explícitamente el selector de ventana.

<a name="uo-getgump-parámetros"></a>
### Parámetros

- `gumpId` - Opcional primero int en los formularios (gumpId,identificador) ​​y (gumpId,identificador,clave). int o cadena numérica: primero busca una coincidencia exacta de GumpID/serial y luego el índice con 0. -1 es el gump seleccionado por este script, y si no está, el último en la lista actual. Otros int negativos conservan el bit ID de 32. Este es un selector, a diferencia del estricto GumpIndex en NumGump*.
- `identifier` - string no distingue entre mayúsculas y minúsculas. Todos los valores admitidos y tipos de resultados se enumeran en la sección Devoluciones. El nombre desconocido devuelve una cadena vacía.
- `key` - Opcional int, predeterminado - 1. Índice con 0 para botón/texto/object/comando; este no es el control ID. Un índice negativo y fuera de límites dan como resultado 0 para el botón o una cadena vacía para los campos de texto. Otros identificadores no utilizan clave.

<a name="uo-getgump-valor-devuelto"></a>
### Valor devuelto

El tipo de resultado depende del identificador. int: buttonlen — número de botones normales; botón — ID de botón por clave de índice; textlen — número de elementos de texto disponibles; injid — índice de la ventana actual; respondió — 0 (el historial de respuestas no se almacena); inclient: 1 para una ventana activa encontrada, 0 si está ausente; objectcount: número de controles activos, incluidos los anidados. string: serial y gumpid - cadenas hexadecimales 0xXXXXXXX; texto: texto del elemento en la clave de índice; object — nombre del tipo de control; comando: descripción del control (tipo, página, ID, coordenadas, dimensiones y campos admitidos). Si no hay ventana, los identificadores numéricos dan 0, los identificadores de cadena dan una cadena vacía. injid=0 también es un primer índice válido: 0 por sí solo no prueba la ausencia de una ventana. Esto no es Array o Pascal TGumpInfo.

<a name="uo-getgump-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- SelectGump/InfoGump especifica la ventana seleccionada solo en el tiempo de ejecución actual. Si la ventana seleccionada está cerrada, se utiliza el último elemento de la lista actual, que no es necesariamente el elemento más reciente en el tiempo.
- textlen/text se refieren a los controles de texto disponibles, no al grupo de cadenas original del paquete del servidor. object/command se refiere a todo el árbol de controles en vivo. Los índices de diferentes listas no se pueden mezclar.
- Cada llamada lee el estado actual por separado. Para serial, GumpID y listas coincidentes, utilice GetGumpInfo.

<a name="uo-getgump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgump-1-leer-id-de-la-ventana-seleccionada---script-directo"></a>
#### 1. Leer ID de la ventana seleccionada - script directo

**Parámetros y flujo de ejecución:**

- gumpid y serial devuelven cadenas ya formateadas en hexadecimal; no se necesita maleficio adicional. Las líneas vacías significan que no hay ventana al leer.

```csharp
var id = UO.GetGump("gumpid");
var serial = UO.GetGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-getgump-2-enumerar-id-de-botón-función-de-secuencia-de-comandos"></a>
#### 2. Enumerar ID de botón: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- buttonlen — número de botones; i es el índice de la fila desde 0 hasta contar-1. Botón - ID para respuesta, no gráficos ni índice. Al cambiar de ventana, vuelva a leer la lista.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.GetGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgump-3-leer-texto-después-de-la-selección---clase-de-script"></a>
#### 3. Leer texto después de la selección - clase de script

**Parámetros y flujo de ejecución:**

- 0x12345678 es un ejemplo de GumpID/serial, reemplace ID con la forma deseada. texto con clave=0 lee el primer control de texto disponible; esta es una lista diferente al botón.
- SelectGump informa la ausencia de la ventana especificada, pero no bloquea la lectura posterior: verifique el gumpid devuelto por separado si es necesario.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.GetGump("inclient")))
        {
            var count = UO.GetGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.GetGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getgumpbuttonsdescription"></a>
## UO.GetGumpButtonsDescription

[Українська](UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Русский](RU-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [English](EN-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Français](FR-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Italiano](IT-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Español](ES-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [日本語](JA-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [한국어](KO-UO-Topic-gumps#uo-getgumpbuttonsdescription)

<a name="uo-getgumpbuttonsdescription-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetGumpButtonsDescription(object? arg0);
```

Devuelve descripciones de los botones regulares de gump del servidor.

<a name="uo-getgumpbuttonsdescription-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="uo-getgumpbuttonsdescription-valor-devuelto"></a>
### Valor devuelto

Matriz<string>: descripciones de botones normales. [] - índice no válido o elementos no coincidentes. El índice de la fila comienza con 0; no es un control ID.

<a name="uo-getgumpbuttonsdescription-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Cada línea contiene ButtonID, acción, toPage y gráficos. Los botones de radio no son botones de respuesta normales.
- Cuando SilentMode=0 el resultado no vacío también se agrega a la ventana de texto y la abre. SetSilentMode(1) deja solo devolver la matriz.

<a name="uo-getgumpbuttonsdescription-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgumpbuttonsdescription-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetGumpButtonsDescription(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpbuttonsdescription-1-leer-la-primera-línea---guión-directo"></a>
#### 1. Leer la primera línea - guión directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana. ArrayLength comprueba la presencia de una línea antes de llamar a las líneas[0].

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-2-recorrer-todas-las-líneas-sin-ventana-automática---función-de-script"></a>
#### 2. Recorrer todas las líneas sin ventana automática - función de script

**Parámetros y flujo de ejecución:**

- SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo todavía genera las líneas.
- i es el índice de la matriz; Tome ID del botón/interruptor deseado de la descripción correspondiente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-3-leer-los-últimos-datos-de-la-ventana-del-servidor-abierto-clase-de-secuencia-de-comandos"></a>
#### 3. Leer los últimos datos de la ventana del servidor abierto: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El recuento se convierte al índice de la última ventana. Los datos se leen desde el servidor cargado; Las ventanas locales no se incluyen aquí.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumpcount"></a>
## UO.GetGumpCount

[Українська](UO-Topic-gumps#uo-getgumpcount) · [Русский](RU-UO-Topic-gumps#uo-getgumpcount) · [English](EN-UO-Topic-gumps#uo-getgumpcount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpcount) · [Français](FR-UO-Topic-gumps#uo-getgumpcount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpcount) · [Español](ES-UO-Topic-gumps#uo-getgumpcount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpcount) · [日本語](JA-UO-Topic-gumps#uo-getgumpcount) · [한국어](KO-UO-Topic-gumps#uo-getgumpcount)

<a name="uo-getgumpcount-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetGumpCount();
```

Versión corta GetGumpsCount: número de servidores activos.

<a name="uo-getgumpcount-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getgumpcount-valor-devuelto"></a>
### Valor devuelto

int >= 0: número de ventanas, no el índice de la última ventana. 0: la lista está vacía.

<a name="uo-getgumpcount-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

<a name="uo-getgumpcount-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgumpcount-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetGumpCount();
UO.Print("GetGumpCount: " + Convert.ToString(result));
```

<a name="uo-getgumpcount-1-compruebe-las-ventanas-del-servidor-script-directo"></a>
#### 1. Compruebe las ventanas del servidor: script directo

**Parámetros y flujo de ejecución:**

- Este es el número de gumps del servidor, no el índice de la ventana; La mochila local y el mapa no están incluidos aquí.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

<a name="uo-getgumpcount-2-leer-id-de-ventanas-abiertas-función-de-secuencia-de-comandos"></a>
#### 2. Leer ID de ventanas abiertas: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Los índices comienzan desde cero. La lista puede cambiar entre llamadas, por lo que se verifica la cantidad actual antes de leerla.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

<a name="uo-getgumpcount-3-esperar-ventana-cronometrada---clase-de-script"></a>
#### 3. Esperar ventana cronometrada - clase de script

**Parámetros y flujo de ejecución:**

- La espera está limitada por un tiempo de espera. La mera presencia de una ventana no prueba que se trate de un elemento necesario; para seleccionar, márquelo ID.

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```

---

<a name="uo-getgumpfulllines"></a>
## UO.GetGumpFullLines

[Українська](UO-Topic-gumps#uo-getgumpfulllines) · [Русский](RU-UO-Topic-gumps#uo-getgumpfulllines) · [English](EN-UO-Topic-gumps#uo-getgumpfulllines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpfulllines) · [Français](FR-UO-Topic-gumps#uo-getgumpfulllines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpfulllines) · [Español](ES-UO-Topic-gumps#uo-getgumpfulllines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpfulllines) · [日本語](JA-UO-Topic-gumps#uo-getgumpfulllines) · [한국어](KO-UO-Topic-gumps#uo-getgumpfulllines)

<a name="uo-getgumpfulllines-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetGumpFullLines(object? arg0);
```

Devuelve descripciones de todos los elementos vivos, incluidos los gumps de servidor anidados.

<a name="uo-getgumpfulllines-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="uo-getgumpfulllines-valor-devuelto"></a>
### Valor devuelto

Matriz<string>: descripciones de todos los elementos vivos, incluidos los anidados. [] - índice no válido o elementos no coincidentes. El índice de la fila comienza con 0; no es un control ID.

<a name="uo-getgumpfulllines-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Descripciones del árbol de control actual: tipo, página, ID, X/Y, tamaños y campos admitidos. Este no es un paquete de marcado de servidor sin formato.
- Cuando SilentMode=0 el resultado no vacío también se agrega a la ventana de texto y la abre. SetSilentMode(1) deja solo devolver la matriz.

<a name="uo-getgumpfulllines-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgumpfulllines-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetGumpFullLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpfulllines-1-leer-la-primera-línea---guión-directo"></a>
#### 1. Leer la primera línea - guión directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana. ArrayLength comprueba la presencia de una línea antes de llamar a las líneas[0].

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-2-recorrer-todas-las-líneas-sin-ventana-automática---función-de-script"></a>
#### 2. Recorrer todas las líneas sin ventana automática - función de script

**Parámetros y flujo de ejecución:**

- SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo todavía genera las líneas.
- i es el índice de la matriz; Tome ID del botón/interruptor deseado de la descripción correspondiente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-3-leer-los-últimos-datos-de-la-ventana-del-servidor-abierto-clase-de-secuencia-de-comandos"></a>
#### 3. Leer los últimos datos de la ventana del servidor abierto: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El recuento se convierte al índice de la última ventana. Los datos se leen desde el servidor cargado; Las ventanas locales no se incluyen aquí.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumpid"></a>
## UO.GetGumpID

[Українська](UO-Topic-gumps#uo-getgumpid) · [Русский](RU-UO-Topic-gumps#uo-getgumpid) · [English](EN-UO-Topic-gumps#uo-getgumpid) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpid) · [Français](FR-UO-Topic-gumps#uo-getgumpid) · [Italiano](IT-UO-Topic-gumps#uo-getgumpid) · [Español](ES-UO-Topic-gumps#uo-getgumpid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpid) · [日本語](JA-UO-Topic-gumps#uo-getgumpid) · [한국어](KO-UO-Topic-gumps#uo-getgumpid)

<a name="uo-getgumpid-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetGumpID(object? arg0);
```

Lee el ID del tipo de ventana GumpID del índice gump del servidor.

<a name="uo-getgumpid-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="uo-getgumpid-valor-devuelto"></a>
### Valor devuelto

int — Identificador de tipo de ventana de 32 bits GumpID. 0 es un índice no válido (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más significativo, int es negativo: use Hex (valor) para mostrar. Este no es un type de una materia ni un índice.

<a name="uo-getgumpid-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Para un par serial/GumpID coincidente, use un GetGumpInfo: los campos info[0] e info[1].

<a name="uo-getgumpid-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgumpid-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetGumpID(0);
UO.Print("GetGumpID: " + Convert.ToString(result));
```

<a name="uo-getgumpid-1-mostrar-id-en-hexadecimal-secuencia-de-comandos-directa"></a>
#### 1. Mostrar ID en hexadecimal: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- 0 es el primer índice de la lista de servidores. Hex almacena la representación de bits del int negativo.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-2-límite-de-la-lista-de-verificación-función-de-secuencia-de-comandos"></a>
#### 2. Límite de la lista de verificación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Con una lista inmutable, el recuento está después del último índice, por lo que falta =0. El último índice válido es count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-3-buscar-ventana-abierta-por-id-conocido---clase-de-script"></a>
#### 3. Buscar ventana abierta por ID conocido - clase de script

**Parámetros y flujo de ejecución:**

- 0x999 es un ejemplo de ID; reemplácelo con el ID real de la ventana deseada. El índice, el propietario ID y serial son valores diferentes.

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

---

<a name="uo-getgumpinfo"></a>
## UO.GetGumpInfo

[Українська](UO-Topic-gumps#uo-getgumpinfo) · [Русский](RU-UO-Topic-gumps#uo-getgumpinfo) · [English](EN-UO-Topic-gumps#uo-getgumpinfo) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpinfo) · [Français](FR-UO-Topic-gumps#uo-getgumpinfo) · [Italiano](IT-UO-Topic-gumps#uo-getgumpinfo) · [Español](ES-UO-Topic-gumps#uo-getgumpinfo) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpinfo) · [日本語](JA-UO-Topic-gumps#uo-getgumpinfo) · [한국어](KO-UO-Topic-gumps#uo-getgumpinfo)

<a name="uo-getgumpinfo-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

Devuelve una instantánea coherente de los identificadores y elementos de un único servidor gump.

<a name="uo-getgumpinfo-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="uo-getgumpinfo-valor-devuelto"></a>
### Valor devuelto

Matriz: exactamente cinco elementos: [0] int serial; [1] int ID de Gump; [2] Matriz<string> de textos no vacíos; [3] Matriz<string> descripciones de botones normales; [4] Matriz<string> descripciones de todos los elementos vivos, incluidos los anidados. Un gump no válido/cerrado o ignorado por este script produce una matriz vacía []. ID con el bit más significativo está representado por int negativo. Una matriz de texto vacía en sí misma no significa que no haya ventana.

<a name="uo-getgumpinfo-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- La instantánea completa se copia en una solicitud de hilo del juego. Cambiar/cerrar la ventana después de regresar no cambia la matriz guardada.
- La descripción del control indica el tipo, página, ID, X/Y, dimensiones. Los botones además contienen ButtonID, acción, toPage y graphic; interruptores - ID, marcado, inactivo/activo. Los textos pueden contener espacios y =; La cadena no se puede analizar incondicionalmente por espacios.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial oculta solo el resultado de esta lectura en el script actual; ClearGumpsIgnore elimina estos filtros. GetGumpsCount no disminuye.

<a name="uo-getgumpinfo-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgumpinfo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetGumpInfo(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpinfo-1-leer-ambos-id---guión-directo"></a>
#### 1. Leer ambos ID - guión directo

**Parámetros y flujo de ejecución:**

- GumpIndex=0: el primer servidor. La comprobación de longitud protege el acceso a los campos de ventana que faltan.
- información[0] — serial, información[1] — GumpID; ambos pertenecen a la misma grabación.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-2-listar-id-de-botones-reales-función-de-script"></a>
#### 2. Listar ID de botones reales: función de script

**Parámetros y flujo de ejecución:**

- info[3] — conjunto de descripciones de botones; el campo ButtonID en la línea especifica ID para la respuesta. i es solo el índice de la fila, no el ID del botón.
- Los botones de opción son botones de opción y aparecen en info[4], no en la lista de botones normales.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-3-guardar-texto-hasta-cerrar---clase-de-script"></a>
#### 3. Guardar texto hasta cerrar - clase de script

**Parámetros y flujo de ejecución:**

- info[2] - copia de textos. Sólo se permite el cierre de la ventana no inhibida NoClose.
- El cierre no borra los textos guardados; También se acepta una serie vacía de textos para una ventana existente.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getgumpserial"></a>
## UO.GetGumpSerial

[Українська](UO-Topic-gumps#uo-getgumpserial) · [Русский](RU-UO-Topic-gumps#uo-getgumpserial) · [English](EN-UO-Topic-gumps#uo-getgumpserial) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpserial) · [Français](FR-UO-Topic-gumps#uo-getgumpserial) · [Italiano](IT-UO-Topic-gumps#uo-getgumpserial) · [Español](ES-UO-Topic-gumps#uo-getgumpserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpserial) · [日本語](JA-UO-Topic-gumps#uo-getgumpserial) · [한국어](KO-UO-Topic-gumps#uo-getgumpserial)

<a name="uo-getgumpserial-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetGumpSerial(object? arg0);
```

Lee serial propietario de instancia/ventana por índice de gump del servidor.

<a name="uo-getgumpserial-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="uo-getgumpserial-valor-devuelto"></a>
### Valor devuelto

int es el bit 32 serial de la instancia/propietario de la ventana. 0 es un índice no válido (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más significativo, int es negativo: use Hex (valor) para mostrar. Este no es el type del tema y no es un índice.

<a name="uo-getgumpserial-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Para un par serial/GumpID coincidente, use un GetGumpInfo: los campos info[0] e info[1].

<a name="uo-getgumpserial-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgumpserial-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetGumpSerial(0);
UO.Print("GetGumpSerial: " + Convert.ToString(result));
```

<a name="uo-getgumpserial-1-mostrar-id-en-hexadecimal-secuencia-de-comandos-directa"></a>
#### 1. Mostrar ID en hexadecimal: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- 0 es el primer índice de la lista de servidores. Hex almacena la representación de bits del int negativo.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-2-límite-de-la-lista-de-verificación-función-de-secuencia-de-comandos"></a>
#### 2. Límite de la lista de verificación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Con una lista inmutable, el recuento está después del último índice, por lo que falta =0. El último índice válido es count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-3-mostrar-propietarios-de-todas-las-ventanas-del-servidor-cargadas---clase-de-script"></a>
#### 3. Mostrar propietarios de todas las ventanas del servidor cargadas - clase de script

**Parámetros y flujo de ejecución:**

- El serial es propiedad de la ventana del servidor o de su propietario según el contrato de comando. No se puede utilizar en lugar del índice gump.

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
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```

---

<a name="uo-getgumpshortlines"></a>
## UO.GetGumpShortLines

[Українська](UO-Topic-gumps#uo-getgumpshortlines) · [Русский](RU-UO-Topic-gumps#uo-getgumpshortlines) · [English](EN-UO-Topic-gumps#uo-getgumpshortlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpshortlines) · [Français](FR-UO-Topic-gumps#uo-getgumpshortlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpshortlines) · [Español](ES-UO-Topic-gumps#uo-getgumpshortlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpshortlines) · [日本語](JA-UO-Topic-gumps#uo-getgumpshortlines) · [한국어](KO-UO-Topic-gumps#uo-getgumpshortlines)

<a name="uo-getgumpshortlines-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetGumpShortLines(object? arg0);
```

Devuelve descripciones de elementos de texto y botones del servidor gump.

<a name="uo-getgumpshortlines-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="uo-getgumpshortlines-valor-devuelto"></a>
### Valor devuelto

Matriz<string>: descripciones de elementos de texto y botones. [] - índice no válido o elementos no coincidentes. El índice de la fila comienza con 0; no es un control ID.

<a name="uo-getgumpshortlines-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- La lista corta excluye decoraciones sin texto y sin el tipo Botón; Incluye botones de opción.
- Cuando SilentMode=0 el resultado no vacío también se agrega a la ventana de texto y la abre. SetSilentMode(1) deja solo devolver la matriz.

<a name="uo-getgumpshortlines-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgumpshortlines-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetGumpShortLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpshortlines-1-leer-la-primera-línea---guión-directo"></a>
#### 1. Leer la primera línea - guión directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana. ArrayLength comprueba la presencia de una línea antes de llamar a las líneas[0].

```csharp
var lines = UO.GetGumpShortLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-2-recorrer-todas-las-líneas-sin-ventana-automática---función-de-script"></a>
#### 2. Recorrer todas las líneas sin ventana automática - función de script

**Parámetros y flujo de ejecución:**

- SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo todavía genera las líneas.
- i es el índice de la matriz; Tome ID del botón/interruptor deseado de la descripción correspondiente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpShortLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-3-leer-los-últimos-datos-de-la-ventana-del-servidor-abierto-clase-de-secuencia-de-comandos"></a>
#### 3. Leer los últimos datos de la ventana del servidor abierto: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El recuento se convierte al índice de la última ventana. Los datos se leen desde el servidor cargado; Las ventanas locales no se incluyen aquí.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpShortLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumptextlines"></a>
## UO.GetGumpTextLines

[Українська](UO-Topic-gumps#uo-getgumptextlines) · [Русский](RU-UO-Topic-gumps#uo-getgumptextlines) · [English](EN-UO-Topic-gumps#uo-getgumptextlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumptextlines) · [Français](FR-UO-Topic-gumps#uo-getgumptextlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumptextlines) · [Español](ES-UO-Topic-gumps#uo-getgumptextlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumptextlines) · [日本語](JA-UO-Topic-gumps#uo-getgumptextlines) · [한국어](KO-UO-Topic-gumps#uo-getgumptextlines)

<a name="uo-getgumptextlines-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetGumpTextLines(object? arg0);
```

Devuelve textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de conmutadores gump del servidor.

<a name="uo-getgumptextlines-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="uo-getgumptextlines-valor-devuelto"></a>
### Valor devuelto

Array<string>: textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de cambio. [] - índice no válido o elementos no coincidentes. El índice de la fila comienza con 0; no es control ID.

<a name="uo-getgumptextlines-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Sólo texto; ButtonID, dimensiones y estructura no están incluidas. No imprime nada extra.
- GetGumpTextLines no abre una ventana de texto.

<a name="uo-getgumptextlines-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgumptextlines-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetGumpTextLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumptextlines-1-leer-la-primera-línea---guión-directo"></a>
#### 1. Leer la primera línea - guión directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana. ArrayLength comprueba la presencia de una línea antes de llamar a las líneas[0].

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-2-recorrer-todas-las-líneas-sin-ventana-automática---función-de-script"></a>
#### 2. Recorrer todas las líneas sin ventana automática - función de script

**Parámetros y flujo de ejecución:**

- SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo todavía genera las líneas.
- i es el índice de la matriz; Tome ID del botón/interruptor deseado de la descripción correspondiente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-3-leer-los-últimos-datos-de-la-ventana-del-servidor-abierto-clase-de-secuencia-de-comandos"></a>
#### 3. Leer los últimos datos de la ventana del servidor abierto: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El recuento se convierte al índice de la última ventana. Los datos se leen desde el servidor cargado; Las ventanas locales no se incluyen aquí.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumpscount"></a>
## UO.GetGumpsCount

[Українська](UO-Topic-gumps#uo-getgumpscount) · [Русский](RU-UO-Topic-gumps#uo-getgumpscount) · [English](EN-UO-Topic-gumps#uo-getgumpscount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpscount) · [Français](FR-UO-Topic-gumps#uo-getgumpscount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpscount) · [Español](ES-UO-Topic-gumps#uo-getgumpscount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpscount) · [日本語](JA-UO-Topic-gumps#uo-getgumpscount) · [한국어](KO-UO-Topic-gumps#uo-getgumpscount)

<a name="uo-getgumpscount-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetGumpsCount();
```

Devuelve el número de gumps activos del servidor.

<a name="uo-getgumpscount-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getgumpscount-valor-devuelto"></a>
### Valor devuelto

int >= 0: número de ventanas, no el índice de la última ventana. 0: la lista está vacía.

<a name="uo-getgumpscount-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

<a name="uo-getgumpscount-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgumpscount-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetGumpsCount();
UO.Print("GetGumpsCount: " + Convert.ToString(result));
```

<a name="uo-getgumpscount-1-buscar-windows---script-directo"></a>
#### 1. Buscar Windows - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. count=0 significa que no hay ventanas de servidor en la lista actual.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-2-lista-id---función-de-script"></a>
#### 2. Lista ID - función de script

**Parámetros y flujo de ejecución:**

- i es el índice con 0. El ID resultante identifica tipos de ventanas en lugar de posiciones en la lista.
- Si las ventanas cambian durante la caminata, es necesario volver a leer la lista; count no bloquea la interfaz.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-3-leer-el-último-elemento-de-la-lista---clase-de-script"></a>
#### 3. Leer el último elemento de la lista - clase de script

**Parámetros y flujo de ejecución:**

- count-1 es el último índice de la lista actual, no es una garantía de la ventana más nueva. La información está vacía si la ventana desapareció antes de leer.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[Українська](UO-Topic-gumps#uo-gumpautocheckbox) · [Русский](RU-UO-Topic-gumps#uo-gumpautocheckbox) · [English](EN-UO-Topic-gumps#uo-gumpautocheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautocheckbox) · [Français](FR-UO-Topic-gumps#uo-gumpautocheckbox) · [Italiano](IT-UO-Topic-gumps#uo-gumpautocheckbox) · [Español](ES-UO-Topic-gumps#uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautocheckbox) · [日本語](JA-UO-Topic-gumps#uo-gumpautocheckbox) · [한국어](KO-UO-Topic-gumps#uo-gumpautocheckbox)

<a name="uo-gumpautocheckbox-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.GumpAutoCheckBox(object? arg0, object? arg1);
```

Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.

<a name="uo-gumpautocheckbox-parámetros"></a>
### Parámetros

- `CheckBoxID` - int - exacto ID del elemento del tipo correspondiente. Esto no es un índice, ni un GumpID, ni una ventana serial; 0 es el ID habitual, sin sustitución del primer elemento.
- `Value` - int - 1 habilitar, 0 deshabilitar. Los valores numéricos distintos de cero también incluyen; Se recomiendan 0/1. Al seleccionar un botón de opción se anula la selección de los botones de opción vecinos de su grupo.

<a name="uo-gumpautocheckbox-valor-devuelto"></a>
### Valor devuelto

void: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.

<a name="uo-gumpautocheckbox-comportamiento"></a>
### Comportamiento

- Primero verifica las ventanas existentes en el orden de la interfaz actual, luego los diseños de servidor nuevos o actualizados. Se dispara una vez en la primera coincidencia de tipo y ID. Para una ventana específica, use NumGump* con un índice.
- Todos los campos pendientes se aplican antes de las respuestas automáticas de los botones. Repetición del mismo tipo y ID en un script reemplaza un valor que aún no se ha ejecutado. Límite: 1024 campos de cliente pendientes; exceder causa un error de secuencia de comandos.
- La finalización normal del procedimiento ahorra la espera. Cancelar el propietario o Terminate con su nombre elimina sus esperas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

<a name="uo-gumpautocheckbox-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gumpautocheckbox-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-1-llenado-inmediato---guión-directo"></a>
#### 1. Llenado inmediato - guión directo

**Parámetros y flujo de ejecución:**

- El primer parámetro 33 es un ejemplo ID del elemento deseado; reemplácelo con el ID real de InfoGump. El segundo es el valor a establecer. Si no hay elemento, la acción queda pendiente.

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-2-rellenar-antes-de-abrir-función-de-secuencia-de-comandos"></a>
#### 2. Rellenar antes de abrir: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 33 es ID del elemento, 100 es un ejemplo de ID de botón de confirmación, 0x40001234 es serial del objeto que abre el formulario. Reemplace los tres valores por los suyos. El campo se completará antes de la respuesta, incluso si la ventana llegó más tarde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautocheckbox-3-reemplazo-de-un-valor-pendiente-clase-de-secuencia-de-comandos"></a>
#### 3. Reemplazo de un valor pendiente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Ambas llamadas usan ID 33. Si el elemento aún no ha aparecido, se aplica el último valor. Si la ventana ya está abierta, ambos cambios se realizan inmediatamente en orden.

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
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

---

<a name="uo-gumpautoradiobutton"></a>
## UO.GumpAutoRadiobutton

[Українська](UO-Topic-gumps#uo-gumpautoradiobutton) · [Русский](RU-UO-Topic-gumps#uo-gumpautoradiobutton) · [English](EN-UO-Topic-gumps#uo-gumpautoradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautoradiobutton) · [Français](FR-UO-Topic-gumps#uo-gumpautoradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-gumpautoradiobutton) · [Español](ES-UO-Topic-gumps#uo-gumpautoradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautoradiobutton) · [日本語](JA-UO-Topic-gumps#uo-gumpautoradiobutton) · [한국어](KO-UO-Topic-gumps#uo-gumpautoradiobutton)

<a name="uo-gumpautoradiobutton-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.GumpAutoRadiobutton(object? arg0, object? arg1);
```

Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.

<a name="uo-gumpautoradiobutton-parámetros"></a>
### Parámetros

- `RadiobuttonID` - int - exacto ID del elemento del tipo correspondiente. Esto no es un índice, ni un GumpID, ni una ventana serial; 0 es el ID habitual, sin sustitución del primer elemento.
- `Value` - int - 1 habilitar, 0 deshabilitar. Los valores numéricos distintos de cero también incluyen; Se recomiendan 0/1. Al seleccionar un botón de opción se anula la selección de los botones de opción vecinos de su grupo.

<a name="uo-gumpautoradiobutton-valor-devuelto"></a>
### Valor devuelto

void: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.

<a name="uo-gumpautoradiobutton-comportamiento"></a>
### Comportamiento

- Primero verifica las ventanas existentes en el orden de la interfaz actual, luego los diseños de servidor nuevos o actualizados. Se dispara una vez en la primera coincidencia de tipo y ID. Para una ventana específica, use NumGump* con un índice.
- Todos los campos pendientes se aplican antes de las respuestas automáticas de los botones. Repetición del mismo tipo y ID en un script reemplaza un valor que aún no se ha ejecutado. Límite: 1024 campos de cliente pendientes; exceder causa un error de secuencia de comandos.
- La finalización normal del procedimiento ahorra la espera. Cancelar el propietario o Terminate con su nombre elimina sus esperas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

<a name="uo-gumpautoradiobutton-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gumpautoradiobutton-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GumpAutoRadiobutton");
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-1-llenado-inmediato---guión-directo"></a>
#### 1. Llenado inmediato - guión directo

**Parámetros y flujo de ejecución:**

- El primer parámetro 33 es un ejemplo ID del elemento deseado; reemplácelo con el ID real de InfoGump. El segundo es el valor a establecer. Si no hay elemento, la acción queda pendiente.

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-2-rellenar-antes-de-abrir-función-de-secuencia-de-comandos"></a>
#### 2. Rellenar antes de abrir: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 33 es ID del elemento, 100 es un ejemplo de ID de botón de confirmación, 0x40001234 es serial del objeto que abre el formulario. Reemplace los tres valores por los suyos. El campo se completará antes de la respuesta, incluso si la ventana llegó más tarde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautoradiobutton-3-reemplazo-de-un-valor-pendiente-clase-de-secuencia-de-comandos"></a>
#### 3. Reemplazo de un valor pendiente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Ambas llamadas usan ID 33. Si el elemento aún no ha aparecido, se aplica el último valor. Si la ventana ya está abierta, ambos cambios se realizan inmediatamente en orden.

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```

---

<a name="uo-gumpautotextentry"></a>
## UO.GumpAutoTextEntry

[Українська](UO-Topic-gumps#uo-gumpautotextentry) · [Русский](RU-UO-Topic-gumps#uo-gumpautotextentry) · [English](EN-UO-Topic-gumps#uo-gumpautotextentry) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautotextentry) · [Français](FR-UO-Topic-gumps#uo-gumpautotextentry) · [Italiano](IT-UO-Topic-gumps#uo-gumpautotextentry) · [Español](ES-UO-Topic-gumps#uo-gumpautotextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautotextentry) · [日本語](JA-UO-Topic-gumps#uo-gumpautotextentry) · [한국어](KO-UO-Topic-gumps#uo-gumpautotextentry)

<a name="uo-gumpautotextentry-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.

<a name="uo-gumpautotextentry-parámetros"></a>
### Parámetros

- `TextEntryID` - int - exacto ID del elemento del tipo correspondiente. Esto no es un índice, ni un GumpID, ni una ventana serial; 0 es el ID habitual, sin sustitución del primer elemento.
- `Value` - string: texto del campo, incluida una línea vacía para borrar. Se conservan las restricciones sobre la longitud y los caracteres permitidos del propio campo.

<a name="uo-gumpautotextentry-valor-devuelto"></a>
### Valor devuelto

void: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.

<a name="uo-gumpautotextentry-comportamiento"></a>
### Comportamiento

- Primero verifica las ventanas existentes en el orden de la interfaz actual, luego los diseños de servidor nuevos o actualizados. Se dispara una vez en la primera coincidencia de tipo y ID. Para una ventana específica, use NumGump* con un índice.
- Todos los campos pendientes se aplican antes de las respuestas automáticas de los botones. Repetición del mismo tipo y ID en un script reemplaza un valor que aún no se ha ejecutado. Límite: 1024 campos de cliente pendientes; exceder causa un error de secuencia de comandos.
- La finalización normal del procedimiento ahorra la espera. Cancelar el propietario o Terminate con su nombre elimina sus esperas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.
- El texto delimitado por un campo se puede acortar o rechazar; el elemento encontrado todavía consume una acción única. El comando no envía una respuesta de botón y no espera al servidor. Para verificar, use GetGumpInfo/NumGumpTextEntry.

<a name="uo-gumpautotextentry-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gumpautotextentry-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GumpAutoTextEntry");
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-1-llenado-inmediato---guión-directo"></a>
#### 1. Llenado inmediato - guión directo

**Parámetros y flujo de ejecución:**

- El primer parámetro 33 es un ejemplo ID del elemento deseado; reemplácelo con el ID real de InfoGump. El segundo es el valor a establecer. Si no hay elemento, la acción queda pendiente.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-2-rellenar-antes-de-abrir-función-de-secuencia-de-comandos"></a>
#### 2. Rellenar antes de abrir: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 33 es ID del elemento, 100 es un ejemplo de ID de botón de confirmación, 0x40001234 es serial del objeto que abre el formulario. Reemplace los tres valores por los suyos. El campo se completará antes de la respuesta, incluso si la ventana llegó más tarde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautotextentry-3-reemplazo-de-un-valor-pendiente-clase-de-secuencia-de-comandos"></a>
#### 3. Reemplazo de un valor pendiente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Ambas llamadas usan ID 33. Si el elemento aún no ha aparecido, se aplica el último valor. Si la ventana ya está abierta, ambos cambios se realizan inmediatamente en orden.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

---

<a name="uo-gumpexists"></a>
## UO.GumpExists

[Українська](UO-Topic-gumps#uo-gumpexists) · [Русский](RU-UO-Topic-gumps#uo-gumpexists) · [English](EN-UO-Topic-gumps#uo-gumpexists) · [Deutsch](DE-UO-Topic-gumps#uo-gumpexists) · [Français](FR-UO-Topic-gumps#uo-gumpexists) · [Italiano](IT-UO-Topic-gumps#uo-gumpexists) · [Español](ES-UO-Topic-gumps#uo-gumpexists) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpexists) · [日本語](JA-UO-Topic-gumps#uo-gumpexists) · [한국어](KO-UO-Topic-gumps#uo-gumpexists)

<a name="uo-gumpexists-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

Comprueba la presencia de un servidor gump utilizando un selector o el par exacto serial/GumpID.

<a name="uo-gumpexists-parámetros"></a>
### Parámetros

- `id`: formato de un argumento: numérico serial, GumpID o índice con 0. -1 no selecciona el último gump aquí.
- `firstId`: forma de dos argumentos: 32 numérico-bit serial, incluido el int negativo con el bit más significativo.
- `secondId` — Forma de dos argumentos: GumpID exacto de 32 bits. 0 es un número exacto, no un comodín. Solo -1 vuelve a la verificación de un argumento de firstId como serial/GumpID/index.

<a name="uo-gumpexists-valor-devuelto"></a>
### Valor devuelto

int - 1, si la ventana correspondiente existe ahora; 0 en caso contrario. No devuelve índice, serial ni número de coincidencias.

<a name="uo-gumpexists-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El cheque no selecciona una ventana y no la reserva. El par ID se comprueba en su conjunto; ID con el bit más significativo no desactiva el filtro.

<a name="uo-gumpexists-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gumpexists-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GumpExists(0x87654321);
UO.Print("GumpExists: " + Convert.ToString(result));
```

<a name="uo-gumpexists-1-comprobación-conocida-id---guión-directo"></a>
#### 1. Comprobación conocida ID - guión directo

**Parámetros y flujo de ejecución:**

- 0x87654321: el GumpID o serial deseado. Un argumento no distingue entre estos espacios ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

<a name="uo-gumpexists-2-verificar-par-exacto---función-de-script"></a>
#### 2. Verificar par exacto - función de script

**Parámetros y flujo de ejecución:**

- El primer número es serial, el segundo es GumpID. Ambos son negativos en el int con signo, pero la comparación conserva todos los bits 32.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpexists-3-verificar-identificadores-guardados-clase-de-secuencia-de-comandos"></a>
#### 3. Verificar identificadores guardados: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- info[0]/info[1] pertenecen a la misma imagen. existe=1 significa que el par existe ahora; una ventana reabierta con el mismo par no es diferente de la anterior.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gumpobject"></a>
## UO.GumpObject

[Українська](UO-Topic-gumps#uo-gumpobject) · [Русский](RU-UO-Topic-gumps#uo-gumpobject) · [English](EN-UO-Topic-gumps#uo-gumpobject) · [Deutsch](DE-UO-Topic-gumps#uo-gumpobject) · [Français](FR-UO-Topic-gumps#uo-gumpobject) · [Italiano](IT-UO-Topic-gumps#uo-gumpobject) · [Español](ES-UO-Topic-gumps#uo-gumpobject) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpobject) · [日本語](JA-UO-Topic-gumps#uo-gumpobject) · [한국어](KO-UO-Topic-gumps#uo-gumpobject)

<a name="uo-gumpobject-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.GumpObject(object? arg0);
```

Selecciona un servidor existente para llamadas posteriores.

<a name="uo-gumpobject-parámetros"></a>
### Parámetros

- `id` - int: Coincide con LocalSerial o ServerSerial primero, luego indexa cero en la lista actual de gumps. Estos no son botones ID.
- `gumpId` - int: Coincide con LocalSerial o ServerSerial primero, luego indexa cero en la lista actual de gumps. Estos no son botones ID.

<a name="uo-gumpobject-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-gumpobject-comportamiento"></a>
### Comportamiento

- Puente.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.
- Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para seleccionar estable, use el serial/id actual.

<a name="uo-gumpobject-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gumpobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GumpObject");
UO.GumpObject(0);
```

<a name="uo-gumpobject-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Selecciona un servidor existente para llamadas posteriores.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para seleccionar estable, use el serial/id actual.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isgump"></a>
## UO.IsGump

[Українська](UO-Topic-gumps#uo-isgump) · [Русский](RU-UO-Topic-gumps#uo-isgump) · [English](EN-UO-Topic-gumps#uo-isgump) · [Deutsch](DE-UO-Topic-gumps#uo-isgump) · [Français](FR-UO-Topic-gumps#uo-isgump) · [Italiano](IT-UO-Topic-gumps#uo-isgump) · [Español](ES-UO-Topic-gumps#uo-isgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgump) · [日本語](JA-UO-Topic-gumps#uo-isgump) · [한국어](KO-UO-Topic-gumps#uo-isgump)

<a name="uo-isgump-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsGump();
```

Comprueba si hay al menos un servidor activo.

<a name="uo-isgump-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-isgump-valor-devuelto"></a>
### Valor devuelto

int — 1, si la lista no está vacía; 0 si está vacío. Esta es una señal de disponibilidad, no del número de ventanas.

<a name="uo-isgump-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

<a name="uo-isgump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-isgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsGump();
UO.Print("IsGump: " + Convert.ToString(result));
```

<a name="uo-isgump-1-lectura-condicional-guión-directo"></a>
#### 1. Lectura condicional: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. GetGumpInfo(0) lee el primer elemento y puede devolver una matriz vacía si la ventana ya se ha cerrado.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgump-2-distinguir-entre-cantidad-y-presencia---función-de-script"></a>
#### 2. Distinguir entre cantidad y presencia - función de script

**Parámetros y flujo de ejecución:**

- Con tres ventanas estables presentes=1, cuenta=3.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

<a name="uo-isgump-3-espera-limitada-clase-de-secuencia-de-comandos"></a>
#### 3. Espera limitada: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- No espere más de aproximadamente 3000 ms, verifique cada 50 ms. El regalo final muestra el estado después de la espera.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

---

<a name="uo-isgumpcanbeclosed"></a>
## UO.IsGumpCanBeClosed

[Українська](UO-Topic-gumps#uo-isgumpcanbeclosed) · [Русский](RU-UO-Topic-gumps#uo-isgumpcanbeclosed) · [English](EN-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Deutsch](DE-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Français](FR-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Italiano](IT-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Español](ES-UO-Topic-gumps#uo-isgumpcanbeclosed) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgumpcanbeclosed) · [日本語](JA-UO-Topic-gumps#uo-isgumpcanbeclosed) · [한국어](KO-UO-Topic-gumps#uo-isgumpcanbeclosed)

<a name="uo-isgumpcanbeclosed-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsGumpCanBeClosed(object? arg0);
```

Comprueba si se permite el cierre local del servidor gump con el botón derecho del ratón.

<a name="uo-isgumpcanbeclosed-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="uo-isgumpcanbeclosed-valor-devuelto"></a>
### Valor devuelto

int — 1, si la ventana existe y CanCloseWithRightClick está habilitado; en caso contrario 0. Esto no es el resultado del cierre o de la presencia de un botón Cancelar.

<a name="uo-isgumpcanbeclosed-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- NoClose prohíbe CloseSimpleGump; la capacidad de enviar ButtonID al servidor es una acción separada.

<a name="uo-isgumpcanbeclosed-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-isgumpcanbeclosed-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsGumpCanBeClosed(0);
UO.Print("IsGumpCanBeClosed: " + Convert.ToString(result));
```

<a name="uo-isgumpcanbeclosed-1-cierre-condicional---guión-directo"></a>
#### 1. Cierre condicional - guión directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana. La verificación y el cierre son desafíos diferentes; el índice puede cambiar entre ellos.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-2-mostrar-cerrar-desactivar---función-de-secuencia-de-comandos"></a>
#### 2. Mostrar Cerrar Desactivar - Función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- closeable=0 en una ventana existente significa que la ventana no se puede cerrar, no la ausencia de la ventana.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-3-índice-no-válido-clase-de-script"></a>
#### 3. Índice no válido: clase de script

**Parámetros y flujo de ejecución:**

- -1 no es válido para este comando de índice y da 0; Esta no es la última selección de ventana.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```

---

<a name="uo-lastgump"></a>
## UO.LastGump

[Українська](UO-Topic-gumps#uo-lastgump) · [Русский](RU-UO-Topic-gumps#uo-lastgump) · [English](EN-UO-Topic-gumps#uo-lastgump) · [Deutsch](DE-UO-Topic-gumps#uo-lastgump) · [Français](FR-UO-Topic-gumps#uo-lastgump) · [Italiano](IT-UO-Topic-gumps#uo-lastgump) · [Español](ES-UO-Topic-gumps#uo-lastgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-lastgump) · [日本語](JA-UO-Topic-gumps#uo-lastgump) · [한국어](KO-UO-Topic-gumps#uo-lastgump)

<a name="uo-lastgump-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.LastGump(object? arg0);
dynamic UO.LastGump(object? arg0, object? arg1);
```

Lee un campo del servidor seleccionado. Utiliza la ventana seleccionada por este script o el último elemento de la lista actual.

<a name="uo-lastgump-parámetros"></a>
### Parámetros

- `identifier` - string no distingue entre mayúsculas y minúsculas. Todos los valores admitidos y tipos de resultados se enumeran en la sección Devoluciones. El nombre desconocido devuelve una cadena vacía.
- `key` - Opcional int, predeterminado - 1. Índice con 0 para botón/texto/object/comando; este no es el control ID. Un índice negativo y fuera de límites dan como resultado 0 para el botón o una cadena vacía para los campos de texto. Otros identificadores no utilizan clave.

<a name="uo-lastgump-valor-devuelto"></a>
### Valor devuelto

El tipo de resultado depende del identificador. int: buttonlen — número de botones normales; botón — ID de botón por clave de índice; textlen — número de elementos de texto disponibles; injid — índice de la ventana actual; respondió — 0 (el historial de respuestas no se almacena); inclient: 1 para una ventana activa encontrada, 0 si está ausente; objectcount: número de controles activos, incluidos los anidados. string: serial y gumpid - cadenas hexadecimales 0xXXXXXXX; texto: texto del elemento en la clave de índice; object — nombre del tipo de control; comando: descripción del control (tipo, página, ID, coordenadas, dimensiones y campos admitidos). Si no hay ventana, los identificadores numéricos dan 0, los identificadores de cadena dan una cadena vacía. injid=0 también es un primer índice válido: 0 por sí solo no prueba la ausencia de una ventana. Esto no es Array o Pascal TGumpInfo.

<a name="uo-lastgump-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- SelectGump/InfoGump especifica la ventana seleccionada solo en el tiempo de ejecución actual. Si la ventana seleccionada está cerrada, se utiliza el último elemento de la lista actual, que no es necesariamente el elemento más reciente en el tiempo.
- textlen/text se refieren a los controles de texto disponibles, no al grupo de cadenas original del paquete del servidor. object/command se refiere a todo el árbol de controles en vivo. Los índices de diferentes listas no se pueden mezclar.
- Cada llamada lee el estado actual por separado. Para serial, GumpID y listas coincidentes, utilice GetGumpInfo.

<a name="uo-lastgump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-lastgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastgump-1-leer-id-de-la-ventana-seleccionada---script-directo"></a>
#### 1. Leer ID de la ventana seleccionada - script directo

**Parámetros y flujo de ejecución:**

- gumpid y serial devuelven cadenas ya formateadas en hexadecimal; no se necesita maleficio adicional. Las líneas vacías significan que no hay ventana al leer.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-lastgump-2-enumerar-id-de-botón-función-de-secuencia-de-comandos"></a>
#### 2. Enumerar ID de botón: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- buttonlen — número de botones; i es el índice de la fila desde 0 hasta contar-1. Botón - ID para respuesta, no gráficos ni índice. Al cambiar de ventana, vuelva a leer la lista.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastgump-3-leer-texto-después-de-la-selección---clase-de-script"></a>
#### 3. Leer texto después de la selección - clase de script

**Parámetros y flujo de ejecución:**

- 0x12345678 es un ejemplo de GumpID/serial, reemplace ID con la forma deseada. texto con clave=0 lee el primer control de texto disponible; esta es una lista diferente al botón.
- SelectGump informa la ausencia de la ventana especificada, pero no bloquea la lectura posterior: verifique el gumpid devuelto por separado si es necesario.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumpbutton"></a>
## UO.NumGumpButton

[Українська](UO-Topic-gumps#uo-numgumpbutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpbutton) · [English](EN-UO-Topic-gumps#uo-numgumpbutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpbutton) · [Français](FR-UO-Topic-gumps#uo-numgumpbutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpbutton) · [Español](ES-UO-Topic-gumps#uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpbutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpbutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpbutton)

<a name="uo-numgumpbutton-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.NumGumpButton(object? arg0, object? arg1);
```

Activa un botón de gump del servidor existente según el índice estricto de la ventana y el ID del botón exacto.

<a name="uo-numgumpbutton-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.
- `Value` - int - ID de botón de la descripción de un botón normal. Ni el número de línea, ni el botón graphic, ni el GumpID.

<a name="uo-numgumpbutton-valor-devuelto"></a>
### Valor devuelto

int (bool) - 1, si se encuentran la ventana y el botón y se realiza la acción local; 0 si no hay ventana/botón. Al cambiar la página también se devuelve 1. Esto no es una confirmación del procesamiento del servidor.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-numgumpbutton-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El botón SwitchPage cambia la página localmente. El botón Activar provoca una respuesta de encogimiento; la ventana normalmente se cierra. A diferencia de SendGumpSelect, este comando requiere un ID de botón existente en el árbol de control.

<a name="uo-numgumpbutton-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-numgumpbutton-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="uo-numgumpbutton-1-presione-un-botón-conocido-guión-directo"></a>
#### 1. Presione un botón conocido: guión directo

**Parámetros y flujo de ejecución:**

- 0 es el índice de la ventana, 77 es un ID de botón de ejemplo del inspector. Tu formulario necesita su ID real.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-2-verifique-primero-el-tipo-de-ventana-función-de-secuencia-de-comandos"></a>
#### 2. Verifique primero el tipo de ventana: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 0x12345678 es el GumpID esperado, 100 es el ButtonID. Estos dos números pertenecen a espacios diferentes ID.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-3-cambiar-casilla-de-verificación-antes-del-botón---clase-de-script"></a>
#### 3. Cambiar casilla de verificación antes del botón - Clase de script

**Parámetros y flujo de ejecución:**

- 33 - casilla de verificación ID, 1 - habilitar, botón 100 - ID. El estado de la casilla de verificación se incluirá en la respuesta solo para el botón Activar.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumpcheckbox"></a>
## UO.NumGumpCheckBox

[Українська](UO-Topic-gumps#uo-numgumpcheckbox) · [Русский](RU-UO-Topic-gumps#uo-numgumpcheckbox) · [English](EN-UO-Topic-gumps#uo-numgumpcheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpcheckbox) · [Français](FR-UO-Topic-gumps#uo-numgumpcheckbox) · [Italiano](IT-UO-Topic-gumps#uo-numgumpcheckbox) · [Español](ES-UO-Topic-gumps#uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpcheckbox) · [日本語](JA-UO-Topic-gumps#uo-numgumpcheckbox) · [한국어](KO-UO-Topic-gumps#uo-numgumpcheckbox)

<a name="uo-numgumpcheckbox-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.NumGumpCheckBox(object? arg0, object? arg1, object? arg2);
```

Establece el estado de la bandera en el servidor por índice.

<a name="uo-numgumpcheckbox-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.
- `CBID` - int - el elemento ID exacto de la descripción de gump. Este no es el número de serie del elemento; el ID que falta no se reemplaza con un índice.
- `Value` - int - 1 habilitar/seleccionar, 0 deshabilitar. También se reconocen los valores numéricos distintos de cero, true y marcados. Se recomiendan 0 y 1.

<a name="uo-numgumpcheckbox-valor-devuelto"></a>
### Valor devuelto

int (bool) — 1, si se encuentra el elemento requerido y su valor final coincide con el especificado; 0 si el índice no es válido, falta el tipo ID/elemento, o si el campo no ha tomado un valor exacto. Restablecer un valor ya establecido también es exitoso.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-numgumpcheckbox-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Cambia el estado local. Los campos y los botones de opción marcados se envían seguidos de la respuesta del botón.
- Al seleccionar un botón de opción se anula la selección del botón de opción adyacente del mismo grupo; Las casillas de verificación habituales son independientes.

<a name="uo-numgumpcheckbox-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-numgumpcheckbox-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="uo-numgumpcheckbox-1-establezca-el-valor-y-verifique-el-resultado-script-directo"></a>
#### 1. Establezca el valor y verifique el resultado: script directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana; 33 — exacto CBID; 1 - nuevo valor. Reemplace 33 con ID de su gump.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpcheckbox-2-borrar-valor-función-de-secuencia-de-comandos"></a>
#### 2. Borrar valor: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 0 borra el campo o lo desmarca. Se devuelve el éxito del cambio, no el nuevo valor del campo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpcheckbox-3-completar-antes-de-responder-clase-de-secuencia-de-comandos"></a>
#### 3. Completar antes de responder: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 100: ejemplo de confirmación de ButtonID del servidor; es necesario reemplazar ID de su ventana. 0 a SendGumpSelect(0,100) es el índice de la ventana.
- La respuesta puede cerrar el gump y cambiar los índices. enviado significa envío local, resultado de una operación no confirmada por el servidor.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[Українська](UO-Topic-gumps#uo-numgumpradiobutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpradiobutton) · [English](EN-UO-Topic-gumps#uo-numgumpradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpradiobutton) · [Français](FR-UO-Topic-gumps#uo-numgumpradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpradiobutton) · [Español](ES-UO-Topic-gumps#uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpradiobutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpradiobutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpradiobutton)

<a name="uo-numgumpradiobutton-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.NumGumpRadiobutton(object? arg0, object? arg1, object? arg2);
```

Establece el estado de un botón de opción en un servidor agrupado por índice.

<a name="uo-numgumpradiobutton-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.
- `RadiobuttonID` - int - el elemento ID exacto de la descripción de gump. Este no es el número de serie del elemento; el ID que falta no se reemplaza con un índice.
- `Value` - int - 1 habilitar/seleccionar, 0 deshabilitar. También se reconocen los valores numéricos distintos de cero, true y marcados. Se recomiendan 0 y 1.

<a name="uo-numgumpradiobutton-valor-devuelto"></a>
### Valor devuelto

int (bool) — 1, si se encuentra el elemento requerido y su valor final coincide con el especificado; 0 si el índice no es válido, falta el tipo ID/elemento, o si el campo no ha tomado un valor exacto. Restablecer un valor ya establecido también es exitoso.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-numgumpradiobutton-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Cambia el estado local. Los campos y los botones de opción marcados se envían seguidos de la respuesta del botón.
- Al seleccionar un botón de opción se anula la selección del botón de opción adyacente del mismo grupo; Las casillas de verificación habituales son independientes.

<a name="uo-numgumpradiobutton-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-numgumpradiobutton-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="uo-numgumpradiobutton-1-establezca-el-valor-y-verifique-el-resultado-script-directo"></a>
#### 1. Establezca el valor y verifique el resultado: script directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana; 33 — ID exacto del botón de radio; 1 - nuevo valor. Reemplace 33 con ID de su gump.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpradiobutton-2-borrar-valor-función-de-secuencia-de-comandos"></a>
#### 2. Borrar valor: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 0 borra el campo o lo desmarca. Se devuelve el éxito del cambio, no el nuevo valor del campo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpradiobutton-3-completar-antes-de-responder-clase-de-secuencia-de-comandos"></a>
#### 3. Completar antes de responder: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 100: ejemplo de confirmación de ButtonID del servidor; es necesario reemplazar ID de su ventana. 0 a SendGumpSelect(0,100) es el índice de la ventana.
- La respuesta puede cerrar el gump y cambiar los índices. enviado significa envío local, resultado de una operación no confirmada por el servidor.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumptextentry"></a>
## UO.NumGumpTextEntry

[Українська](UO-Topic-gumps#uo-numgumptextentry) · [Русский](RU-UO-Topic-gumps#uo-numgumptextentry) · [English](EN-UO-Topic-gumps#uo-numgumptextentry) · [Deutsch](DE-UO-Topic-gumps#uo-numgumptextentry) · [Français](FR-UO-Topic-gumps#uo-numgumptextentry) · [Italiano](IT-UO-Topic-gumps#uo-numgumptextentry) · [Español](ES-UO-Topic-gumps#uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumptextentry) · [日本語](JA-UO-Topic-gumps#uo-numgumptextentry) · [한국어](KO-UO-Topic-gumps#uo-numgumptextentry)

<a name="uo-numgumptextentry-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.NumGumpTextEntry(object? arg0, object? arg1, object? arg2);
```

Establece el texto del campo de entrada en el servidor agrupado por índice.

<a name="uo-numgumptextentry-parámetros"></a>
### Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.
- `TextEntryID` - int - el elemento ID exacto de la descripción de gump. Este no es el número de serie del elemento; el ID que falta no se reemplaza con un índice.
- `Value` - string - texto nuevo. Una cadena vacía borra el campo; Se conservan las restricciones de longitud/caracteres en el campo en sí.

<a name="uo-numgumptextentry-valor-devuelto"></a>
### Valor devuelto

int (bool) — 1, si se encuentra el elemento requerido y su valor final coincide con el especificado; 0 si el índice no es válido, falta el tipo ID/elemento, o si el campo no ha tomado un valor exacto. Restablecer un valor ya establecido también es exitoso.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-numgumptextentry-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Cambia el estado local. Los campos y los botones de opción marcados se envían seguidos de la respuesta del botón.
- Al seleccionar un botón de opción se anula la selección del botón de opción adyacente del mismo grupo; Las casillas de verificación habituales son independientes.

<a name="uo-numgumptextentry-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-numgumptextentry-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="uo-numgumptextentry-1-establezca-el-valor-y-verifique-el-resultado-script-directo"></a>
#### 1. Establezca el valor y verifique el resultado: script directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana; 33 — exacto TextEntryID; '500' es el nuevo valor. Reemplace 33 con ID de su gump.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumptextentry-2-borrar-valor-función-de-secuencia-de-comandos"></a>
#### 2. Borrar valor: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- '' borra el campo o lo desmarca. Se devuelve el éxito del cambio, no el nuevo valor del campo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumptextentry-3-completar-antes-de-responder-clase-de-secuencia-de-comandos"></a>
#### 3. Completar antes de responder: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 100: ejemplo de confirmación de ButtonID del servidor; es necesario reemplazar ID de su ventana. 0 a SendGumpSelect(0,100) es el índice de la ventana.
- La respuesta puede cerrar el gump y cambiar los índices. enviado significa envío local, resultado de una operación no confirmada por el servidor.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-selectgump"></a>
## UO.SelectGump

[Українська](UO-Topic-gumps#uo-selectgump) · [Русский](RU-UO-Topic-gumps#uo-selectgump) · [English](EN-UO-Topic-gumps#uo-selectgump) · [Deutsch](DE-UO-Topic-gumps#uo-selectgump) · [Français](FR-UO-Topic-gumps#uo-selectgump) · [Italiano](IT-UO-Topic-gumps#uo-selectgump) · [Español](ES-UO-Topic-gumps#uo-selectgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-selectgump) · [日本語](JA-UO-Topic-gumps#uo-selectgump) · [한국어](KO-UO-Topic-gumps#uo-selectgump)

<a name="uo-selectgump-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SelectGump(object? arg0);
```

Selecciona un servidor existente para llamadas posteriores.

<a name="uo-selectgump-parámetros"></a>
### Parámetros

- `id` - int: Coincide con LocalSerial o ServerSerial primero, luego indexa cero en la lista actual de gumps. Estos no son botones ID.
- `gumpId` - int: Coincide con LocalSerial o ServerSerial primero, luego indexa cero en la lista actual de gumps. Estos no son botones ID.

<a name="uo-selectgump-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-selectgump-comportamiento"></a>
### Comportamiento

- Puente.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.
- Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para seleccionar estable, use el serial/id actual.

<a name="uo-selectgump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-selectgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SelectGump");
UO.SelectGump(0);
```

<a name="uo-selectgump-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Selecciona un servidor existente para llamadas posteriores.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para seleccionar estable, use el serial/id actual.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-sendgumpselect"></a>
## UO.SendGumpSelect

[Українська](UO-Topic-gumps#uo-sendgumpselect) · [Русский](RU-UO-Topic-gumps#uo-sendgumpselect) · [English](EN-UO-Topic-gumps#uo-sendgumpselect) · [Deutsch](DE-UO-Topic-gumps#uo-sendgumpselect) · [Français](FR-UO-Topic-gumps#uo-sendgumpselect) · [Italiano](IT-UO-Topic-gumps#uo-sendgumpselect) · [Español](ES-UO-Topic-gumps#uo-sendgumpselect) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-sendgumpselect) · [日本語](JA-UO-Topic-gumps#uo-sendgumpselect) · [한국어](KO-UO-Topic-gumps#uo-sendgumpselect)

<a name="uo-sendgumpselect-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.SendGumpSelect(object? arg0);
int UO.SendGumpSelect(object? arg0, object? arg1);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2, object? arg3);
```

Envía el ID del botón para el servidor seleccionado.

<a name="uo-sendgumpselect-parámetros"></a>
### Parámetros

- `triggerId` - cadena int o numérica - ID del botón del servidor. 0 normalmente significa cerrar/fallar, pero la acción exacta la determina el servidor. No se requiere un ID de botón visible en el árbol.
- `gumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar. Se utiliza únicamente en forma de dos argumentos (gumpIndex, triggerId).
- `serial`: en las formas de argumento 3/4, el bit numérico 32 serial. 0 o -1 desactiva el filtro serial; los números restantes, incluidos los negativos con el bit más significativo, se comparan exactamente.
- `gumpId`: en las formas de argumento 3/4, el GumpID numérico de 32 bits. 0 o -1 desactiva el filtro GumpID. Se permiten cadenas hexagonales; Los nombres AddObject no están permitidos aquí.
- `timeout`: cuarto argumento opcional, int milisegundos para esperar un par ID coincidente. Por defecto, 0 es un intento inmediato; el negativo se limita a 0. Vuelva a comprobar el intervalo 20 ms.

<a name="uo-sendgumpselect-valor-devuelto"></a>
### Valor devuelto

int — 1, si se encuentra un servidor activo y se llama a la respuesta; 0 si no se encuentra la ventana antes de que expire el tiempo de espera. No devuelve el ID seleccionado y no espera a que el servidor confirme el resultado.

<a name="uo-sendgumpselect-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Un argumento selecciona el gump previamente seleccionado por este script; si está cerrado/no seleccionado, el último elemento de la lista actual. Dos argumentos especifican un índice estricto. Tres/cuatro: un par de ID con filtros.
- La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda la respuesta directa del servidor con el cambio de página: el botón SwitchPage requiere NumGumpButton.

<a name="uo-sendgumpselect-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-sendgumpselect-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.SendGumpSelect(100);
UO.Print("SendGumpSelect: " + Convert.ToString(result));
```

<a name="uo-sendgumpselect-1-responder-a-la-ventana-seleccionada---script-directo"></a>
#### 1. Responder a la ventana seleccionada - script directo

**Parámetros y flujo de ejecución:**

- SelectGump selecciona tipo/serial 0x12345678 o reporta ausencia; 100 - ID de botón.
- Si ya no hay una ventana seleccionada, el formulario de un argumento utiliza la última ventana disponible. Para una identidad estricta, utilice un formulario con dos ID.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

<a name="uo-sendgumpselect-2-responder-al-primer-elemento-de-la-lista-función-de-script"></a>
#### 2. Responder al primer elemento de la lista: función de script

**Parámetros y flujo de ejecución:**

- 0 — índice, 100 — ID de botón. Esto no es serial=0 ni GumpID=100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sendgumpselect-3-responder-específicamente-a-la-ventana-desde-la-instantánea---clase-de-script"></a>
#### 3. Responder específicamente a la ventana desde la instantánea - clase de script

**Parámetros y flujo de ejecución:**

- información[0] - serial, información[1] - GumpID, 100 - BotónID. Cambiar el índice no redirigirá la respuesta a un tipo/propietario diferente.
- Los valores Serial/GumpID 0/-1 son filtros sin restricciones; los pares idénticos no distinguen las instancias reabiertas.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-sendgumpselect-4-espere-un-tipo-específico-guión-directo"></a>
#### 4. Espere un tipo específico: guión directo

**Parámetros y flujo de ejecución:**

- 0 desactiva el filtro serial; 0x87654321 — exacto ID con el bit más significativo; 100 — botón; 2000 — espera máxima en ms. No se utiliza como comodín incondicional.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```

---

<a name="uo-setgump"></a>
## UO.SetGump

[Українська](UO-Topic-gumps#uo-setgump) · [Русский](RU-UO-Topic-gumps#uo-setgump) · [English](EN-UO-Topic-gumps#uo-setgump) · [Deutsch](DE-UO-Topic-gumps#uo-setgump) · [Français](FR-UO-Topic-gumps#uo-setgump) · [Italiano](IT-UO-Topic-gumps#uo-setgump) · [Español](ES-UO-Topic-gumps#uo-setgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-setgump) · [日本語](JA-UO-Topic-gumps#uo-setgump) · [한국어](KO-UO-Topic-gumps#uo-setgump)

<a name="uo-setgump-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

Cambia el campo de un servidor existente.

<a name="uo-setgump-parámetros"></a>
### Parámetros

- `gumpId`: solo formato de cuatro argumentos: serial/id o índice de gump cero. El formulario con tres usos -1 - el último gump seleccionado/.
- `identifier` — Cadena "casilla de verificación", "radio" o "entrada de texto", las mayúsculas y minúsculas no son importantes. Un nombre no admitido no cambia el campo.
- `key` - int: primer elemento LocalSerial/ID, luego índice cero entre elementos del tipo especificado. Ningún elemento: mensaje de error.
- `stateValue` — Para casilla de verificación/radio: "marcado", "true" no distingue entre mayúsculas y minúsculas o se reconoce distinto de cero int incluye; el otro se apaga. Para entrada de texto: todo el texto hasta ToString.

<a name="uo-setgump-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-setgump-comportamiento"></a>
### Comportamiento

- SetGumpValue llama a TrySetGumpValue; con 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra un gancho esperando una nueva ventana.
- Cambiar la casilla de verificación/entrada de texto no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

<a name="uo-setgump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-setgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetGump");
UO.SetGump("checkbox", 0, 1);
```

<a name="uo-setgump-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia el campo de un servidor existente.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- SetGumpValue llama a TrySetGumpValue; con 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra un gancho esperando una nueva ventana.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Cambiar la casilla de verificación/entrada de texto no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waitgump"></a>
## UO.WaitGump

[Українська](UO-Topic-gumps#uo-waitgump) · [Русский](RU-UO-Topic-gumps#uo-waitgump) · [English](EN-UO-Topic-gumps#uo-waitgump) · [Deutsch](DE-UO-Topic-gumps#uo-waitgump) · [Français](FR-UO-Topic-gumps#uo-waitgump) · [Italiano](IT-UO-Topic-gumps#uo-waitgump) · [Español](ES-UO-Topic-gumps#uo-waitgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgump) · [日本語](JA-UO-Topic-gumps#uo-waitgump) · [한국어](KO-UO-Topic-gumps#uo-waitgump)

<a name="uo-waitgump-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Registra una secuencia de respuestas únicas a los botones. El script continúa ejecutándose inmediatamente; la ausencia de una ventana no provoca un retraso de 30 segundos.

<a name="uo-waitgump-parámetros"></a>
### Parámetros

- `triggerId` - int ID de botón o numérico string. Una línea puede contener una secuencia hasta | o una coma. Los formularios con argumentos 2..16 toman una secuencia; también permiten matrices y secuencias anidadas. Todos los ID se clasifican antes del registro. Una secuencia vacía, más de 256 de botones de cliente pendientes o un anidamiento de más de 32 niveles provocarán un error sin registro parcial.
- `Value` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger1` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger2` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger3` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger4` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger5` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger6` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger7` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger8` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger9` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger10` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger11` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger12` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger13` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger14` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger15` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger16` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.

<a name="uo-waitgump-valor-devuelto"></a>
### Valor devuelto

void: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.

<a name="uo-waitgump-comportamiento"></a>
### Comportamiento

- Busca un botón Activar real con el ID de botón deseado; Se omiten los botones para cambiar de página y ventana sin el botón requerido. El ID posterior no pasa por alto el primero en espera. Para una entrega de marcado, no más de una respuesta en una ventana. El marcado actualizado puede utilizar el mismo objeto de ventana.
- El siguiente WaitGump del mismo script completa su secuencia pendiente. La búsqueda no se limita a GumpID: utilice NumGumpButton o SendGumpSelect para una selección precisa. ButtonID=0 solo funcionará si existe un botón Activar con ID 0; Este no es un cierre universal.
- La finalización normal del procedimiento ahorra la espera. Cancelar el propietario o Terminate con su nombre elimina sus esperas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

<a name="uo-waitgump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waitgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitGump");
UO.WaitGump(100);
```

<a name="uo-waitgump-1-una-respuesta-guión-directo"></a>
#### 1. Una respuesta: guión directo

**Parámetros y flujo de ejecución:**

- 100: ID del botón de la respuesta. WaitGump lo registra antes que UseObject; Una mayor ejecución no significa que el servidor ya haya aceptado la respuesta.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

<a name="uo-waitgump-2-múltiples-pasos-función-de-secuencia-de-comandos"></a>
#### 2. Múltiples pasos: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 7, 22 y 1 son los ID de botón de las formas secuenciales. Estos ID se verifican en orden. El número de argumentos no especifica el retraso; la llamada registra toda la secuencia.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-waitgump-3-cancelar-expectativas---clase-de-guión"></a>
#### 3. Cancelar expectativas - Clase de guión

**Parámetros y flujo de ejecución:**

- La línea 7|22|1 especifica la misma secuencia. TerminateAll luego borra todos los gumps pendientes y detiene todos los procedimientos; Esta es una acción global.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```

---

<a name="uo-waitgumpcheck"></a>
## UO.WaitGumpCheck

[Українська](UO-Topic-gumps#uo-waitgumpcheck) · [Русский](RU-UO-Topic-gumps#uo-waitgumpcheck) · [English](EN-UO-Topic-gumps#uo-waitgumpcheck) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpcheck) · [Français](FR-UO-Topic-gumps#uo-waitgumpcheck) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpcheck) · [Español](ES-UO-Topic-gumps#uo-waitgumpcheck) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpcheck) · [日本語](JA-UO-Topic-gumps#uo-waitgumpcheck) · [한국어](KO-UO-Topic-gumps#uo-waitgumpcheck)

<a name="uo-waitgumpcheck-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitGumpCheck(object? arg0, object? arg1);
void UO.WaitGumpCheck(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpCheck(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Cambia hasta tres campos de casilla de verificación del gump actual.

<a name="uo-waitgumpcheck-parámetros"></a>
### Parámetros

- `index` - elemento int ID o índice cero, como SetGump. Los argumentos vienen en pares: selector, valor.
- `index2` - elemento int ID o índice cero, como SetGump. Los argumentos vienen en pares: selector, valor.
- `index3` - elemento int ID o índice cero, como SetGump. Los argumentos vienen en pares: selector, valor.
- `state`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `text`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `state2`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `text2`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `state3`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `text3`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.

<a name="uo-waitgumpcheck-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-waitgumpcheck-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1, "casilla de verificación", selector, valor) para cada uno. Todos los formularios registrados son argumentos 2, 4 o 6.
- El nombre UO.Wait no significa esperar: no hay bloqueo ni cola para futuros intentos. Si falta el campo, se muestra un error. La respuesta del botón no se envía.

<a name="uo-waitgumpcheck-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waitgumpcheck-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitGumpCheck");
UO.WaitGumpCheck(0, 1);
```

<a name="uo-waitgumpcheck-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia hasta tres campos de casilla de verificación del gump actual.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1, "casilla de verificación", selector, valor) para cada uno. Todos los formularios registrados son argumentos 2, 4 o 6.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El nombre UO.Wait no significa esperar: no hay bloqueo ni cola para futuros intentos. Si falta el campo, se muestra un error. La respuesta del botón no se envía.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waitgumpentry"></a>
## UO.WaitGumpEntry

[Українська](UO-Topic-gumps#uo-waitgumpentry) · [Русский](RU-UO-Topic-gumps#uo-waitgumpentry) · [English](EN-UO-Topic-gumps#uo-waitgumpentry) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpentry) · [Français](FR-UO-Topic-gumps#uo-waitgumpentry) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpentry) · [Español](ES-UO-Topic-gumps#uo-waitgumpentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpentry) · [日本語](JA-UO-Topic-gumps#uo-waitgumpentry) · [한국어](KO-UO-Topic-gumps#uo-waitgumpentry)

<a name="uo-waitgumpentry-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitGumpEntry(object? arg0, object? arg1);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Cambia hasta tres campos de entrada de texto del gump actual.

<a name="uo-waitgumpentry-parámetros"></a>
### Parámetros

- `index` - elemento int ID o índice cero, como SetGump. Los argumentos vienen en pares: selector, valor.
- `index2` - elemento int ID o índice cero, como SetGump. Los argumentos vienen en pares: selector, valor.
- `index3` - elemento int ID o índice cero, como SetGump. Los argumentos vienen en pares: selector, valor.
- `state`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `text`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `state2`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `text2`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `state3`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.
- `text3`: valor de campo hasta ToString. La casilla de verificación incluye "marcado"/"true"/número distinto de cero; textentry acepta texto.

<a name="uo-waitgumpentry-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-waitgumpentry-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1, "textentry", selector, value) para cada uno. Todos los formularios registrados son argumentos 2, 4 o 6.
- El nombre UO.Wait no significa esperar: no hay bloqueo ni cola para futuros intentos. Si falta el campo, se muestra un error. La respuesta del botón no se envía.

<a name="uo-waitgumpentry-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waitgumpentry-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitGumpEntry");
UO.WaitGumpEntry(0, "Example");
```

<a name="uo-waitgumpentry-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia hasta tres campos de entrada de texto del gump actual.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1, "textentry", selector, value) para cada uno. Todos los formularios registrados son argumentos 2, 4 o 6.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El nombre UO.Wait no significa esperar: no hay bloqueo ni cola para futuros intentos. Si falta el campo, se muestra un error. La respuesta del botón no se envía.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
