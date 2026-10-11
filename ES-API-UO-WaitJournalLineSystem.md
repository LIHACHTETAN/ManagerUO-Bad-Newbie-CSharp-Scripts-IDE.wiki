[Українська](API-UO-WaitJournalLineSystem) · [Русский](RU-API-UO-WaitJournalLineSystem) · [English](EN-API-UO-WaitJournalLineSystem) · [Deutsch](DE-API-UO-WaitJournalLineSystem) · [Français](FR-API-UO-WaitJournalLineSystem) · [Italiano](IT-API-UO-WaitJournalLineSystem) · [Español](ES-API-UO-WaitJournalLineSystem) · [繁體中文](ZH-TW-API-UO-WaitJournalLineSystem) · [日本語](JA-API-UO-WaitJournalLineSystem) · [한국어](KO-API-UO-WaitJournalLineSystem)

# UO.WaitJournalLineSystem

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.WaitJournalLineSystem(object? arg0, object? arg1, object? arg2);
```

Espera un mensaje adecuado con el nombre del autor Sistema.

## Parámetros

- `StartTime` - Etiqueta de inicio requerida: int Now() en milisegundos, 0 - inicio de ejecución. También se acepta la fecha double OLE de LineTime (fechas modernas 20000…100000 días). Los 20000…100000 completos son siempre milisegundos, no una fecha. No transmita la edad de la entrada.
- `Convert.ToString`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía. Búsqueda que no distingue entre mayúsculas y minúsculas.
- `MaxWaitTimeMS` — Tiempo de espera int obligatorio en milisegundos; un valor positivo limita la espera, 0 significa espera sin límite. Los valores negativos se limitan a 0. Detener el guión interrumpe la espera.

## Valor devuelto

bool - true si se encuentra el texto, false si hay un tiempo de espera positivo sin coincidencia. Esto no es un índice ni una cantidad. Los valores booleanos también se pueden mostrar como 1/0 en el script.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- El límite inicial se fija cuando se llama, el sondeo se produce aproximadamente cada 25 ms. La anticipación en sí misma no activa la habilidad o el objeto. LineCount después de esperar se refiere a la última búsqueda.
- En esta adaptación, Sistema se identifica por el nombre del autor, sin distinguir entre mayúsculas y minúsculas; El equipo trabaja con la revista general ClassicUO.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Esperando después de una etiqueta guardada - script directo

**Parámetros y flujo de ejecución:**

- iniciado: el límite antes de esperar. 3000: espera máxima en milisegundos. El patrón contiene dos resultados.
- false — texto no encontrado durante este período; el servidor podría haber usado una redacción diferente.

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Comprobación breve desde el inicio de la ejecución: función de script

**Parámetros y flujo de ejecución:**

- 0: inicio del tiempo de ejecución, sin deshabilitar el tiempo de espera. 100 - tiempo de espera.
- Es posible que la línea encontrada ya esté en el registro antes de la llamada.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Límite del calendario de la fila seleccionada: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- el sello guarda double LineTime sin Convert.ToInt32/Convert.ToString: Esta es una fecha del calendario, no Now(). 1500: milisegundos de espera.
- La frontera está encendida. La cadena seleccionada en sí puede ser adecuada si contiene una respuesta.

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
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
