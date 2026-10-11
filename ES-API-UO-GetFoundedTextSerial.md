[Українська](API-UO-GetFoundedTextSerial) · [Русский](RU-API-UO-GetFoundedTextSerial) · [English](EN-API-UO-GetFoundedTextSerial) · [Deutsch](DE-API-UO-GetFoundedTextSerial) · [Français](FR-API-UO-GetFoundedTextSerial) · [Italiano](IT-API-UO-GetFoundedTextSerial) · [Español](ES-API-UO-GetFoundedTextSerial) · [繁體中文](ZH-TW-API-UO-GetFoundedTextSerial) · [日本語](JA-API-UO-GetFoundedTextSerial) · [한국어](KO-API-UO-GetFoundedTextSerial)

# UO.GetFoundedTextSerial

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetFoundedTextSerial();
```

Devuelve serial el autor de la entrada de diario seleccionada.

## Parámetros

No hay parámetros.

## Valor devuelto

string - serial del autor en formato 0x00001234 (8 dígitos hexadecimales). No hay elección - 0x00000000. Este no es un type de materia ni un índice de revista.

## Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- Getter no ejecuta una búsqueda ni selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio primario: https://forum.yoko.com.ua/viewtopic.php?p=27633.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer campo después de la búsqueda - script directo

**Parámetros y flujo de ejecución:**

- aviso: un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- string - serial del autor en formato 0x00001234 (8 dígitos hexadecimales). No hay elección - 0x00000000. Este no es un type de materia ni un índice de revista.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextSerial();
    UO.Print("Speaker serial: " + Convert.ToString(value));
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
    var value = UO.GetFoundedTextSerial();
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
            var saved = UO.GetFoundedTextSerial();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
