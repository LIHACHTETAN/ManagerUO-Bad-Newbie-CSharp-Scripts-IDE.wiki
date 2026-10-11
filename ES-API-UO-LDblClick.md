[Українська](API-UO-LDblClick) · [Русский](RU-API-UO-LDblClick) · [English](EN-API-UO-LDblClick) · [Deutsch](DE-API-UO-LDblClick) · [Français](FR-API-UO-LDblClick) · [Italiano](IT-API-UO-LDblClick) · [Español](ES-API-UO-LDblClick) · [繁體中文](ZH-TW-API-UO-LDblClick) · [日本語](JA-API-UO-LDblClick) · [한국어](KO-API-UO-LDblClick)

# UO.LDblClick

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.LDblClick(object? arg0, object? arg1);
```

Sintetiza un doble clic del ratón: botón izquierdo.

## Parámetros

- `x`: int X en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.
- `y`: int Y en los píxeles de la ventana de ClassicUO, no en las coordenadas mundiales.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba dos veces. No hay pausa entre dobles clics.
- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Sintetiza un doble clic del ratón: botón izquierdo.

```csharp
UO.LDblClick(100, 100);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton abajo/arriba dos veces. No hay pausa entre dobles clics.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Requiere una ventana de gráficos ClassicUO abierta con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```
