[Українська](API-UO-InJournalBetweenTimes) · [Русский](RU-API-UO-InJournalBetweenTimes) · [English](EN-API-UO-InJournalBetweenTimes) · [Deutsch](DE-API-UO-InJournalBetweenTimes) · [Français](FR-API-UO-InJournalBetweenTimes) · [Italiano](IT-API-UO-InJournalBetweenTimes) · [Español](ES-API-UO-InJournalBetweenTimes) · [繁體中文](ZH-TW-API-UO-InJournalBetweenTimes) · [日本語](JA-API-UO-InJournalBetweenTimes) · [한국어](KO-API-UO-InJournalBetweenTimes)

# UO.InJournalBetweenTimes

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.InJournalBetweenTimes(object? arg0, object? arg1);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2, object? arg3);
```

Busca una cadena entre dos marcas de tiempo de ejecución y almacena la entrada coincidente más reciente.

## Parámetros

- `pattern`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `text`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `startTime` — Etiqueta obligatoria Now(): int milisegundos desde el inicio del tiempo de ejecución. 0 - inicio de ejecución. Esta no es la antigüedad del registro ni la fecha fraccionaria LineTime.
- `endTime` — Etiqueta final opcional Now(). Si se omite o no es positivo, se utiliza la hora actual. Los límites positivos se pueden transmitir en orden inverso; el límite futuro se limita al tiempo actual.
- `limit` - Cuarto argumento opcional: -1 - sin límite y sin distinción entre mayúsculas y minúsculas; número positivo: líneas máximas en el intervalo, distingue entre mayúsculas y minúsculas; 0 y valores negativos excepto -1: no verifique las cadenas.
- `maxLinesOrIgnoreCase`: otro nombre para el cuarto argumento a limitar en el registro compatible: -1 deshabilita el límite y la distinción entre mayúsculas y minúsculas; de lo contrario, el límite de filas no es negativo.

## Valor devuelto
int: 0 – no hay línea adecuada; un número positivo es la posición de la entrada coincidente más reciente, contando desde el final de todo el registro, comenzando con 1. Este no es el número de coincidencias ni el número alternativo del patrón. Para el índice cero use LineIndex/GetFoundedTextIndex, para el número de coincidencias use LineCount, para el número alternativo use GetFoundedTextID. Los mensajes nuevos posteriores pueden cambiar el índice, pero los campos guardados del registro seleccionado permanecen disponibles.

## Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- En formularios con dos o tres argumentos, se distingue entre mayúsculas y minúsculas. Se incluyen las fronteras. Calcular el intervalo no detiene el guión.
- Aquí, pase etiquetas completas a Now(). LineTime devuelve otra unidad. Directorio principal: .

Now() proporciona el host de la ejecución actual: este es un número entero de milisegundos del mismo reloj nativo que utiliza el registro. No lo reemplaces con Environment.TickCount, hora Unix o tu propio Cronómetro: el origen será diferente. En un programa .cs/.csproj normal, llame a context.Now() en el CSharpScriptGlobals pasado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Comprobar mensajes después de la acción: guión directo

**Parámetros y flujo de ejecución:**

- iniciado se guarda hasta UseSkill. endTime omitido - hasta la hora actual; oculto es un ejemplo de texto del lado del servidor.
- Se tiene en cuenta el caso. El mensaje no prueba el estado actual; UO.Hidden() lee el estado del personaje.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Intervalo fijo desde el inicio: función de script

**Parámetros y flujo de ejecución:**

- startTime=0 — inicio de ejecución; finalizado: etiqueta final guardada en milisegundos.
- Los mensajes nuevos una vez finalizados no se incluyen. Los registros antiguos anteriores al tiempo de ejecución también están fuera del intervalo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

### 3. Alternativas que no distinguen entre mayúsculas y minúsculas e intervalos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El último -1 elimina el límite de líneas y desactiva mayúsculas y minúsculas. El tercer argumento es la etiqueta final, no el retraso.
- Resultado ID: 0 para éxito, 1 para error. Es necesario marcar encontrado > 0.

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
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
