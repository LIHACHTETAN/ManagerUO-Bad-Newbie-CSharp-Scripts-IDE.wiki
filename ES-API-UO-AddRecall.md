[Українська](API-UO-AddRecall) · [Русский](RU-API-UO-AddRecall) · [English](EN-API-UO-AddRecall) · [Deutsch](DE-API-UO-AddRecall) · [Français](FR-API-UO-AddRecall) · [Italiano](IT-API-UO-AddRecall) · [Español](ES-API-UO-AddRecall) · [繁體中文](ZH-TW-API-UO-AddRecall) · [日本語](JA-API-UO-AddRecall) · [한국어](KO-API-UO-AddRecall)

# UO.AddRecall

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddRecall(object? arg0);
```

## Parámetros

- `bookSerial` es un valor de identificador que el script compatible guarda como una entrada de lista heredada. Runtime serializa el valor pasado en una cadena.

## Valor devuelto

`void`. La llamada no arroja resultado y no confirma la presencia del libro.

## Comportamiento

- El valor se agrega a la lista `AddRecall` del estado de ejecución actual. En ClassicUO, esta lista de compatibilidad en sí misma no envía comandos del juego y no tiene un captador público documentado para leer.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Guarde el valor como datos de compatibilidad, no ejecute Recall. - guión directo

**Parámetros y flujo de ejecución:**

- Guarde el valor como datos de compatibilidad, no ejecute Recall.

```csharp
UO.AddRecall("0x40012345");
```

### 2. Pase el identificador a través de una variable de cadena. - función de guión

**Parámetros y flujo de ejecución:**

- Pase el identificador a través de una variable de cadena.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

### 3. Cada llamada agrega una entrada separada a AddRecall del tiempo de ejecución actual. - clase de guión

**Parámetros y flujo de ejecución:**

- Cada llamada agrega una entrada separada a AddRecall del tiempo de ejecución actual.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```
