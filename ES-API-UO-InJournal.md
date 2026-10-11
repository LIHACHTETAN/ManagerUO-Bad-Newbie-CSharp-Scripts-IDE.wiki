[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.

## Parámetros

- `pattern`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `Convert.ToString`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `maxLinesOrIgnoreCase`: solo la forma de dos argumentos: -1: todo el registro disponible, sin distinguir entre mayúsculas y minúsculas; 0 - no marque ninguna línea; número positivo: no marque más de este número de últimas líneas, distingue entre mayúsculas y minúsculas. Otros valores negativos se limitan a 0.
- `serial`: el tercer argumento y los siguientes incluyen la forma extendida. El segundo argumento de este formulario es el numérico serial del autor del mensaje, no graphic/type. -1 desactiva el filtro; 0 selecciona serial=0. Una cadena hexadecimal que contiene un número también se convierte en un número; El nombre de alias del objeto no está permitido aquí.
- `color` — El tercer argumento de la forma extendida es numérico UO hue; -1 o 0xFFFF desactiva el filtro. 0 selecciona hue=0. Esto no es RGB.
- `startTime` — Etiqueta de inicio opcional Now(), int en milisegundos. Dado un endTime positivo, el valor startTime=0 significa el inicio de la ejecución. Si ambas notas faltan o no son positivas, no hay filtro de tiempo.
- `endTime` — Etiqueta final opcional Now(), int en milisegundos. Ausente o 0 - hora actual. El orden de los límites positivos no es significativo. La etiqueta futura se limita al tiempo actual.
- `newestOnly`: opcional bool, predeterminado false. true deja de buscar después del primer partido; LineCount luego 0 o 1. false cuenta todas las líneas coincidentes y aún elige la más nueva.
- `caseSensitive` - Opcional bool forma extendida, predeterminado false. true distingue entre mayúsculas y minúsculas. Por otro lado, un formulario de solo patrón siempre distingue entre mayúsculas y minúsculas.

## Valor devuelto
int: 0 – no hay línea adecuada; un número positivo es la posición de la entrada coincidente más reciente, contando desde el final de todo el registro, comenzando con 1. Este no es el número de coincidencias ni el número alternativo del patrón. Para el índice cero use LineIndex/GetFoundedTextIndex, para el número de coincidencias use LineCount, para el número alternativo use GetFoundedTextID. Los mensajes nuevos posteriores pueden cambiar el índice, pero los campos guardados del registro seleccionado permanecen disponibles.

## Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- La búsqueda no espera texto nuevo. El patrón vacío en el InJournal actual coincide con cualquier cadena, pero no le da a ID una alternativa; para comprobar si hay cadenas, utilice HighJournal/LowJournal.
- La forma de dos argumentos especifica el límite/caso, no serial. Para serial es obligatorio pasar también el color. Un único argumento SetJournalLine puede limitar el área de búsqueda.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() proporciona el host de la ejecución actual: este es un número entero de milisegundos del mismo reloj nativo que utiliza el registro. No lo reemplaces con Environment.TickCount, hora Unix o tu propio Cronómetro: el origen será diferente. En un programa .cs/.csproj normal, llame a context.Now() en el CSharpScriptGlobals pasado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Verificar mensaje que distinga entre mayúsculas y minúsculas: script directo

**Parámetros y flujo de ejecución:**

- patrón=Lo que ves es una subcadena, las mayúsculas y minúsculas son importantes. encontrado=0 significa ausente.
- El texto se copia de la entrada encontrada; la llegada de un nuevo mensaje no lo reemplaza.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Las selecciones múltiples no distinguen entre mayúsculas y minúsculas: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El segundo argumento -1 elimina el límite de líneas y desactiva la distinción entre mayúsculas y minúsculas.
- resultado=0 para éxito, 1 para fracaso; este es el número de la alternativa, no el ID del hablante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Verifique solo las últimas veinte líneas: clase de script

**Parámetros y flujo de ejecución:**

- 20: número máximo de líneas a verificar, las mayúsculas y minúsculas son importantes. coincidencias: el número de líneas coincidentes en el área marcada.
- encontrado contiene la posición más 1, no coincide. La escritura de texto de diagnóstico también se puede agregar al registro.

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4. Todas las opciones avanzadas - script directo

**Parámetros y flujo de ejecución:**

- serial=0x00001234 - ejemplo del autor, color=0x0044 - hue. Reemplace con valores reales. iniciado/endTime - marcas de milisegundos.
- true detiene la búsqueda en la primera línea; false no distingue entre mayúsculas y minúsculas. Esperando 350 ms por separado, InJournal no espera solo.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Filtrar solo por tiempo: función de script

**Parámetros y flujo de ejecución:**

- serial=-1 y color=-1 desactivan ambos filtros. Dos marcadores limitan el tiempo.
- newestOnly y caseSensitive se omiten: false y false. Sin coincidencia, se devuelve 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
