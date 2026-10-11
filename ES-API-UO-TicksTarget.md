[Українська](API-UO-TicksTarget) · [Русский](RU-API-UO-TicksTarget) · [English](EN-API-UO-TicksTarget) · [Deutsch](DE-API-UO-TicksTarget) · [Français](FR-API-UO-TicksTarget) · [Italiano](IT-API-UO-TicksTarget) · [Español](ES-API-UO-TicksTarget) · [繁體中文](ZH-TW-API-UO-TicksTarget) · [日本語](JA-API-UO-TicksTarget) · [한국어](KO-API-UO-TicksTarget)

# UO.TicksTarget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.TicksTarget();
```

Lee la última marca de tiempo de aprovisionamiento del objetivo a través de WaitTargetObject/WaitTargetTile y sus shells de llamada.

## Parámetros

No hay parámetros.

## Valor devuelto

int: el valor de UO.Timer en el momento de la preparación, en décimas de segundo desde el inicio del tiempo de ejecución. Antes del primer entrenamiento de este tipo: 0. Esta es una marca, no una duración de espera, ni un milisegundo, ni un objetivo ID.

## Comportamiento

- Inmediato TargetToObject/TargetToTile/TargetToXYZ no prepara la cola y no actualiza esta marca.
- Algunos comandos de búsqueda envían la respuesta directamente a través del puente; TicksTarget no es la hora universal de ningún cambio de objetivo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Recuerda el momento de preparación - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; WaitTargetSelf actualiza la elevación.
- El sello se mide en décimas de segundo.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

### 2. Calcular el tiempo transcurrido: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- UO.Wait=250 milisegundos.
- Debido a la discreción de la marca, el tiempo transcurrido suele ser 2 o 3 en lugar de 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Asegure el mismo tiempo para serial numérico - clase de escenario

**Parámetros y flujo de ejecución:**

- selfId - int serial de tu personaje.
- La forma numérica actualiza la marca como la forma de cadena; TicksTarget no tiene parámetros.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```
