[Українська](API-UO-DropDelay) · [Русский](RU-API-UO-DropDelay) · [English](EN-API-UO-DropDelay) · [Deutsch](DE-API-UO-DropDelay) · [Français](FR-API-UO-DropDelay) · [Italiano](IT-API-UO-DropDelay) · [Español](ES-API-UO-DropDelay) · [繁體中文](ZH-TW-API-UO-DropDelay) · [日本語](JA-API-UO-DropDelay) · [한국어](KO-API-UO-DropDelay)

# UO.DropDelay

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

Lee o cambia el retraso de tiempo de ejecución GrabDelay utilizado por las transferencias de artículos.

## Parámetros

- `value` — Retraso opcional en milisegundos; límites del puente a 50..10000.

## Valor devuelto

Sin argumento int con GrabDelay actual. El formulario de entrada devuelve null, aunque los metadatos de ambos formularios contienen object?.

## Comportamiento

- SetDropDelay y GetDropDelay utilizan Estado. GrabDelay. La configuración especifica el retraso de las transferencias por parte del cliente, en lugar de la confirmación de su finalización por parte del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Retraso de lectura: guión directo

**Parámetros y flujo de ejecución:**

- La lectura devuelve milisegundos.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

### 2. Establecer retraso: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La entrada establece 250 ms.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DropDelay(250);
    return null;
}
```

### 3. Borde inferior - Clase de script

**Parámetros y flujo de ejecución:**

- El cero se limita a 50 ms, después de lo cual se restaura a su valor anterior.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```
