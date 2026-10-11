[Українська](API-UO-DeleteJournal) · [Русский](RU-API-UO-DeleteJournal) · [English](EN-API-UO-DeleteJournal) · [Deutsch](DE-API-UO-DeleteJournal) · [Français](FR-API-UO-DeleteJournal) · [Italiano](IT-API-UO-DeleteJournal) · [Español](ES-API-UO-DeleteJournal) · [繁體中文](ZH-TW-API-UO-DeleteJournal) · [日本語](JA-API-UO-DeleteJournal) · [한국어](KO-API-UO-DeleteJournal)

# UO.DeleteJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.DeleteJournal();
void UO.DeleteJournal(object? arg0);
```

Elimina líneas del registro local compartido.

## Parámetros

- `text`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía. Opcional solo para DeleteJournal: al transmitir, las cadenas coincidentes se eliminan sin distinguir entre mayúsculas y minúsculas; sin un argumento, se elimina todo el búfer.

## Valor devuelto

void: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el contador de visitas y la selección de script actual.

## Comportamiento

- El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice pasará a ser -1.
- Sin un filtro de texto, se borra todo el búfer Classic UO, incluido System. El archivo de registro local y los mensajes del servidor no se eliminan.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Borrar área de registro seleccionada - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. Se eliminan todas las líneas del búfer compartido.
- El último contador de búsqueda pasa a ser 0; Print puede agregar una nueva fila después de borrarla.

```csharp
UO.DeleteJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

### 2. Borrar antes de esperar: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La eliminación se produce antes de que se guarde la marca de tiempo. 1000: espera limitada en milisegundos.
- Una marca de tiempo suele ser suficiente para excluir mensajes antiguos; La limpieza también afecta a otros scripts.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

### 3. Verificar Restablecer entrada seleccionada - Clase de script

**Parámetros y flujo de ejecución:**

- Después de limpiar el script actual index=-1, incluso si solo se eliminó parte del búfer.
- La variable de texto almacena la copia leída anteriormente y GetFoundedText ya se ha borrado.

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
        var text = UO.Journal(0);
        UO.DeleteJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

### 4. Eliminar solo el texto coincidente: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- El texto contiene dos subcadenas. Las líneas de cualquiera de ellos se eliminan sin tener en cuenta mayúsculas y minúsculas; los mensajes restantes permanecen.
- found=0 si no hay nuevos mensajes coincidentes después de la eliminación. El patrón vacío en esta implementación coincide con todas las cadenas.

```csharp
UO.DeleteJournal("notice|warning");
var found = UO.InJournal("notice|warning", -1);
UO.Print(Convert.ToString(found));
```
