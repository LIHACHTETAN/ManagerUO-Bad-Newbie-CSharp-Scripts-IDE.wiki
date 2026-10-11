[Українська](UO-Topic-mouse-keyboard) · [Русский](RU-UO-Topic-mouse-keyboard) · [English](EN-UO-Topic-mouse-keyboard) · [Deutsch](DE-UO-Topic-mouse-keyboard) · [Français](FR-UO-Topic-mouse-keyboard) · [Italiano](IT-UO-Topic-mouse-keyboard) · [Español](ES-UO-Topic-mouse-keyboard) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard) · [日本語](JA-UO-Topic-mouse-keyboard) · [한국어](KO-UO-Topic-mouse-keyboard)

# Ratón y teclado

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Entrada de ratón y teclado. Las coordenadas de la pantalla, las celdas del mundo y las coordenadas dentro de un gump tienen significados diferentes.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Click | [UO.Click](ES-UO-Topic-mouse-keyboard#uo-click) |
| LClick | [UO.LClick](ES-UO-Topic-mouse-keyboard#uo-lclick) |
| RClick | [UO.RClick](ES-UO-Topic-mouse-keyboard#uo-rclick) |
| DoubleClick | [UO.LDblClick](ES-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](ES-UO-Topic-mouse-keyboard#uo-rdblclick) |
| KeyPress | [UO.KeyPress](ES-UO-Topic-mouse-keyboard#uo-keypress) |
| Press | [UO.Press](ES-UO-Topic-mouse-keyboard#uo-press) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Aporte

[UO.Click](ES-UO-Topic-mouse-keyboard#uo-click) · [UO.LClick](ES-UO-Topic-mouse-keyboard#uo-lclick) · [UO.RClick](ES-UO-Topic-mouse-keyboard#uo-rclick) · [UO.LDblClick](ES-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](ES-UO-Topic-mouse-keyboard#uo-rdblclick) · [UO.KeyPress](ES-UO-Topic-mouse-keyboard#uo-keypress) · [UO.Press](ES-UO-Topic-mouse-keyboard#uo-press)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.LClick

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-mouse-keyboard#uo-lclick)

```csharp
UO.LClick(100, 100);
```

### UO.KeyPress

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-mouse-keyboard#uo-keypress)

```csharp
UO.KeyPress(0x70);
```

## Referencia completa de comandos

---

<a name="uo-click"></a>
## UO.Click

[Українська](UO-Topic-mouse-keyboard#uo-click) · [Русский](RU-UO-Topic-mouse-keyboard#uo-click) · [English](EN-UO-Topic-mouse-keyboard#uo-click) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-click) · [Français](FR-UO-Topic-mouse-keyboard#uo-click) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-click) · [Español](ES-UO-Topic-mouse-keyboard#uo-click) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-click) · [日本語](JA-UO-Topic-mouse-keyboard#uo-click) · [한국어](KO-UO-Topic-mouse-keyboard#uo-click)

<a name="uo-click-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Click(object? arg0);
```

Envía un solo clic en un objeto a través de GameActions.SingleClick.

<a name="uo-click-parámetros"></a>
### Parámetros

- `name` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

<a name="uo-click-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-click-comportamiento"></a>
### Comportamiento

- Click resuelve el enlace a través de ObjectChecked. ClickOnObject primero usa Arg para serial y llama a Click(int). Esta es una solicitud de firma/información del artículo, no DoubleClick o uso del artículo. La respuesta del servidor llega de forma asincrónica.

<a name="uo-click-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-click-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="uo-click-1-haga-clic-en-el-personaje---guión-directo"></a>
#### 1. Haga clic en el personaje - guión directo

**Parámetros y flujo de ejecución:**

- Se envía un solo clic a self.

```csharp
UO.Click("self");
```

<a name="uo-click-2-haga-clic-en-el-último-objetivo-función-de-secuencia-de-comandos"></a>
#### 2. Haga clic en el último objetivo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Antes de enviar, se comprueba la existencia local del objetivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-click-3-harán-clic-en-la-mochila---clase-de-guión"></a>
#### 3. Harán clic en la mochila - clase de guión

**Parámetros y flujo de ejecución:**

- Un solo clic en una mochila no la abre como si se hiciera doble clic en ella.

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

---

<a name="uo-keypress"></a>
## UO.KeyPress

[Українська](UO-Topic-mouse-keyboard#uo-keypress) · [Русский](RU-UO-Topic-mouse-keyboard#uo-keypress) · [English](EN-UO-Topic-mouse-keyboard#uo-keypress) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-keypress) · [Français](FR-UO-Topic-mouse-keyboard#uo-keypress) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-keypress) · [Español](ES-UO-Topic-mouse-keyboard#uo-keypress) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress) · [日本語](JA-UO-Topic-mouse-keyboard#uo-keypress) · [한국어](KO-UO-Topic-mouse-keyboard#uo-keypress)

<a name="uo-keypress-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.KeyPress(object? arg0);
void UO.KeyPress(object? arg0, object? arg1);
void UO.KeyPress(object? arg0, object? arg1, object? arg2);
```

Sintetiza una o más pulsaciones de teclas virtuales.

<a name="uo-keypress-parámetros"></a>
### Parámetros

- `key` - int clave virtual de Windows, convertida a byte. No es una cadena de caracteres ni es un objetivo ID.
- `count`: número opcional de repeticiones, predeterminado 1. 0/negativo: sin presionar ni esperar.
- `delay` - Pausa opcional de milisegundos después de cada pulsación, incluida la última; el valor predeterminado es 105. Transmitido por puente.Wait sin mayor restricción por esta función.

<a name="uo-keypress-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-keypress-comportamiento"></a>
### Comportamiento

- Press reenvía todos los formularios a KeyPress. KeyPress ejecuta un conteo de bucle>0: puente.KeyPress(clave), puente.Wait(retraso), conteo--. Bridge envía al usuario32 keybd_event abajo/arriba.
- Requiere Graphics ClassicUO abierto con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

<a name="uo-keypress-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-keypress-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="uo-keypress-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Sintetiza una o más pulsaciones de teclas virtuales.

```csharp
UO.KeyPress(0x70);
```

<a name="uo-keypress-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Press reenvía todos los formularios a KeyPress. KeyPress ejecuta un conteo de bucle>0: puente.KeyPress(clave), puente.Wait(retraso), conteo--. Bridge envía al usuario32 keybd_event abajo/arriba.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="uo-keypress-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Requiere Graphics ClassicUO abierto con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

---

<a name="uo-lclick"></a>
## UO.LClick

[Українська](UO-Topic-mouse-keyboard#uo-lclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-lclick) · [English](EN-UO-Topic-mouse-keyboard#uo-lclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-lclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-lclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-lclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-lclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-lclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-lclick)

<a name="uo-lclick-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.LClick(object? arg0, object? arg1);
```

Sintetiza con un solo clic del ratón: botón izquierdo.

<a name="uo-lclick-parámetros"></a>
### Parámetros

- `x`: int X en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.
- `y`: int Y en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.

<a name="uo-lclick-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-lclick-comportamiento"></a>
### Comportamiento

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba una vez. No hay pausa entre dobles clics.
- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

<a name="uo-lclick-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-lclick-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="uo-lclick-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Sintetiza con un solo clic del ratón: botón izquierdo.

```csharp
UO.LClick(100, 100);
```

<a name="uo-lclick-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba una vez. No hay pausa entre dobles clics.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="uo-lclick-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

---

<a name="uo-ldblclick"></a>
## UO.LDblClick

[Українська](UO-Topic-mouse-keyboard#uo-ldblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-ldblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-ldblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-ldblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-ldblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-ldblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-ldblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-ldblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-ldblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-ldblclick)

<a name="uo-ldblclick-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.LDblClick(object? arg0, object? arg1);
```

Sintetiza un doble clic del ratón: botón izquierdo.

<a name="uo-ldblclick-parámetros"></a>
### Parámetros

- `x`: int X en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.
- `y`: int Y en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.

<a name="uo-ldblclick-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-ldblclick-comportamiento"></a>
### Comportamiento

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba dos veces. No hay pausa entre dobles clics.
- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

<a name="uo-ldblclick-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-ldblclick-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Sintetiza un doble clic del ratón: botón izquierdo.

```csharp
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba dos veces. No hay pausa entre dobles clics.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="uo-ldblclick-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

---

<a name="uo-press"></a>
## UO.Press

[Українська](UO-Topic-mouse-keyboard#uo-press) · [Русский](RU-UO-Topic-mouse-keyboard#uo-press) · [English](EN-UO-Topic-mouse-keyboard#uo-press) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-press) · [Français](FR-UO-Topic-mouse-keyboard#uo-press) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-press) · [Español](ES-UO-Topic-mouse-keyboard#uo-press) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-press) · [日本語](JA-UO-Topic-mouse-keyboard#uo-press) · [한국어](KO-UO-Topic-mouse-keyboard#uo-press)

<a name="uo-press-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Press(object? arg0);
void UO.Press(object? arg0, object? arg1);
void UO.Press(object? arg0, object? arg1, object? arg2);
```

Sintetiza una o más pulsaciones de teclas virtuales.

<a name="uo-press-parámetros"></a>
### Parámetros

- `key` - int clave virtual de Windows, convertida a byte. No es una cadena de caracteres ni es un objetivo ID.
- `count`: número opcional de repeticiones, predeterminado 1. 0/negativo: sin presionar ni esperar.
- `delay` - Pausa opcional de milisegundos después de cada pulsación, incluida la última; el valor predeterminado es 105. Transmitido por puente.Wait sin mayor restricción por esta función.

<a name="uo-press-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-press-comportamiento"></a>
### Comportamiento

- Press reenvía todos los formularios a KeyPress. KeyPress ejecuta un conteo de bucle>0: puente.KeyPress(clave), puente.Wait(retraso), conteo--. Bridge envía al usuario32 keybd_event abajo/arriba.
- Requiere Graphics ClassicUO abierto con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

<a name="uo-press-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-press-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Press");
UO.Press(0x70);
```

<a name="uo-press-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Sintetiza una o más pulsaciones de teclas virtuales.

```csharp
UO.Press(0x70);
```

<a name="uo-press-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Press reenvía todos los formularios a KeyPress. KeyPress ejecuta un conteo de bucle>0: puente.KeyPress(clave), puente.Wait(retraso), conteo--. Bridge envía al usuario32 keybd_event abajo/arriba.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Press(0x70, 2, 250);
    return null;
}
```

<a name="uo-press-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Requiere Graphics ClassicUO abierto con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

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
        UO.Press(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

---

<a name="uo-rclick"></a>
## UO.RClick

[Українська](UO-Topic-mouse-keyboard#uo-rclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rclick)

<a name="uo-rclick-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.RClick(object? arg0, object? arg1);
```

Sintetiza con un solo clic del ratón: botón derecho.

<a name="uo-rclick-parámetros"></a>
### Parámetros

- `x`: int X en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.
- `y`: int Y en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.

<a name="uo-rclick-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-rclick-comportamiento"></a>
### Comportamiento

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba una vez. No hay pausa entre dobles clics.
- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

<a name="uo-rclick-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-rclick-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.RClick");
UO.RClick(100, 100);
```

<a name="uo-rclick-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Sintetiza con un solo clic del ratón: botón derecho.

```csharp
UO.RClick(100, 100);
```

<a name="uo-rclick-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba una vez. No hay pausa entre dobles clics.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.RClick(x, y);
    return null;
}
```

<a name="uo-rclick-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RClick(x, y);
    }
}
```

---

<a name="uo-rdblclick"></a>
## UO.RDblClick

[Українська](UO-Topic-mouse-keyboard#uo-rdblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rdblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rdblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rdblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rdblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rdblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rdblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rdblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rdblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rdblclick)

<a name="uo-rdblclick-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.RDblClick(object? arg0, object? arg1);
```

Sintetiza un doble clic del ratón: botón derecho.

<a name="uo-rdblclick-parámetros"></a>
### Parámetros

- `x`: int X en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.
- `y`: int Y en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.

<a name="uo-rdblclick-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-rdblclick-comportamiento"></a>
### Comportamiento

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba dos veces. No hay pausa entre dobles clics.
- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

<a name="uo-rdblclick-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-rdblclick-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.RDblClick");
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Sintetiza un doble clic del ratón: botón derecho.

```csharp
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba dos veces. No hay pausa entre dobles clics.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

<a name="uo-rdblclick-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```
