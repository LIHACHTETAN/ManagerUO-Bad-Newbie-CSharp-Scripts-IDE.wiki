[Українська](API-UO-PauseResumeScript) · [Русский](RU-API-UO-PauseResumeScript) · [English](EN-API-UO-PauseResumeScript) · [Deutsch](DE-API-UO-PauseResumeScript) · [Français](FR-API-UO-PauseResumeScript) · [Italiano](IT-API-UO-PauseResumeScript) · [Español](ES-API-UO-PauseResumeScript) · [繁體中文](ZH-TW-API-UO-PauseResumeScript) · [日本語](JA-API-UO-PauseResumeScript) · [한국어](KO-API-UO-PauseResumeScript)

# UO.PauseResumeScript

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.PauseResumeScript(object? scriptIndex);
```

Alterna la pausa manual de una ejecución activa. Úselo para detener temporalmente la minería u otro procedimiento sin perder su progreso actual.

## Parámetros

- `scriptIndex` - Obligatorio ScriptIndex - índice de lanzamiento actual: 0 significa el primero, luego 1, 2... Consíguelo a través de GetScriptsList; no es serial, el nombre del archivo y no el resultado StartScript. Un índice negativo/faltante no cambia nada.

## Valor devuelto

void: sin valor de retorno. No compares la llamada con true/1. Verifique la condición leyendo por separado GetScriptState; el resultado de dicha lectura es 0 (sin inicio), 1 (en funcionamiento), 2 (pausa).

## Comportamiento

- Funciona sólo con ejecuciones de la sesión actual. Una pestaña abierta sin ejecución no es un inicio activo. La detención no elimina el archivo original ni desconecta la conexión al servidor.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.
- Este es un cambio, no un comando de "continuar siempre". Las pausas manuales y automáticas son independientes: cambiar a manual no elimina la pausa por interrupción de la conexión. El código 2 no explica el motivo de la pausa. Si detiene su propio lanzamiento de esta manera, no podrá realizar la siguiente llamada para continuarlo; reanudar desde IDE/manager u otro script.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.PauseResumeScript(index); break; }
```

### 1. Alternar pausa por nombre - guión directo

**Parámetros y flujo de ejecución:**

- MineOre es un ejemplo del nombre para mostrar de un procedimiento que ya se está ejecutando. FindNamedRun devuelve el primer índice coincidente o -1. Llamada desde otro controlador; llamar nuevamente cambia la pausa manual.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.PauseResumeScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Pausar un inicio en ejecución: función de script

**Parámetros y flujo de ejecución:**

- Verificar == 1 limita la acción a un disparador en ejecución. El valor 2 no se utiliza como indicación de "pausa manual clara" porque puede indicar que no hay comunicación.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 1))
        {
            UO.PauseResumeScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Seleccione ejecutar por archivo - clase de script

**Parámetros y flujo de ejecución:**

- Reemplaza la ruta absoluta por la tuya. FindFileRun compara rutas sin distinguir entre mayúsculas y minúsculas y devuelve la primera ejecución de este archivo; Se pueden ejecutar varios procedimientos en un solo archivo.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.PauseResumeScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

### `UO.PauseResumeScript(scriptIndex)` — `UO.PauseResumeScript(Any)`

**Parámetros:** `scriptIndex` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-ee0180e0a4ce62fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`](ES-Runtime-Helpers-E#helper-eb45b6d1694177c2): `bridge.PauseResumeScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "pauseresumescript": bridge.PauseResumeScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
