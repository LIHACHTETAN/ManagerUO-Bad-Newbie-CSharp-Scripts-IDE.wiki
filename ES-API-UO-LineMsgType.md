[Українська](API-UO-LineMsgType) · [Русский](RU-API-UO-LineMsgType) · [English](EN-API-UO-LineMsgType) · [Deutsch](DE-API-UO-LineMsgType) · [Français](FR-API-UO-LineMsgType) · [Italiano](IT-API-UO-LineMsgType) · [Español](ES-API-UO-LineMsgType) · [繁體中文](ZH-TW-API-UO-LineMsgType) · [日本語](JA-API-UO-LineMsgType) · [한국어](KO-API-UO-LineMsgType)

# UO.LineMsgType

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.LineMsgType();
```

Devuelve el tipo de mensaje de red de la entrada de registro seleccionada.

## Parámetros

No hay parámetros.

## Valor devuelto

int - código MessageType: 0 Regular, 1 Sistema, 2 Emote, 3 Limit3Spell, 6 Etiqueta, 7 Enfoque, 8 Susurro, 9 Gritar, 10 Hechizo, 13 Gremio, 14 Alianza, 15 Comando, 16 GmChat, 192 Codificado, 255 Partido. No hay elección 0. Estos son los códigos Clásicos UO; no los reemplace con números diferentes de ejemplos de terceros.

## Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Getter no ejecuta una búsqueda ni selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer campo después de la búsqueda - script directo

**Parámetros y flujo de ejecución:**

- aviso: un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- int - código MessageType: 0 Regular, 1 Sistema, 2 Emote, 3 Limit3Spell, 6 Etiqueta, 7 Enfoque, 8 Susurro, 9 Gritar, 10 Hechizo, 13 Gremio, 14 Alianza, 15 Comando, 16 GmChat, 192 Codificado, 255 Partido. No hay elección 0. Estos son los códigos Clásicos UO; no los reemplace con números diferentes de ejemplos de terceros.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineMsgType();
    UO.Print("Message type: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Leer campo de una línea específica - función de script

**Parámetros y flujo de ejecución:**

- Journal(0) selecciona una nueva entrada. El índice y el valor se leen hasta Print.
- La verificación del índice le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineMsgType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Guardar campo antes de la siguiente búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La primera búsqueda selecciona el éxito, la segunda reemplaza o restablece la selección. guardado ya contiene una copia del campo requerido.
- La var guardada no cambia con nuevas búsquedas, limpiezas o mensajes.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineMsgType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
