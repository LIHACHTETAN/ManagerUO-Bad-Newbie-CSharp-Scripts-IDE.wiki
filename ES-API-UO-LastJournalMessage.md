[Українська](API-UO-LastJournalMessage) · [Русский](RU-API-UO-LastJournalMessage) · [English](EN-API-UO-LastJournalMessage) · [Deutsch](DE-API-UO-LastJournalMessage) · [Français](FR-API-UO-LastJournalMessage) · [Italiano](IT-API-UO-LastJournalMessage) · [Español](ES-API-UO-LastJournalMessage) · [繁體中文](ZH-TW-API-UO-LastJournalMessage) · [日本語](JA-API-UO-LastJournalMessage) · [한국어](KO-API-UO-LastJournalMessage)

# UO.LastJournalMessage

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.LastJournalMessage();
```

Lee el texto de la entrada del registro local más reciente.

## Parámetros

No hay parámetros.

## Valor devuelto

string — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene texto vacío.

## Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Actualiza la selección y los campos de Línea* de la misma manera que Journal(0).

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer y guardar texto - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; El texto copia la última línea actual.
- La impresión después de la lectura puede convertirse en sí misma en el último mensaje.

```csharp
var text = UO.LastJournalMessage();
UO.Print(text);
```

### 2. Comprobar subcadena - función de script

**Parámetros y flujo de ejecución:**

- FindText devuelve la posición de 1 o 0. Sólo se marca la última línea.
- Para buscar en todo el registro, utilice InJournal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.LastJournalMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Comparar con resultado de búsqueda - clase de script

**Parámetros y flujo de ejecución:**

- La información coincidente se guarda hasta que se lee la última, por lo que no cambia con una nueva selección.
- El último mensaje puede ser diferente al encontrado; encontrado > 0 significa búsqueda exitosa.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastJournalMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```
