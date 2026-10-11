[Українська](API-UO-Bow) · [Русский](RU-API-UO-Bow) · [English](EN-API-UO-Bow) · [Deutsch](DE-API-UO-Bow) · [Français](FR-API-UO-Bow) · [Italiano](IT-API-UO-Bow) · [Español](ES-API-UO-Bow) · [繁體中文](ZH-TW-API-UO-Bow) · [日本語](JA-API-UO-Bow) · [한국어](KO-API-UO-Bow)

# UO.Bow

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Bow();
```

Envía la acción del personaje del arco a través de GameActions.EmoteAction.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Esta es la animación/acción del personaje. El comando no devuelve una confirmación del servidor y no espera a que finalice la animación.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Arco - guión directo

**Parámetros y flujo de ejecución:**

- Envía una reverencia.

```csharp
UO.Bow();
```

### 2. Arco al conectar - función de script

**Parámetros y flujo de ejecución:**

- La verificación de la conexión precede al envío de la acción.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Hola procedimiento - Clase de script

**Parámetros y flujo de ejecución:**

- El procedimiento completamente declarado envía la misma acción.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```
