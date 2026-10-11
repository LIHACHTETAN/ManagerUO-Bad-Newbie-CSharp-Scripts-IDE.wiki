[Українська](API-UO-WaitingForJournalText) · [Русский](RU-API-UO-WaitingForJournalText) · [English](EN-API-UO-WaitingForJournalText) · [Deutsch](DE-API-UO-WaitingForJournalText) · [Français](FR-API-UO-WaitingForJournalText) · [Italiano](IT-API-UO-WaitingForJournalText) · [Español](ES-API-UO-WaitingForJournalText) · [繁體中文](ZH-TW-API-UO-WaitingForJournalText) · [日本語](JA-API-UO-WaitingForJournalText) · [한국어](KO-API-UO-WaitingForJournalText)

# UO.WaitingForJournalText

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Espera texto con modos de comparación adicionales y lanzamiento opcional de habilidades/elementos.

## Parámetros

- `startTime`: etiqueta obligatoria Now(), int milisegundos desde el inicio del tiempo de ejecución. Se marcan las líneas con una etiqueta no menor a startTime; 0 incluye entradas con una etiqueta cero.
- `maxDelay` — Espera máxima obligatoria en milisegundos. 0 y los valores negativos significan un paso inmediato en lugar de una espera infinita.
- `text`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `equals` - Opcional int: 0 (predeterminado) - subcadena; valor distinto de cero: todo el texto debe coincidir con una alternativa.
- `ignoreCase` - Opcional int: 0 (predeterminado) - distingue entre mayúsculas y minúsculas; distinto de cero: ignorar.
- `skillNameOrObjectId`: habilidad opcional por nombre, cadena serial/hexadecimal o alias de objeto resoluble. Primero se reconoce el nombre de la habilidad; en caso contrario, se utiliza el objeto. 0/línea vacía deshabilita la acción. La habilidad/objeto se activa una vez antes de la búsqueda.

## Valor devuelto

void: sin valor de retorno, no asigne la llamada a una variable. Cuando se completa, GetFoundedTextIndex >= 0 significa que la entrada seleccionada todavía está disponible; -1 - no encontrado/registro eliminado. GetFoundedTextID muestra la alternativa coincidente solo si la selección es exitosa.

## Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Encuesta con pausa hasta 25 ms; detener el guión lo interrumpe. Una lista vacía de alternativas no encuentra texto. Para obtener un resultado bool, utilice WaitJournalLine con sus propios parámetros y el significado de un tiempo de espera cero.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Espere una subcadena: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- startTime — marcar antes de esperar; maxDelay=2000 ms; comparación de subcadenas que distingue entre mayúsculas y minúsculas.
- El comando no devuelve true/false: la entrada seleccionada está marcada.

```csharp
var started = Now();
UO.WaitingForJournalText(started, 2000, "notice");
if (Truth(UO.GetFoundedTextIndex() >= 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Coincidencia exacta sin mayúsculas y minúsculas: función de script

**Parámetros y flujo de ejecución:**

- startTime=0; maxDelay=0 - una pasada. es igual a1 - todo el texto, ignoreCase=1 - sin mayúsculas y minúsculas.
- Se muestra el número alternativo 0 o 1; una fila larga con palabras adicionales no funcionará.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitingForJournalText(0, 0, "success|failed", 1, 1);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(Convert.ToString(UO.GetFoundedTextID()));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ejecute la habilidad y espere el resultado: clase de script

**Parámetros y flujo de ejecución:**

- El sexto argumento de Ocultar ejecuta la habilidad una vez. igual a =0 - subcadena, ignoreCase=1 - sin mayúsculas y minúsculas.
- Las palabras oculto/fallido son ejemplos, reemplácelos con el texto de su servidor. En lugar de una habilidad, puedes especificar serial o lastobject para usar el elemento.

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
        UO.WaitingForJournalText(started, 3000, "hidden|failed", 0, 1, "Hiding");
        if (Truth(UO.GetFoundedTextIndex() >= 0))
        {
            UO.Print(UO.GetFoundedText());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
