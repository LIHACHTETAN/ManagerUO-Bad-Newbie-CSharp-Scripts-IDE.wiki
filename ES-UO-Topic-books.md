[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Libros

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Lectura y edición de libros de juegos: título, páginas y texto. Consulte la tarjeta para conocer los números de página válidos y el efecto de grabación.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Read Page | [UO.BookGetPageText](ES-UO-Topic-books#uo-bookgetpagetext) |
| Set Page | [UO.BookSetPageText](ES-UO-Topic-books#uo-booksetpagetext) |
| Set Header | [UO.BookSetHeader](ES-UO-Topic-books#uo-booksetheader) |
| Set Text | [UO.BookSetText](ES-UO-Topic-books#uo-booksettext) |
| Clear Text | [UO.BookClearText](ES-UO-Topic-books#uo-bookcleartext) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Páginas de libros

[UO.BookGetPageText](ES-UO-Topic-books#uo-bookgetpagetext) · [UO.BookSetPageText](ES-UO-Topic-books#uo-booksetpagetext) · [UO.BookSetHeader](ES-UO-Topic-books#uo-booksetheader) · [UO.BookSetText](ES-UO-Topic-books#uo-booksettext) · [UO.BookClearText](ES-UO-Topic-books#uo-bookcleartext)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.BookGetPageText

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-books#uo-bookgetpagetext)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-books#uo-booksetpagetext)

```csharp
UO.BookSetPageText(2, "Camp A");
```

## Referencia completa de comandos

---

<a name="uo-bookcleartext"></a>
## UO.BookClearText

[Українська](UO-Topic-books#uo-bookcleartext) · [Русский](RU-UO-Topic-books#uo-bookcleartext) · [English](EN-UO-Topic-books#uo-bookcleartext) · [Deutsch](DE-UO-Topic-books#uo-bookcleartext) · [Français](FR-UO-Topic-books#uo-bookcleartext) · [Italiano](IT-UO-Topic-books#uo-bookcleartext) · [Español](ES-UO-Topic-books#uo-bookcleartext) · [繁體中文](ZH-TW-UO-Topic-books#uo-bookcleartext) · [日本語](JA-UO-Topic-books#uo-bookcleartext) · [한국어](KO-UO-Topic-books#uo-bookcleartext)

<a name="uo-bookcleartext-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.BookClearText();
```

Elimina el texto de todas las páginas de un libro editable abierto, conservando el título y el autor.

<a name="uo-bookcleartext-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-bookcleartext-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esta es una solicitud de escritura, no true/false ni una confirmación del servidor. El servidor puede prohibir la edición.

<a name="uo-bookcleartext-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.
- BookClearText envía texto vacío para cada página. Esto destruye el texto anterior del libro; utilizar en su copia editada. El título y el autor siguen siendo los mismos.

<a name="uo-bookcleartext-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-bookcleartext-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BookClearText");
UO.BookClearText();
```

<a name="uo-bookcleartext-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
UO.BookClearText();
```

<a name="uo-bookcleartext-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
```

<a name="uo-bookcleartext-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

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
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bookcleartext-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-bookcleartext-uobookcleartext--uobookcleartext"></a>
#### `UO.BookClearText()` — `UO.BookClearText()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-e3eab5e7c1bde597).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](ES-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-bookgetpagetext"></a>
## UO.BookGetPageText

[Українська](UO-Topic-books#uo-bookgetpagetext) · [Русский](RU-UO-Topic-books#uo-bookgetpagetext) · [English](EN-UO-Topic-books#uo-bookgetpagetext) · [Deutsch](DE-UO-Topic-books#uo-bookgetpagetext) · [Français](FR-UO-Topic-books#uo-bookgetpagetext) · [Italiano](IT-UO-Topic-books#uo-bookgetpagetext) · [Español](ES-UO-Topic-books#uo-bookgetpagetext) · [繁體中文](ZH-TW-UO-Topic-books#uo-bookgetpagetext) · [日本語](JA-UO-Topic-books#uo-bookgetpagetext) · [한국어](KO-UO-Topic-books#uo-bookgetpagetext)

<a name="uo-bookgetpagetext-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.BookGetPageText(object? page);
```

Lee el texto de una página del último libro abierto.

<a name="uo-bookgetpagetext-parámetros"></a>
### Parámetros

- `page`: número de página del libro 1, no del libro serial. El límite superior es el número de páginas reportadas por el servidor.

<a name="uo-bookgetpagetext-valor-devuelto"></a>
### Valor devuelto

string: líneas de página separadas por un carácter de nueva línea, sin líneas vacías al final. También se devuelve una cadena vacía si el libro no está abierto, la página aún no se ha recibido o el número es incorrecto. Esto no es una indicación de que la página exista o se pueda escribir.

<a name="uo-bookgetpagetext-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.

<a name="uo-bookgetpagetext-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-bookgetpagetext-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.BookGetPageText(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-bookgetpagetext-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bookgetpagetext-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bookgetpagetext-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bookgetpagetext-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-bookgetpagetext-uobookgetpagetextpage--uobookgetpagetextany"></a>
#### `UO.BookGetPageText(page)` — `UO.BookGetPageText(Any)`

**Parámetros:** `page` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-4#helper-465000504b0a8abf).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](ES-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-booksetheader"></a>
## UO.BookSetHeader

[Українська](UO-Topic-books#uo-booksetheader) · [Русский](RU-UO-Topic-books#uo-booksetheader) · [English](EN-UO-Topic-books#uo-booksetheader) · [Deutsch](DE-UO-Topic-books#uo-booksetheader) · [Français](FR-UO-Topic-books#uo-booksetheader) · [Italiano](IT-UO-Topic-books#uo-booksetheader) · [Español](ES-UO-Topic-books#uo-booksetheader) · [繁體中文](ZH-TW-UO-Topic-books#uo-booksetheader) · [日本語](JA-UO-Topic-books#uo-booksetheader) · [한국어](KO-UO-Topic-books#uo-booksetheader)

<a name="uo-booksetheader-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.BookSetHeader(object? title, object? author);
```

Especifica el título y el autor del libro editable abierto.

<a name="uo-booksetheader-parámetros"></a>
### Parámetros

- `title` - Título; El editor gráfico y el comando guardan los primeros caracteres 47.
- `author` — Autor; Se guardan los primeros caracteres 29.

<a name="uo-booksetheader-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esta es una solicitud de escritura, no true/false ni una confirmación del servidor. El servidor puede prohibir la edición.

<a name="uo-booksetheader-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.

<a name="uo-booksetheader-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-booksetheader-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BookSetHeader");
UO.BookSetHeader("Mining route", "Alice");
```

<a name="uo-booksetheader-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
UO.BookSetHeader("Mining route", "Alice");
```

<a name="uo-booksetheader-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

<a name="uo-booksetheader-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.
- La función auxiliar se da en su totalidad. Su true significa realizar solo verificación y llamada local; no devuelve confirmación de la grabación por parte del servidor.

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
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-booksetheader-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-booksetheader-uobooksetheadertitle-author--uobooksetheaderanyany"></a>
#### `UO.BookSetHeader(title, author)` — `UO.BookSetHeader(Any,Any)`

**Parámetros:** `title` (Any), `author` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-579aec939d22a9b8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](ES-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-booksetpagetext"></a>
## UO.BookSetPageText

[Українська](UO-Topic-books#uo-booksetpagetext) · [Русский](RU-UO-Topic-books#uo-booksetpagetext) · [English](EN-UO-Topic-books#uo-booksetpagetext) · [Deutsch](DE-UO-Topic-books#uo-booksetpagetext) · [Français](FR-UO-Topic-books#uo-booksetpagetext) · [Italiano](IT-UO-Topic-books#uo-booksetpagetext) · [Español](ES-UO-Topic-books#uo-booksetpagetext) · [繁體中文](ZH-TW-UO-Topic-books#uo-booksetpagetext) · [日本語](JA-UO-Topic-books#uo-booksetpagetext) · [한국어](KO-UO-Topic-books#uo-booksetpagetext)

<a name="uo-booksetpagetext-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.BookSetPageText(object? page, object? text);
```

Reemplaza el texto de una página de un libro editable abierto.

<a name="uo-booksetpagetext-parámetros"></a>
### Parámetros

- `page`: número de página del libro 1, no del libro serial. El límite superior es el número de páginas reportadas por el servidor.
- `text` — Texto. Las líneas están separadas por Chr(10); Se elimina Chr(13). Hasta 10 líneas por página y 53 caracteres por línea. El carácter nulo está prohibido.

<a name="uo-booksetpagetext-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esta es una solicitud de escritura, no true/false ni una confirmación del servidor. El servidor puede prohibir la edición.

<a name="uo-booksetpagetext-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.

<a name="uo-booksetpagetext-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-booksetpagetext-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BookSetPageText");
UO.BookSetPageText(2, "Camp A");
```

<a name="uo-booksetpagetext-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
UO.BookSetPageText(2, "Camp A");
```

<a name="uo-booksetpagetext-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="uo-booksetpagetext-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.
- La función auxiliar se da en su totalidad. Su true significa realizar solo verificación y llamada local; no devuelve confirmación de la grabación por parte del servidor.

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
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-booksetpagetext-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-booksetpagetext-uobooksetpagetextpage-text--uobooksetpagetextanyany"></a>
#### `UO.BookSetPageText(page, text)` — `UO.BookSetPageText(Any,Any)`

**Parámetros:** `page` (Any), `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1e19e43953f9ca87).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](ES-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-booksettext"></a>
## UO.BookSetText

[Українська](UO-Topic-books#uo-booksettext) · [Русский](RU-UO-Topic-books#uo-booksettext) · [English](EN-UO-Topic-books#uo-booksettext) · [Deutsch](DE-UO-Topic-books#uo-booksettext) · [Français](FR-UO-Topic-books#uo-booksettext) · [Italiano](IT-UO-Topic-books#uo-booksettext) · [Español](ES-UO-Topic-books#uo-booksettext) · [繁體中文](ZH-TW-UO-Topic-books#uo-booksettext) · [日本語](JA-UO-Topic-books#uo-booksettext) · [한국어](KO-UO-Topic-books#uo-booksettext)

<a name="uo-booksettext-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.BookSetText(object? text);
```

Escribe texto desde la primera página de un libro editable abierto.

<a name="uo-booksettext-parámetros"></a>
### Parámetros

- `text` — Texto. Las líneas están separadas por Chr(10); Se elimina Chr(13). Hasta 10 líneas por página y 53 caracteres por línea. El carácter nulo está prohibido.

<a name="uo-booksettext-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esta es una solicitud de escritura, no true/false ni una confirmación del servidor. El servidor puede prohibir la edición.

<a name="uo-booksettext-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.
- BookSetText: Chr(12) separa páginas explícitamente. Si Chr(12) no está presente, cada línea 10 forma una página. Las páginas antiguas restantes no se borran: para reemplazarlas por completo, primero llame a BookClearText por separado. El texto en blanco reemplaza sólo la primera página.

<a name="uo-booksettext-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-booksettext-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BookSetText");
UO.BookSetText("Camp A\nReturn home");
```

<a name="uo-booksettext-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="uo-booksettext-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="uo-booksettext-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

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
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-booksettext-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-booksettext-uobooksettexttext--uobooksettextany"></a>
#### `UO.BookSetText(text)` — `UO.BookSetText(Any)`

**Parámetros:** `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b2e2c2aba8883238).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](ES-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
