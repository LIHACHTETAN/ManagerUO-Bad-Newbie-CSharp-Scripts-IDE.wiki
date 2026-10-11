[Українська](API-UO-FilterSpeech) · [Русский](RU-API-UO-FilterSpeech) · [English](EN-API-UO-FilterSpeech) · [Deutsch](DE-API-UO-FilterSpeech) · [Français](FR-API-UO-FilterSpeech) · [Italiano](IT-API-UO-FilterSpeech) · [Español](ES-API-UO-FilterSpeech) · [繁體中文](ZH-TW-API-UO-FilterSpeech) · [日本語](JA-API-UO-FilterSpeech) · [한국어](KO-API-UO-FilterSpeech)

# UO.FilterSpeech

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? arg0);
```

Habilita o deshabilita el filtro de voz del cliente.

## Parámetros

- `enabled` — Valor opcional: sin argumento, el filtro está activado; 0 se apaga, int distinto de cero se enciende.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Escribe el indicador normalizado en el estado de tiempo de ejecución y lo pasa al administrador. El filtro afecta el procesamiento del cliente; los eventos del servidor y otras configuraciones de registro permanecen separados.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Habilitar sin argumento - script directo

**Parámetros y flujo de ejecución:**

- Un número cero de argumentos significa incluir, no leer.

```csharp
UO.FilterSpeech();
```

### 2. Apagar - función de script

**Parámetros y flujo de ejecución:**

- Un 0 explícito desactiva el filtro del cliente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterSpeech(0);
    return null;
}
```

### 3. Activar y luego desactivar: clase de script

**Parámetros y flujo de ejecución:**

- El filtro se enciende y claramente vuelve al estado apagado.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```
