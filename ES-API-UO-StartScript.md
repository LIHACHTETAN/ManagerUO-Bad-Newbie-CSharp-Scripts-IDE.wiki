[Українська](API-UO-StartScript) · [Русский](RU-API-UO-StartScript) · [English](EN-API-UO-StartScript) · [Deutsch](DE-API-UO-StartScript) · [Français](FR-API-UO-StartScript) · [Italiano](IT-API-UO-StartScript) · [Español](ES-API-UO-StartScript) · [繁體中文](ZH-TW-API-UO-StartScript) · [日本語](JA-API-UO-StartScript) · [한국어](KO-API-UO-StartScript)

# UO.StartScript

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.StartScript(object? arg0);
```

## Parámetros

## Valor devuelto

int: número de ejecuciones activas desde la ejecución aceptada; 65535 (0xFFFF) = error de inicio. Este no es el índice del nuevo script, ni es un bool, ni es el resultado de su finalización.

## Comportamiento

- Se tienen en cuenta los lanzamientos en ejecución y en pausa; Se excluyen aquellos completados y que hayan recibido una solicitud de cancelación. Un script en ejecución generalmente se tiene en cuenta a sí mismo. Simplemente cargar la pestaña IDE no se considera un inicio.
- Los índices son las posiciones actuales en orden de inicio. Iniciar/detener guiones puede cambiar de posición. Diferentes llamadas no forman una instantánea atómica común; Vuelva a leer la lista antes del siguiente comando de control.
- GetScriptsList da los índices, GetScriptsCount la cantidad, GetScriptState el código de tres estados. No sustituya uno por otro ni trate ningún resultado distinto de cero como el valor de true.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Primera convocatoria y resultado - guión directo

**Parámetros y flujo de ejecución:**

- Ejecute el script C# proporcionado. El número 0, donde se pasa, denota el índice; Los paréntesis vacíos significan que no hay argumentos. El texto Print es solo un mensaje de ejemplo.
- Antes de los ejemplos, cree por separado los archivos Worker.csx especificados. Una ruta no válida/inaccesible, una ruta principal inapropiada, un C# deshabilitado o una ejecución paralela deshabilitada resultarán en una falla. Si la ejecución anterior aún está detenida, es posible realizar un reintento retrasado; aceptar el inicio no significa completarlo. Es posible que finalice un breve guión antes de leer la cantidad devuelta.
- int: número de ejecuciones activas desde la ejecución aceptada; 65535 (0xFFFF) = error de inicio. Este no es el índice del nuevo script, ni es un bool, ni es el resultado de su finalización.
- Obligatorio ScriptPath es una cadena. La ruta relativa comienza en la carpeta AutoLoad de este cliente; El camino absoluto es aceptable. Encierre los caminos con espacios entre comillas. Necesita .csx con un código de nivel superior o un .cs/.csproj normal con un punto de entrada compatible C#.

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Uso en un bucle o condición: función de script

**Parámetros y flujo de ejecución:**

- Este es un ejemplo específico de uso compartido de comandos. La indexación de matrices comienza desde cero; Comprueba la longitud antes de manipularlo. UO.Wait(250), donde se usa, espera 250 milisegundos.
- Antes de los ejemplos, cree por separado los archivos Worker.csx especificados. Una ruta no válida/inaccesible, una ruta principal inapropiada, un C# deshabilitado o una ejecución paralela deshabilitada resultarán en una falla. Si la ejecución anterior aún está detenida, es posible realizar un reintento retrasado; aceptar el inicio no significa completarlo. Es posible que finalice un breve guión antes de leer la cantidad devuelta.
- int: número de ejecuciones activas desde la ejecución aceptada; 65535 (0xFFFF) = error de inicio. Este no es el índice del nuevo script, ni es un bool, ni es el resultado de su finalización.
- Obligatorio ScriptPath es una cadena. La ruta relativa comienza en la carpeta AutoLoad de este cliente; El camino absoluto es aceptable. Encierre los caminos con espacios entre comillas. Necesita .csx con un código de nivel superior o un .cs/.csproj normal con un punto de entrada compatible C#.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Debajo de Main está la función completa. Sus parámetros y resultados se explican por separado del comando API que llama.
- TryStartCSharp compara el resultado con 65535 y devuelve true/false. No espera a que se complete y no convierte la cantidad en un índice.
- int: número de ejecuciones activas desde la ejecución aceptada; 65535 (0xFFFF) = error de inicio. Este no es el índice del nuevo script, ni es un bool, ni es el resultado de su finalización.
- Obligatorio ScriptPath es una cadena. La ruta relativa comienza en la carpeta AutoLoad de este cliente; El camino absoluto es aceptable. Encierre los caminos con espacios entre comillas. Necesita .csx con un código de nivel superior o un .cs/.csproj normal con un punto de entrada compatible C#.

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
