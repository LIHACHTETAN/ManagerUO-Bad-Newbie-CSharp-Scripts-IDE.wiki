[Українська](API-UO-GetJournalColor) · [Русский](RU-API-UO-GetJournalColor) · [English](EN-API-UO-GetJournalColor) · [Deutsch](DE-API-UO-GetJournalColor) · [Français](FR-API-UO-GetJournalColor) · [Italiano](IT-API-UO-GetJournalColor) · [Español](ES-API-UO-GetJournalColor) · [繁體中文](ZH-TW-API-UO-GetJournalColor) · [日本語](JA-API-UO-GetJournalColor) · [한국어](KO-API-UO-GetJournalColor)

# UO.GetJournalColor

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetJournalColor(object? arg0);
```

Lee el campo hue de una cadena en el índice actual, sin cambiar la entrada seleccionada.

## Parámetros

- `index` - Obligatorio int - índice actual: 0 significa la línea más nueva, 1 - la anterior. Los índices se modifican cuando llegan los mensajes. Esto no es un serial, ni una variante ID del patrón, ni un resultado positivo de InJournal.

## Valor devuelto

string - UO hue como 0x0044; si el índice 0x0000 es incorrecto. Este no es RGB.

## Comportamiento

- Cada llamada lee la posición actual. Para texto coincidente y campos del mismo registro, primero Journal(índice), luego GetFoundedText/Línea*. Los valores nulos pueden ser datos reales.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Nuevo campo de registro: script directo

**Parámetros y flujo de ejecución:**

- 0 es el índice de la nueva línea. Se comprueba la presencia de un buffer.
- string - UO hue como 0x0044; si el índice 0x0000 es incorrecto. Este no es RGB.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Campo de registro anterior: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 1 es la línea anterior, no serial=1.
- La entrada GetFoundedText/Línea* seleccionada por la búsqueda no se modifica.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Guardar valor antes de la siguiente acción - Clase de script

**Parámetros y flujo de ejecución:**

- value copia el campo en el momento de la llamada. Esperar no actualiza la variable.
- Para leer la línea actual 0 nuevamente, llame al comando nuevamente; Es posible que esta ya sea otra entrada.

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
        var value = UO.GetJournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
