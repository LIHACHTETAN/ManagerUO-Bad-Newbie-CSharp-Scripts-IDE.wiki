[Українська](API-UO-PartyCanLootMe) · [Русский](RU-API-UO-PartyCanLootMe) · [English](EN-API-UO-PartyCanLootMe) · [Deutsch](DE-API-UO-PartyCanLootMe) · [Français](FR-API-UO-PartyCanLootMe) · [Italiano](IT-API-UO-PartyCanLootMe) · [Español](ES-API-UO-PartyCanLootMe) · [繁體中文](ZH-TW-API-UO-PartyCanLootMe) · [日本語](JA-API-UO-PartyCanLootMe) · [한국어](KO-API-UO-PartyCanLootMe)

# UO.PartyCanLootMe

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.PartyCanLootMe(object? arg0);
```

Cambia si los miembros del grupo pueden quitar objetos de un cadáver.

## Parámetros

- `Value` - 0 se apaga; cualquier número entero distinto de cero incluye.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartyCanLoot configura localmente Party.CanLoot y llama a RequestPartyLootState (habilitado). El valor distinto de cero se activa, 0 se desactiva. El servidor todavía verifica las reglas.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia si los miembros del grupo pueden quitar objetos de un cadáver.

```csharp
UO.PartyCanLootMe(1);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- PartyCanLoot configura localmente Party.CanLoot y llama a RequestPartyLootState (habilitado). El valor distinto de cero se activa, 0 se desactiva. El servidor todavía verifica las reglas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```
