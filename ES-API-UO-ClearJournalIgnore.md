[Українська](API-UO-ClearJournalIgnore) · [Русский](RU-API-UO-ClearJournalIgnore) · [English](EN-API-UO-ClearJournalIgnore) · [Deutsch](DE-API-UO-ClearJournalIgnore) · [Français](FR-API-UO-ClearJournalIgnore) · [Italiano](IT-API-UO-ClearJournalIgnore) · [Español](ES-API-UO-ClearJournalIgnore) · [繁體中文](ZH-TW-API-UO-ClearJournalIgnore) · [日本語](JA-API-UO-ClearJournalIgnore) · [한국어](KO-API-UO-ClearJournalIgnore)

# UO.ClearJournalIgnore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ClearJournalIgnore();
```

Elimina todos los filtros de texto JournalManager.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- La eliminación de filtros no elimina el historial ni cancela los filtros de nombre AddChatUserIgnore.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina todos los filtros de texto JournalManager.

```csharp
UO.ClearJournalIgnore();
```

### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Permita que el texto "Ves" se muestre nuevamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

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
        UO.ClearJournalIgnore();
        UO.ClearJournalIgnore();
        return null;
    }
}
```
