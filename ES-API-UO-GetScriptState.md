[Українська](API-UO-GetScriptState) · [Русский](RU-API-UO-GetScriptState) · [English](EN-API-UO-GetScriptState) · [Deutsch](DE-API-UO-GetScriptState) · [Français](FR-API-UO-GetScriptState) · [Italiano](IT-API-UO-GetScriptState) · [Español](ES-API-UO-GetScriptState) · [繁體中文](ZH-TW-API-UO-GetScriptState) · [日本語](JA-API-UO-GetScriptState) · [한국어](KO-API-UO-GetScriptState)

# UO.GetScriptState

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GetScriptState(object? arg0);
```

Lee el estado de ejecución por índice.

## Parámetros

- `ScriptIndex` - Obligatorio ScriptIndex - número entero, índice desde cero desde nuevo GetScriptsList. Para un índice negativo o faltante, se devuelve el resultado vacío/desconocido descrito. No pase serial del tema, el nombre del procedimiento, o ID del lanzamiento de IDE.

## Valor devuelto

int - código de estado: 0 = no/desconocido, 1 = en ejecución, 2 = pausa. Esto no es un bool: compárelo explícitamente con 1 o 2.

## Comportamiento

- Se tienen en cuenta los lanzamientos en ejecución y en pausa; Se excluyen aquellos completados y que hayan recibido una solicitud de cancelación. Un script en ejecución generalmente se tiene en cuenta a sí mismo. Simplemente cargar la pestaña IDE no se considera un inicio.
- Los índices son las posiciones actuales en orden de inicio. Iniciar/detener guiones puede cambiar de posición. Diferentes llamadas no forman una instantánea atómica común; Vuelva a leer la lista antes del siguiente comando de control.
- GetScriptsList da los índices, GetScriptsCount la cantidad, GetScriptState el código de tres estados. No sustituya uno por otro ni trate ningún resultado distinto de cero como el valor de true.
- Se tienen en cuenta la pausa manual/depuración y la pausa de apagado configurada. El estado 1 no garantiza que el script esté consumiendo CPU o recibiendo datos del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Primera convocatoria y resultado - guión directo

**Parámetros y flujo de ejecución:**

- Ejecute el script C# proporcionado. El número 0, donde se pasa, denota el índice; Los paréntesis vacíos significan que no hay argumentos. El texto Print es solo un mensaje de ejemplo.
- Se tienen en cuenta la pausa manual/depuración y la pausa de apagado configurada. El estado 1 no garantiza que el script esté consumiendo CPU o recibiendo datos del servidor.
- int - código de estado: 0 = no/desconocido, 1 = en ejecución, 2 = pausa. Esto no es un bool: compárelo explícitamente con 1 o 2.
- Obligatorio ScriptIndex es un número entero, índice desde cero del nuevo GetScriptsList. Para un índice negativo o faltante, se devuelve el resultado vacío/desconocido descrito. No pase serial del elemento, el nombre del procedimiento o ID del lanzamiento desde IDE.

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

### 2. Uso en un bucle o condición: función de script

**Parámetros y flujo de ejecución:**

- Este es un ejemplo específico de uso compartido de comandos. La indexación de matrices comienza desde cero; Comprueba la longitud antes de manipularlo. UO.Wait(250), donde se usa, espera 250 milisegundos.
- Se tienen en cuenta la pausa manual/depuración y la pausa de apagado configurada. El estado 1 no garantiza que el script esté consumiendo CPU o recibiendo datos del servidor.
- int - código de estado: 0 = no/desconocido, 1 = en ejecución, 2 = pausa. Esto no es un bool: compárelo explícitamente con 1 o 2.
- Obligatorio ScriptIndex es un número entero, índice desde cero del nuevo GetScriptsList. Para un índice negativo o faltante, se devuelve el resultado vacío/desconocido descrito. No pase serial del elemento, el nombre del procedimiento o ID del lanzamiento desde IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Debajo de Main está la función completa. Sus parámetros y resultados se explican por separado del comando API que llama.
- IsScriptActive convierte 1 y 2 en true, y 0 en false. GetScriptState todavía devuelve un código de estado numérico.
- int - código de estado: 0 = no/desconocido, 1 = en ejecución, 2 = pausa. Esto no es un bool: compárelo explícitamente con 1 o 2.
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
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
