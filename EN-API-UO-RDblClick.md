[Українська](API-UO-RDblClick) · [Русский](RU-API-UO-RDblClick) · [English](EN-API-UO-RDblClick) · [Deutsch](DE-API-UO-RDblClick) · [Français](FR-API-UO-RDblClick) · [Italiano](IT-API-UO-RDblClick) · [Español](ES-API-UO-RDblClick) · [繁體中文](ZH-TW-API-UO-RDblClick) · [日本語](JA-API-UO-RDblClick) · [한국어](KO-API-UO-RDblClick)

# UO.RDblClick

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.RDblClick(object? arg0, object? arg1);
```

Synthesizes a double mouse click: right button.

## Parameters

- `x` — int X in ClassicUO window pixels, not world coordinate.
- `y` — int Y in ClassicUO window pixels, not world coordinate.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up twice. There is no pause between double clicks.
- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes a double mouse click: right button.

```csharp
UO.RDblClick(100, 100);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up twice. There is no pause between double clicks.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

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
        UO.RDblClick(x, y);
    }
}
```
