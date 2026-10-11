[Українська](API-UO-GetScriptsList) · [Русский](RU-API-UO-GetScriptsList) · [English](EN-API-UO-GetScriptsList) · [Deutsch](DE-API-UO-GetScriptsList) · [Français](FR-API-UO-GetScriptsList) · [Italiano](IT-API-UO-GetScriptsList) · [Español](ES-API-UO-GetScriptsList) · [繁體中文](ZH-TW-API-UO-GetScriptsList) · [日本語](JA-API-UO-GetScriptsList) · [한국어](KO-API-UO-GetScriptsList)

# UO.GetScriptsList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetScriptsList();
```

Devuelve los índices de script numéricos actuales.

## Parámetros

No hay parámetros.

## Valor devuelto

Matriz de int: índices 0..N-1 o una matriz vacía. Los elementos son números, no nombres ni entradas de texto.

## Comportamiento

- Se tienen en cuenta los lanzamientos en ejecución y en pausa; Se excluyen aquellos completados y que hayan recibido una solicitud de cancelación. Un script en ejecución generalmente se tiene en cuenta a sí mismo. Simplemente cargar la pestaña IDE no se considera un inicio.
- Los índices son las posiciones actuales en orden de inicio. Iniciar/detener guiones puede cambiar de posición. Diferentes llamadas no forman una instantánea atómica común; Vuelva a leer la lista antes del siguiente comando de control.
- GetScriptsList da los índices, GetScriptsCount la cantidad, GetScriptState el código de tres estados. No sustituya uno por otro ni trate ningún resultado distinto de cero como el valor de true.
- No hay argumentos. Pase cada número al captador correspondiente del nombre, ruta o estado. La matriz resultante es una instantánea separada; cambiarlo no controla los scripts.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Primera convocatoria y resultado - guión directo

**Parámetros y flujo de ejecución:**

- Ejecute el script C# proporcionado. El número 0, donde se pasa, denota el índice; Los paréntesis vacíos significan que no hay argumentos. El texto Print es solo un mensaje de ejemplo.
- No hay argumentos. Pase cada número al captador correspondiente del nombre, ruta o estado. La matriz resultante es una instantánea separada; cambiarlo no controla los scripts.
- Matriz de int: índices 0..N-1 o una matriz vacía. Los elementos son números, no nombres ni entradas de texto.

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### 2. Uso en un bucle o condición: función de script

**Parámetros y flujo de ejecución:**

- Este es un ejemplo específico de uso compartido de comandos. La indexación de matrices comienza desde cero; Comprueba la longitud antes de manipularlo. UO.Wait(250), donde se usa, espera 250 milisegundos.
- No hay argumentos. Pase cada número al captador correspondiente del nombre, ruta o estado. La matriz resultante es una instantánea separada; cambiarlo no controla los scripts.
- Matriz de int: índices 0..N-1 o una matriz vacía. Los elementos son números, no nombres ni entradas de texto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    if (Truth(ArrayLength(indices) > 0))
    {
        var firstIndex = indices[0];
        UO.Print(UO.GetScriptPath(firstIndex));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Debajo de Main está la función completa. Sus parámetros y resultados se explican por separado del comando API que llama.
- FindNamedScript itera a través de los índices actuales y devuelve la primera coincidencia exacta del nombre para mostrar o -1. Los nombres pueden repetirse y los índices pueden moverse más tarde.
- Matriz de int: índices 0..N-1 o una matriz vacía. Los elementos son números, no nombres ni entradas de texto.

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
        var index = FindNamedScript("Mining");
        if (Truth(index >= 0))
        {
            UO.Print(Convert.ToString(index));
        }
        else
        {
            UO.Print("Name not found");
        }

        return null;
    }

    dynamic FindNamedScript(dynamic wanted)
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
}
```
