[Українська](API-UO-DressSpeed) · [Русский](RU-API-UO-DressSpeed) · [English](EN-API-UO-DressSpeed) · [Deutsch](DE-API-UO-DressSpeed) · [Français](FR-API-UO-DressSpeed) · [Italiano](IT-API-UO-DressSpeed) · [Español](ES-API-UO-DressSpeed) · [繁體中文](ZH-TW-API-UO-DressSpeed) · [日本語](JA-API-UO-DressSpeed) · [한국어](KO-API-UO-DressSpeed)

# UO.DressSpeed

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

Reads or sets the pause between dressing/undressing operations in the current runtime. Helps to avoid sending a series of actions too quickly for server rules.

## Parameters

- `value` - Optional milliseconds. Without argument - reading; with argument the value is limited to 10..10000. The initial value of runtime can be 0 if the delay has not yet been specified; You cannot write 0 using this command.

## Return value

No argument: int, current milliseconds. With argument: null, there is no return value; then read UO.DressSpeed() separately. This is not bool.

## Behavior

- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- [UO.EquipItems](EN-API-UO-EquipItems) · [UO.UnequipItems](EN-API-UO-UnequipItems) · [UO.DressSpeed](EN-API-UO-DressSpeed) · [UO.DropDelay](EN-API-UO-DropDelay) · [UO.ObjAtLayerEx](EN-API-UO-ObjAtLayerEx)

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. DressSpeed - 1 - direct script

**Parameters and execution flow:**

- Read the current pause and select the minimum for the next set; 0 means a delay that has not yet been specified.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. DressSpeed — 2 — script function

**Parameters and execution flow:**

- Set 350 ms and check the stored value separately. You cannot assign the result of a setter to a variable: setter returns Unit.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

### 3. DressSpeed - 3 - scenario class

**Parameters and execution flow:**

- ConfigureDressDelay accepts the script setting. 15000 is limited to 10000 ms; The assistant returns the actual saved milliseconds.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```
