[Українська](API-UO-ClearChatUserIgnore) · [Русский](RU-API-UO-ClearChatUserIgnore) · [English](EN-API-UO-ClearChatUserIgnore) · [Deutsch](DE-API-UO-ClearChatUserIgnore) · [Français](FR-API-UO-ClearChatUserIgnore) · [Italiano](IT-API-UO-ClearChatUserIgnore) · [Español](ES-API-UO-ClearChatUserIgnore) · [繁體中文](ZH-TW-API-UO-ClearChatUserIgnore) · [日本語](JA-API-UO-ClearChatUserIgnore) · [한국어](KO-API-UO-ClearChatUserIgnore)

# UO.ClearChatUserIgnore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ClearChatUserIgnore();
```

Elimina todos los filtros de nombre del remitente que no distinguen entre mayúsculas y minúsculas JournalManager.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- La eliminación de filtros no elimina las entradas del historial ni cancela los filtros de texto AddJournalIgnore.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina todos los filtros de nombre del remitente que no distinguen entre mayúsculas y minúsculas JournalManager.

```csharp
UO.ClearChatUserIgnore();
```

### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Vuelva a habilitar la visualización de mensajes en nombre del Proveedor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```
