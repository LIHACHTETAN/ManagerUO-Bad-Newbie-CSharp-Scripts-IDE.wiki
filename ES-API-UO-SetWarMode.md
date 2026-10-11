[Українська](API-UO-SetWarMode) · [Русский](RU-API-UO-SetWarMode) · [English](EN-API-UO-SetWarMode) · [Deutsch](DE-API-UO-SetWarMode) · [Français](FR-API-UO-SetWarMode) · [Italiano](IT-API-UO-SetWarMode) · [Español](ES-API-UO-SetWarMode) · [繁體中文](ZH-TW-API-UO-SetWarMode) · [日本語](JA-API-UO-SetWarMode) · [한국어](KO-API-UO-SetWarMode)

# UO.SetWarMode

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetWarMode(object? arg0);
```

Solicita el modo combate o pacífico del personaje.

## Parámetros

- `Value` - 0 - modo pacífico; cualquier número entero distinto de cero es el modo de combate.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- WarMode pasa el modo a GameActions.ToggleWarMode: 0 lo deshabilita, cualquier valor distinto de cero lo habilita. Sin Jugador no hay acción.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita el modo combate o pacífico del personaje.

```csharp
UO.SetWarMode(1);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- WarMode pasa el modo a GameActions.ToggleWarMode: 0 lo deshabilita, cualquier valor distinto de cero lo habilita. Sin Jugador no hay acción.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetWarMode(0);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetWarMode(mode);
    }
}
```
