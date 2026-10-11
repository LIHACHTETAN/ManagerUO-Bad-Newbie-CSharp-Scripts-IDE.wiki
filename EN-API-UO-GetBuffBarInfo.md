[Українська](API-UO-GetBuffBarInfo) · [Русский](RU-API-UO-GetBuffBarInfo) · [English](EN-API-UO-GetBuffBarInfo) · [Deutsch](DE-API-UO-GetBuffBarInfo) · [Français](FR-API-UO-GetBuffBarInfo) · [Italiano](IT-API-UO-GetBuffBarInfo) · [Español](ES-API-UO-GetBuffBarInfo) · [繁體中文](ZH-TW-API-UO-GetBuffBarInfo) · [日本語](JA-API-UO-GetBuffBarInfo) · [한국어](KO-API-UO-GetBuffBarInfo)

# UO.GetBuffBarInfo

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetBuffBarInfo();
```

Returns a snapshot of the current character's buff icons.

## Parameters

There are no parameters.

## Return value

Array of strings of format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 for Timer=uint.MaxValue; else max(0,Timer-Time.Ticks). No character/icons - empty array.

## Behavior

- The data is taken from Player.BuffIcons.Values, without a request to the server. The value remainingMilliseconds refers to the client timer and may be out of date; -1 denotes an indefinite timer, not an error. Text can contain | characters, so it is not expected to have exactly four simple words.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Display a snapshot of buff bar - direct script

**Parameters and execution flow:**

- Each line contains type, graphic, timer remainder, and text.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Number of known buffs - script function

**Parameters and execution flow:**

- The size reflects the current client icons.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Fresh shot after a break - script class

**Parameters and execution flow:**

- The new call rereads the current set; the old array remains a snapshot.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
