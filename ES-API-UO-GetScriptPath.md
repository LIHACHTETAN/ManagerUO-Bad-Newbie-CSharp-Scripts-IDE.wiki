[Українська](API-UO-GetScriptPath) · [Русский](RU-API-UO-GetScriptPath) · [English](EN-API-UO-GetScriptPath) · [Deutsch](DE-API-UO-GetScriptPath) · [Français](FR-API-UO-GetScriptPath) · [Italiano](IT-API-UO-GetScriptPath) · [Español](ES-API-UO-GetScriptPath) · [繁體中文](ZH-TW-API-UO-GetScriptPath) · [日本語](JA-API-UO-GetScriptPath) · [한국어](KO-API-UO-GetScriptPath)

# UO.GetScriptPath

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetScriptPath(object? arg0);
```

Lee la ruta del archivo fuente de inicio activo.

## Parámetros

- `ScriptIndex` - Obligatorio ScriptIndex - número entero, índice desde cero desde nuevo GetScriptsList. Para un índice negativo o faltante, se devuelve el resultado vacío/desconocido descrito. No pase serial del tema, el nombre del procedimiento, o ID del lanzamiento de IDE.

## Valor devuelto

string: ruta guardada del archivo fuente o "" si no hay índice. Al ejecutar el archivo, esta suele ser la ruta completa; Es posible que el comando o la fuente no tenga un archivo normal en la memoria.

## Comportamiento

- Se tienen en cuenta los lanzamientos en ejecución y en pausa; Se excluyen aquellos completados y que hayan recibido una solicitud de cancelación. Un script en ejecución generalmente se tiene en cuenta a sí mismo. Simplemente cargar la pestaña IDE no se considera un inicio.
- Los índices son las posiciones actuales en orden de inicio. Iniciar/detener guiones puede cambiar de posición. Diferentes llamadas no forman una instantánea atómica común; Vuelva a leer la lista antes del siguiente comando de control.
- GetScriptsList da los índices, GetScriptsCount la cantidad, GetScriptState el código de tres estados. No sustituya uno por otro ni trate ningún resultado distinto de cero como el valor de true.
- ScriptIndex=0 selecciona la primera ejecución actual. El resultado indica su fuente; el comando no abre, guarda ni ejecuta este archivo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Primera convocatoria y resultado - guión directo

**Parámetros y flujo de ejecución:**

- Ejecute el script C# proporcionado. El número 0, donde se pasa, denota el índice; Los paréntesis vacíos significan que no hay argumentos. El texto Print es solo un mensaje de ejemplo.
- ScriptIndex=0 selecciona la primera ejecución actual. El resultado indica su fuente; el comando no abre, guarda ni ejecuta este archivo.
- string: ruta guardada del archivo fuente o "" si no hay índice. Al ejecutar el archivo, esta suele ser la ruta completa; Es posible que el comando o la fuente no tenga un archivo normal en la memoria.
- Obligatorio ScriptIndex es un número entero, índice desde cero del nuevo GetScriptsList. Para un índice negativo o faltante, se devuelve el resultado vacío/desconocido descrito. No pase serial del elemento, el nombre del procedimiento o ID del lanzamiento desde IDE.

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Uso en un bucle o condición: función de script

**Parámetros y flujo de ejecución:**

- Este es un ejemplo específico de uso compartido de comandos. La indexación de matrices comienza desde cero; Comprueba la longitud antes de manipularlo. UO.Wait(250), donde se usa, espera 250 milisegundos.
- ScriptIndex=0 selecciona la primera ejecución actual. El resultado indica su fuente; el comando no abre, guarda ni ejecuta este archivo.
- string: ruta guardada del archivo fuente o "" si no hay índice. Al ejecutar el archivo, esta suele ser la ruta completa; Es posible que el comando o la fuente no tenga un archivo normal en la memoria.
- Obligatorio ScriptIndex es un número entero, índice desde cero del nuevo GetScriptsList. Para un índice negativo o faltante, se devuelve el resultado vacío/desconocido descrito. No pase serial del elemento, el nombre del procedimiento o ID del lanzamiento desde IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Debajo de Main está la función completa. Sus parámetros y resultados se explican por separado del comando API que llama.
- ReadScriptPath sustituye el parámetro de reserva solo si la ruta está vacía. Esta es una función separada y no una nueva sobrecarga de GetScriptPath.
- string: ruta guardada del archivo fuente o "" si no hay índice. Al ejecutar el archivo, esta suele ser la ruta completa; Es posible que el comando o la fuente no tenga un archivo normal en la memoria.
- Obligatorio ScriptIndex es un número entero, índice desde cero del nuevo GetScriptsList. Para un índice negativo o faltante, se devuelve el resultado vacío/desconocido descrito. No pase serial del elemento, el nombre del procedimiento o ID del lanzamiento desde IDE.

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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
