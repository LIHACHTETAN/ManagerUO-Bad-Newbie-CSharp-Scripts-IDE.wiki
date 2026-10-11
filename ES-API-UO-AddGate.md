[Українська](API-UO-AddGate) · [Русский](RU-API-UO-AddGate) · [English](EN-API-UO-AddGate) · [Deutsch](DE-API-UO-AddGate) · [Français](FR-API-UO-AddGate) · [Italiano](IT-API-UO-AddGate) · [Español](ES-API-UO-AddGate) · [繁體中文](ZH-TW-API-UO-AddGate) · [日本語](JA-API-UO-AddGate) · [한국어](KO-API-UO-AddGate)

# UO.AddGate

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddGate(object? arg0);
```

## Parámetros

- `bookSerial` es un valor de identificador que el script compatible guarda como una entrada de lista heredada. En el tiempo de ejecución actual, el valor se serializa en una cadena; El comando no verifica la existencia de un objeto en el mundo.

## Valor devuelto

`void`. El equipo no confirma la disponibilidad del libro ni la creación del portal del juego.

## Comportamiento

- El valor se agrega a la lista `AddGate` del estado de ejecución actual. En ClassicUO, esta lista de compatibilidad no activa una acción de juego y no tiene un captador público documentado para leer.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Guarde la identificación como datos heredados sin abrir la puerta. - guión directo

**Parámetros y flujo de ejecución:**

- Guarde la identificación como datos heredados sin abrir la puerta.

```csharp
UO.AddGate("0x40012345");
```

### 2. Utilice el valor de la cadena pasada a un script compatible. - función de guión

**Parámetros y flujo de ejecución:**

- Utilice el valor de la cadena pasada a un script compatible.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

### 3. Escriba el valor en la lista de tiempo de ejecución AddGate. - clase de guión

**Parámetros y flujo de ejecución:**

- Escriba el valor en la lista de tiempo de ejecución AddGate.
- La llamada almacena datos de compatibilidad; No usa el libro en el mundo.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```
