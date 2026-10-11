[Українська](API-UO-ClearGumpsIgnore) · [Русский](RU-API-UO-ClearGumpsIgnore) · [English](EN-API-UO-ClearGumpsIgnore) · [Deutsch](DE-API-UO-ClearGumpsIgnore) · [Français](FR-API-UO-ClearGumpsIgnore) · [Italiano](IT-API-UO-ClearGumpsIgnore) · [Español](ES-API-UO-ClearGumpsIgnore) · [繁體中文](ZH-TW-API-UO-ClearGumpsIgnore) · [日本語](JA-API-UO-ClearGumpsIgnore) · [한국어](KO-API-UO-ClearGumpsIgnore)

# UO.ClearGumpsIgnore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ClearGumpsIgnore();
```

Borra ambos conjuntos de tiempo de ejecución ignorados de gump ID y gump serial.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- No cierra las ventanas. Después de borrar, GetGumpInfo puede volver a devolver una instantánea del gump previamente ignorado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Borra ambos conjuntos de tiempo de ejecución ignorados de gump ID y gump serial.

```csharp
UO.ClearGumpsIgnore();
```

### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Elimine la regla de ignorar agregada.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```
