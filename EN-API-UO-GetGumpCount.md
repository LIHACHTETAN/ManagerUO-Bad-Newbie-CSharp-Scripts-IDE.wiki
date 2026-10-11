[Українська](API-UO-GetGumpCount) · [Русский](RU-API-UO-GetGumpCount) · [English](EN-API-UO-GetGumpCount) · [Deutsch](DE-API-UO-GetGumpCount) · [Français](FR-API-UO-GetGumpCount) · [Italiano](IT-API-UO-GetGumpCount) · [Español](ES-API-UO-GetGumpCount) · [繁體中文](ZH-TW-API-UO-GetGumpCount) · [日本語](JA-API-UO-GetGumpCount) · [한국어](KO-API-UO-GetGumpCount)

# UO.GetGumpCount

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetGumpCount();
```

Short version GetGumpsCount: number of active server gumps.

## Parameters

There are no parameters.

## Return value

int >= 0 — number of windows, not the index of the last window. 0 — the list is empty.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check for server windows - direct script

**Parameters and execution flow:**

- This is the number of server gumps, not the window index; local backpack and map are not included here.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

### 2. Read Open Window IDs - Script Function

**Parameters and execution flow:**

- Indexes start from zero. The list may change between calls, so the current quantity is checked before reading.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

### 3. Wait for timed window - script class

**Parameters and execution flow:**

- The wait is limited by a timeout. The mere presence of a window does not prove that this is a necessary gump; to select, check it ID.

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```
