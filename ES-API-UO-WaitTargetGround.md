[Українська](API-UO-WaitTargetGround) · [Русский](RU-API-UO-WaitTargetGround) · [English](EN-API-UO-WaitTargetGround) · [Deutsch](DE-API-UO-WaitTargetGround) · [Français](FR-API-UO-WaitTargetGround) · [Italiano](IT-API-UO-WaitTargetGround) · [Español](ES-API-UO-WaitTargetGround) · [繁體中文](ZH-TW-API-UO-WaitTargetGround) · [日本語](JA-API-UO-WaitTargetGround) · [한국어](KO-API-UO-WaitTargetGround)

# UO.WaitTargetGround

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.WaitTargetGround(object? arg0);
void UO.WaitTargetGround(object? arg0, object? arg1);
```

Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

## Parámetros

- `type` - Gráfico/type int, cadena hexadecimal o conjunto denominado type. Este no es un elemento serial.
- `color` - Opcional int hue; predeterminado -1 - cualquier color.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Alcance: ground/selector de contenedor 1 sin búsqueda recursiva. Puente.FindType devuelve el serial encontrado; cuando se llama a serial>0 bridge.WaitTargetObject. Estos métodos no actualizan directamente el tiempo de ejecución TicksTarget.
- Sin elemento: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; El comando no utiliza el elemento encontrado y no espera el cursor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

```csharp
UO.WaitTargetGround("0x0E21");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Alcance: ground/selector de contenedor 1 sin búsqueda recursiva. Puente.FindType devuelve el serial encontrado; cuando se llama a serial>0 bridge.WaitTargetObject. Estos métodos no actualizan directamente el tiempo de ejecución TicksTarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Sin elemento: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; El comando no utiliza el elemento encontrado y no espera el cursor.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
