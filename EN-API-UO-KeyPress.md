[Українська](API-UO-KeyPress) · [Русский](RU-API-UO-KeyPress) · [English](EN-API-UO-KeyPress) · [Deutsch](DE-API-UO-KeyPress) · [Français](FR-API-UO-KeyPress) · [Italiano](IT-API-UO-KeyPress) · [Español](ES-API-UO-KeyPress) · [繁體中文](ZH-TW-API-UO-KeyPress) · [日本語](JA-API-UO-KeyPress) · [한국어](KO-API-UO-KeyPress)

# UO.KeyPress

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.KeyPress(object? arg0);
void UO.KeyPress(object? arg0, object? arg1);
void UO.KeyPress(object? arg0, object? arg1, object? arg2);
```

Synthesizes one or more virtual-key presses.

## Parameters

- `key` - int virtual-key Windows, converted to byte. It is not a character string, nor is it a ID target.
- `count` — Optional number of repetitions, default 1. 0/negative - no pressing or waiting.
- `delay` - Optional pause of milliseconds after each press, including the last one; default is 105. Passed bridge.Wait without further restriction by this function.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Press forwards all forms to KeyPress. KeyPress executes a loop count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.
- Requires open Graphics ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes one or more virtual-key presses.

```csharp
UO.KeyPress(0x70);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Press forwards all forms to KeyPress. KeyPress executes a loop count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires open Graphics ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```
