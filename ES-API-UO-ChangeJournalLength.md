[Українська](API-UO-ChangeJournalLength) · [Русский](RU-API-UO-ChangeJournalLength) · [English](EN-API-UO-ChangeJournalLength) · [Deutsch](DE-API-UO-ChangeJournalLength) · [Français](FR-API-UO-ChangeJournalLength) · [Italiano](IT-API-UO-ChangeJournalLength) · [Español](ES-API-UO-ChangeJournalLength) · [繁體中文](ZH-TW-API-UO-ChangeJournalLength) · [日本語](JA-API-UO-ChangeJournalLength) · [한국어](KO-API-UO-ChangeJournalLength)

# UO.ChangeJournalLength

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ChangeJournalLength(object? arg0);
```

Cambia el límite del historial de registro del cliente que se conserva.

## Parámetros

- `newLength` — Número de registros para convertir a int. Límites de tiempo de ejecución a continuación a 1; JournalManager límites desde arriba Constantes.MAX_JOURNAL_HISTORY_COUNT.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Guarda el estado.JournalLength, luego llama a SetJournalLength. JournalManager reduce el historial existente eliminando las entradas más antiguas hasta un nuevo límite. Las entradas filtradas y la visualización de registros son mecanismos separados.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Historial en registros 100 - guión directo

**Parámetros y flujo de ejecución:**

- El nuevo límite limita la cantidad de registros guardados.

```csharp
UO.ChangeJournalLength(100);
```

### 2. Historial mínimo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Cuando se reduce el límite, se eliminan las entradas antiguas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

### 3. Entrada nula: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El cero se normaliza a 1 en lugar de borrar el registro.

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```
