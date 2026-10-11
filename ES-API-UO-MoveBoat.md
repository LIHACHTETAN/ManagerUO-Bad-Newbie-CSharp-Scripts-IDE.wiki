[Українська](API-UO-MoveBoat) · [Русский](RU-API-UO-MoveBoat) · [English](EN-API-UO-MoveBoat) · [Deutsch](DE-API-UO-MoveBoat) · [Français](FR-API-UO-MoveBoat) · [Italiano](IT-API-UO-MoveBoat) · [Español](ES-API-UO-MoveBoat) · [繁體中文](ZH-TW-API-UO-MoveBoat) · [日本語](JA-API-UO-MoveBoat) · [한국어](KO-API-UO-MoveBoat)

# UO.MoveBoat

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Solicita la dirección y velocidad del barco.

## Parámetros

- `Direction` - int, low 3 bits especifican la dirección 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` - int, limitado a 0..255 y reducido a byte; 0—detener solicitud. Código de protocolo, no velocidad en celdas/segundo.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Puente.MoveBoat llama a BoatMovingManager.MoveRequest((Direction)(dirección&7), abrazadera(velocidad,0,255)). El barco actual y los derechos de control están determinados por el cliente/servidor.
- No mueve al personaje a través de Pathfinder, no espera un paso y no devuelve las coordenadas del barco. El servidor puede rechazar la solicitud.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita la dirección y velocidad del barco.

```csharp
UO.MoveBoat(0, 1);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.MoveBoat llama a BoatMovingManager.MoveRequest((Direction)(dirección&7), abrazadera(velocidad,0,255)). El barco actual y los derechos de control están determinados por el cliente/servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No mueve al personaje a través de Pathfinder, no espera un paso y no devuelve las coordenadas del barco. El servidor puede rechazar la solicitud.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```
