[Українська](API-UO-AddDir) · [Русский](RU-API-UO-AddDir) · [English](EN-API-UO-AddDir) · [Deutsch](DE-API-UO-AddDir) · [Français](FR-API-UO-AddDir) · [Italiano](IT-API-UO-AddDir) · [Español](ES-API-UO-AddDir) · [繁體中文](ZH-TW-API-UO-AddDir) · [日本語](JA-API-UO-AddDir) · [한국어](KO-API-UO-AddDir)

# UO.AddDir

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddDir(object? arg0);
```

## Parámetros

- `directions` es una cadena guardada en la lista heredada. El significado y el formato del valor dependen del script compatible que lo utilice.

## Valor devuelto

`void`. El asiento añadido no es confirmación del movimiento.

## Comportamiento

- El valor se agrega a la lista `AddDir` del estado de ejecución actual. La llamada en sí no pasa un paquete de movimiento, no mueve el personaje y no tiene un captador público documentado para leer esta lista.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Guarde la dirección como una entrada compatible con legado sin mover el personaje. - guión directo

**Parámetros y flujo de ejecución:**

- Guarde la dirección como una entrada compatible con legado sin mover el personaje.

```csharp
UO.AddDir("E");
```

### 2. Pase el valor de la variable a la lista heredada AddDir. - función de guión

**Parámetros y flujo de ejecución:**

- Pase el valor de la variable a la lista heredada AddDir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

### 3. Cada llamada agrega otra entrada de cadena al estado de ejecución. - clase de guión

**Parámetros y flujo de ejecución:**

- Cada llamada agrega otra entrada de cadena al estado de ejecución.
- El procedimiento auxiliar tampoco envía un comando de movimiento.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```
