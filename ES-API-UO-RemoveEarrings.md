[Українська](API-UO-RemoveEarrings) · [Русский](RU-API-UO-RemoveEarrings) · [English](EN-API-UO-RemoveEarrings) · [Deutsch](DE-API-UO-RemoveEarrings) · [Français](FR-API-UO-RemoveEarrings) · [Italiano](IT-API-UO-RemoveEarrings) · [Español](ES-API-UO-RemoveEarrings) · [繁體中文](ZH-TW-API-UO-RemoveEarrings) · [日本語](JA-API-UO-RemoveEarrings) · [한국어](KO-API-UO-RemoveEarrings)

# UO.RemoveEarrings

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.RemoveEarrings();
```

Solicita la eliminación de un elemento de la capa Oreja.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a Unequip("Oído"). ConvertLayer selecciona la capa numérica, puente. Unequip solicita la transferencia a la mochila.
- El resultado del Unequip (1/0) interno del comando heredado se descarta; llamar en una línea separada. Si no hay ningún artículo/mochila, es posible que la solicitud no se ejecute. La verificación ObjAtLayer después de la llamada solo lee el estado local.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita la eliminación de un elemento de la capa Oreja.

```csharp
UO.RemoveEarrings();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias llama a Unequip("Oído"). ConvertLayer selecciona la capa numérica, puente. Unequip solicita la transferencia a la mochila.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ear"));
    UO.RemoveEarrings();
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El resultado del Unequip (1/0) interno del comando heredado se descarta; llamar en una línea separada. Si no hay ningún artículo/mochila, es posible que la solicitud no se ejecute. La verificación ObjAtLayer después de la llamada solo lee el estado local.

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
        UO.RemoveEarrings();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ear"));
        return null;
    }
}
```
