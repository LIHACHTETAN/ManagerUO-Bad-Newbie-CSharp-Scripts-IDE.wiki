[Українська](API-UO-AddStep) · [Русский](RU-API-UO-AddStep) · [English](EN-API-UO-AddStep) · [Deutsch](DE-API-UO-AddStep) · [Français](FR-API-UO-AddStep) · [Italiano](IT-API-UO-AddStep) · [Español](ES-API-UO-AddStep) · [繁體中文](ZH-TW-API-UO-AddStep) · [日本語](JA-API-UO-AddStep) · [한국어](KO-API-UO-AddStep)

# UO.AddStep

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddStep(object? arg0);
```

## Parámetros

- `directions` es el valor que el tiempo de ejecución convierte en texto y agrega a la lista de compatibilidad `AddStep`. La dirección en sí no es interpretable.

## Valor devuelto

`void`. La llamada no devuelve un valor y no confirma el movimiento.

## Comportamiento

- Cada llamada agrega una representación de cadena del argumento a la lista `AddStep` del estado de ejecución actual. Esta entrada heredada no envía un comando de movimiento y no tiene un captador público en la implementación actual.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Escriba el valor en la lista heredada; el personaje no se mueve. - guión directo

**Parámetros y flujo de ejecución:**

- Escriba el valor en la lista heredada; el personaje no se mueve.

```csharp
UO.AddStep(2);
```

### 2. Pasar valor de texto: se almacena como un registro en lugar de ejecutarse como una dirección. - función de guión

**Parámetros y flujo de ejecución:**

- Pasar valor de texto: se almacena como un registro en lugar de ejecutarse como una dirección.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

### 3. Cada llamada agrega una entrada separada a AddStep del tiempo de ejecución actual. - clase de guión

**Parámetros y flujo de ejecución:**

- Cada llamada agrega una entrada separada a AddStep del tiempo de ejecución actual.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```
