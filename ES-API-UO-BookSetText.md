[Українська](API-UO-BookSetText) · [Русский](RU-API-UO-BookSetText) · [English](EN-API-UO-BookSetText) · [Deutsch](DE-API-UO-BookSetText) · [Français](FR-API-UO-BookSetText) · [Italiano](IT-API-UO-BookSetText) · [Español](ES-API-UO-BookSetText) · [繁體中文](ZH-TW-API-UO-BookSetText) · [日本語](JA-API-UO-BookSetText) · [한국어](KO-API-UO-BookSetText)

# UO.BookSetText

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.BookSetText(object? arg0);
```

Escribe texto desde la primera página de un libro editable abierto.

## Parámetros

- `Text` — Texto. Las líneas están separadas por Chr(10); Se elimina Chr(13). Hasta 10 líneas por página y 53 caracteres por línea. El carácter nulo está prohibido.

## Valor devuelto

void - sin valor. Esta es una solicitud de escritura, no true/false ni una confirmación del servidor. El servidor puede prohibir la edición.

## Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.
- BookSetText: Chr(12) separa páginas explícitamente. Si Chr(12) no está presente, cada línea 10 forma una página. Las páginas antiguas restantes no se borran: para reemplazarlas por completo, primero llame a BookClearText por separado. El texto en blanco reemplaza sólo la primera página.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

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
