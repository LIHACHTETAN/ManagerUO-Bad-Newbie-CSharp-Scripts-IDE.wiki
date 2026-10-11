[Українська](API-UO-FindDistance) · [Русский](RU-API-UO-FindDistance) · [English](EN-API-UO-FindDistance) · [Deutsch](DE-API-UO-FindDistance) · [Français](FR-API-UO-FindDistance) · [Italiano](IT-API-UO-FindDistance) · [Español](ES-API-UO-FindDistance) · [繁體中文](ZH-TW-API-UO-FindDistance) · [日本語](JA-API-UO-FindDistance) · [한국어](KO-API-UO-FindDistance)

# UO.FindDistance

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

Reads or modifies the default horizontal search radius.

## Parameters

- `value` — Optional int. Without argument - reading; value — setting. The value is limited to the range 0..255; the negative becomes 0 rather than unlimited. In the new runtime: 18; the restored state may contain a different value. The fractional number is truncated to zero; double/0x numeric strings are also acceptable. Use int to avoid implicit conversion.

## Return value

Without arguments: int is the current limit (distance in cells), not found ID, number of objects or bool. 0 means zero limit, not failure. With value: void - no value; this is not true/false or the old setting. Once installed, read FindDistance() to find out the stored value.

## Behavior

- Distance: max(abs(dx), abs(dy)) from the current reference point of the client range; a diagonal square counts as one. The border is turned on. For 0 only objects on the same X/Y are suitable. For moving Mobile, the distance takes into account the final position of the queue of steps.
- The setting is stored in the runtime of the current script; its procedures use a single value. Independent runtimes have separate settings. Read and write do not trigger a search, clear FindItem/FindCount/GetFoundItems, send a packet, move a character, or load distant objects.
- FindTypeEx and FindTypesArrayEx use these limits when searching on the ground, but not inside the container. The remaining filters are type, hue, Ignore and the presence of a loaded object. FindAtCoord ignores both limits. In extended commands, explicit distance/maxZ can override settings; -1 in such parameters means to take the setting, as opposed to setting the setting itself to -1. FindList also filters Z when searching in containers; the specified container exception does not apply to it.
- Before searching temporarily, save the value and restore it to Finally. The installation is not automatically canceled. Finally works on normal completion and a caught script error; The emergency stop cannot be used as a cleaning mechanism.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read, Set and Range Limit - Direct Script

**Parameters and execution flow:**

- previous saves the actual setting. value:=5 sets the normal limit; 1000 shows the limit to 255. Print reads the result as a separate call without an argument. Finally restores previous.

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

### 2. Temporary Ground Search - Script Function

**Parameters and execution flow:**

- previous saves the calling code's setting. 5 changes only FindDistance; the second limit remains the same. 0x0EED - gold graphics, -1 - any hue, Container=-1 - world, false - without container recursion. id - one serial; != 0 checks for availability. FindCount counts entire objects/stacks. Finally restores the setting, not the list of results.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full function CountGroundInRange - script class

**Parameters and execution flow:**

- CountGroundInRange(graphic, radius, height) stores both limits, sets radius=5 and height=10, looks for graphic=0x0EED and returns FindCount(). A stack is considered one object. The complete function is given after Main. Finally restores both limits even when exiting via return; the search result remains available.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```
