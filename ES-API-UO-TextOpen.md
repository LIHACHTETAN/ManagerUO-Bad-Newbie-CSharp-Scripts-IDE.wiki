[Українська](API-UO-TextOpen) · [Русский](RU-API-UO-TextOpen) · [English](EN-API-UO-TextOpen) · [Deutsch](DE-API-UO-TextOpen) · [Français](FR-API-UO-TextOpen) · [Italiano](IT-API-UO-TextOpen) · [Español](ES-API-UO-TextOpen) · [繁體中文](ZH-TW-API-UO-TextOpen) · [日本語](JA-API-UO-TextOpen) · [한국어](KO-API-UO-TextOpen)

# UO.TextOpen

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.TextOpen();
```

Abre una ventana de texto local.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Almacena _textWindowOpen=true y llama a YokoTextWindowGump.Show con la _textWindow actual. El búfer no se borra; La reapertura muestra las filas acumuladas.
- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Abre una ventana de texto local.

```csharp
UO.TextOpen();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Almacena _textWindowOpen=true y llama a YokoTextWindowGump.Show con la _textWindow actual. El búfer no se borra; La reapertura muestra las filas acumuladas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```
