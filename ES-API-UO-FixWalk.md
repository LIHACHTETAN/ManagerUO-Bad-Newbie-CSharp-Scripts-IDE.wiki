[Українська](API-UO-FixWalk) · [Русский](RU-API-UO-FixWalk) · [English](EN-API-UO-FixWalk) · [Deutsch](DE-API-UO-FixWalk) · [Français](FR-API-UO-FixWalk) · [Italiano](IT-API-UO-FixWalk) · [Español](ES-API-UO-FixWalk) · [繁體中文](ZH-TW-API-UO-FixWalk) · [日本語](JA-API-UO-FixWalk) · [한국어](KO-API-UO-FixWalk)

# UO.FixWalk

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.FixWalk();
```

Imprime un aviso de que ClassicUO no requiere el parche de cliente nativo heredado FixWalk.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- La rama ExecuteLegacyManualAlias solo llama a SystemMessage. No corrige el movimiento, la voz, los contenedores ni el protocolo de red.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Aviso de compatibilidad: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- El mensaje describe la falta de necesidad del parche antiguo.

```csharp
UO.FixWalk();
```

### 2. Procedimiento de llamada: función de script

**Parámetros y flujo de ejecución:**

- El procedimiento de compatibilidad no cambia el mundo del juego.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixWalk();
}
```

### 3. Continuación de guión - Clase de guión

**Parámetros y flujo de ejecución:**

- Después del mensaje de diagnóstico, la ejecución continúa.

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
        UO.FixWalk();
        UO.Print("continued");
        return null;
    }
}
```
