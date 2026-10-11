[Українська](API-UO-GetJournal) · [Русский](RU-API-UO-GetJournal) · [English](EN-API-UO-GetJournal) · [Deutsch](DE-API-UO-GetJournal) · [Français](FR-API-UO-GetJournal) · [Italiano](IT-API-UO-GetJournal) · [Español](ES-API-UO-GetJournal) · [繁體中文](ZH-TW-API-UO-GetJournal) · [日本語](JA-API-UO-GetJournal) · [한국어](KO-API-UO-GetJournal)

# UO.GetJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetJournal(object? arg0);
```

Lee el texto de una línea en el índice actual y selecciona esa entrada para GetFoundedText/Línea*.

## Parámetros

- `index` - Obligatorio int - índice actual: 0 significa la línea más nueva, 1 - la anterior. Los índices se modifican cuando llegan los mensajes. Esto no es un serial, ni una variante ID del patrón, ni un resultado positivo de InJournal.
- `StringIndex` - Obligatorio int - índice actual: 0 significa la línea más nueva, 1 - la anterior. Los índices se modifican cuando llegan los mensajes. Esto no es un serial, ni una variante ID del patrón, ni un resultado positivo de InJournal.

## Valor devuelto

string — texto de la línea, o una línea vacía si el índice es incorrecto/la revista está vacía. Una fila existente también puede tener texto vacío: después de leer, LineIndex >= 0 confirma que la entrada ha sido seleccionada. No es el número de líneas.

## Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- La lectura directa restablece las alternativas ID; GetFoundedTextID/FoundedParamId va seguido de 0. Journal por sí solo no vuelve a calcular LineCount.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. La última línea y su autor es un guión directo.

**Parámetros y flujo de ejecución:**

- 0 es la línea más nueva. Primero se lee el texto y el autor, luego se muestra el resultado.
- Print puede agregar un mensaje; el texto/autor guardado se refiere a la entrada previamente seleccionada.

```csharp
var text = UO.GetJournal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

### 2. La línea anterior, si existe, es una función de script.

**Parámetros y flujo de ejecución:**

- 1 es la entrada anterior, HighJournal es el índice máximo disponible.
- El registro puede cambiar entre llamadas. Para datos de una fila ya encontrada, use GetFoundedText.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.GetJournal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Distinguir texto vacío de texto sin cadena - clase de script

**Parámetros y flujo de ejecución:**

- LineIndex=-1 significa que la entrada seleccionada falta o está eliminada. Len(text)=0 por sí solo no significa esto.
- Guarde el resultado de la prueba hasta que se agregue el resultado del diagnóstico al registro.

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
        var text = UO.GetJournal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
