[Українська](API-UO-WarMode) · [Русский](RU-API-UO-WarMode) · [English](EN-API-UO-WarMode) · [Deutsch](DE-API-UO-WarMode) · [Français](FR-API-UO-WarMode) · [Italiano](IT-API-UO-WarMode) · [Español](ES-API-UO-WarMode) · [繁體中文](ZH-TW-API-UO-WarMode) · [日本語](JA-API-UO-WarMode) · [한국어](KO-API-UO-WarMode)

# UO.WarMode

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

Lee o consulta el modo de combate del personaje.

## Parámetros

- `mode` - Opcional int: 0 lo deshabilita, cualquier valor distinto de cero lo habilita. El formulario sin argumentos solo lee.

## Valor devuelto

Sin argumentos Bandera numérica int: 1 - Jugador actual en modo combate, 0 - modo pacífico/sin jugador. Con el modo - null, no hay resultado.

## Comportamiento

- WarMode() lee Player.InWarMode localmente. WarMode(modo) llama a GameActions.ToggleWarMode con el modo seleccionado; sin Jugador la solicitud no se ejecuta.
- No asigne el resultado de un formulario con un argumento a una variable. La relectura inmediata no es una confirmación en línea.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee o consulta el modo de combate del personaje.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- WarMode() lee Player.InWarMode localmente. WarMode(modo) llama a GameActions.ToggleWarMode con el modo seleccionado; sin Jugador la solicitud no se ejecuta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No asigne el resultado de un formulario con un argumento a una variable. La relectura inmediata no es una confirmación en línea.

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```
