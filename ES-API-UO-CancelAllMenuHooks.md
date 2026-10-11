[Українська](API-UO-CancelAllMenuHooks) · [Русский](RU-API-UO-CancelAllMenuHooks) · [English](EN-API-UO-CancelAllMenuHooks) · [Deutsch](DE-API-UO-CancelAllMenuHooks) · [Français](FR-API-UO-CancelAllMenuHooks) · [Italiano](IT-API-UO-CancelAllMenuHooks) · [Español](ES-API-UO-CancelAllMenuHooks) · [繁體中文](ZH-TW-API-UO-CancelAllMenuHooks) · [日本語](JA-API-UO-CancelAllMenuHooks) · [한국어](KO-API-UO-CancelAllMenuHooks)

# UO.CancelAllMenuHooks

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.CancelAllMenuHooks();
```

Elimina todos los enlaces automáticos registrados de los menús antiguos del servidor cliente.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Llama al administrador ClearMenuHooks. Se eliminan las reglas de selección únicas y persistentes, incluidas AutoMenu y WaitMenu. Este comando no cierra los menús ya abiertos; CloseMenu se utiliza para esto.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Eliminar todos los ganchos: script directo

**Parámetros y flujo de ejecución:**

- La eliminación se aplica a todo el conjunto de enlaces del menú del cliente.

```csharp
UO.CancelAllMenuHooks();
```

### 2. Restringir acción AutoMenu - función de script

**Parámetros y flujo de ejecución:**

- El anzuelo se retira inmediatamente; Los menús futuros coincidentes ya no se seleccionan automáticamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

### 3. Detener la selección automática y cerrar el menú - clase de script

**Parámetros y flujo de ejecución:**

- El primer comando elimina los ganchos; el segundo cancela por separado los menús antiguos abiertos.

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```
